---
title: 'Grow Together의 로그인과 인증 아키텍처'
description: 'Expo 앱이 로그인 상태를 복원하는 과정과 Spring Boot가 JWT, 리프레시 토큰, PostgreSQL 세션을 검증하는 방식을 정리했다.'
pubDate: 'Dec 5 2026'
tags: ['Grow Together', '인증', 'Spring Boot', 'Expo Router']
---

같이 키우기에서는 계정 없이도 놀이를 탐색하고, 일정과 한 줄 일기를 체험할 수 있다. 그 기록을 내 계정에 남기는 순간에 로그인한다. 이 글에서는 체험 데이터를 들고 로그인하는 앱과, 토큰을 검증하고 기록의 소유자를 결정하는 서버가 어떻게 역할을 나누는지 살펴본다. 구현은 2026년 12월 5일의 `main` 커밋을 살펴봤다. [Grow Together 소스](https://github.com/LYJ0304/grow-together/tree/3ba23fa)

## 로그인 상태를 정하는 두 경계

```text
Expo 앱(iOS · Android · PWA)
  AuthProvider · AuthSession → 로그인 복원과 토큰 갱신
  Expo Router               → 공개 화면과 회원 화면 전환
                  │ HTTPS
                  ▼
Spring Boot API
  로그인·갱신·로그아웃 → 토큰 발급과 세션 관리
  리소스 서버         → Bearer JWT와 세션 확인
  일정·일기 서비스    → 인증된 사용자 기준으로 조회·저장
                  │
                  ▼
PostgreSQL
  users · auth_sessions · refresh_tokens
```

앱의 라우트 가드는 인증 상태에 맞는 화면을 보여준다. 저장된 세션이 있으면 실행 시 복원을 시도하고, 복원이 완료되면 회원 화면으로 들어간다. 인증 정보가 없으면 Welcome에서 **오늘 둘러보기**와 **로그인**을 선택할 수 있다. 보호 API에서는 Spring Security가 별도로 인증하며, 일정과 일기의 소유자는 요청 본문의 사용자 ID 대신 인증된 사용자로 결정한다. [Expo Router 보호 라우트](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/mobile/app/_layout.tsx) · [Spring Security 설정](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/api/src/main/java/com/growtogether/common/config/SecurityConfig.java) · [OpenAPI](https://github.com/LYJ0304/grow-together/blob/3ba23fa/contracts/openapi.yaml)

## 회원가입과 로그인에서 만드는 것

회원가입은 이메일을 정규화하고 비밀번호를 BCrypt로 해시해 저장한다. 서버는 제출된 약관과 개인정보 처리방침 버전을 검증하고, 동의한 버전과 시각을 계정에 기록한다. 가입 완료 후에는 로그인 화면으로 이어진다. [AuthService](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/api/src/main/java/com/growtogether/auth/AuthService.java) · [가입 동의 마이그레이션](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/api/src/main/resources/db/migration/V16__add_signup_consent.sql)

로그인에 성공하면 서버는 `auth_sessions`에 세션을 만들고 두 토큰을 반환한다.

| 값 | 쓰임 |
| --- | --- |
| 액세스 JWT | 보호 요청의 `Authorization: Bearer` 헤더에 넣는다. 서버는 서명·발급자·만료 시각을 검사하고 JWT의 세션 ID와 사용자가 활성 세션과 일치하는지 확인한다. |
| 리프레시 토큰 | 갱신과 로그아웃 요청에서 사용한다. 클라이언트는 발급받은 값을 보관하고, DB에는 SHA-256 해시만 저장한다. |
| 서버 세션 | 토큰이 연결된 사용자와 만료·폐기 상태를 관리한다. 세션이 폐기되면 해당 세션의 액세스 JWT도 보호 요청에 사용할 수 없다. |

Spring Security는 HTTP 세션을 생성하지 않는 설정을 사용한다. 보호 요청에서 JWT를 검증할 때 PostgreSQL의 활성 세션도 확인하므로, 요청마다 DB 조회가 발생하는 대신 폐기한 세션을 액세스 토큰 만료 전에 차단할 수 있다. [JWT 검증](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/api/src/main/java/com/growtogether/auth/jwt/JwtConfig.java) · [인증 테이블](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/api/src/main/resources/db/migration/V1__create_auth_tables.sql)

## 만료된 액세스 토큰을 교체하는 과정

앱은 보호 API에서 `401`을 받으면 현재 토큰으로 이미 갱신 중인지 확인한다. 동시에 여러 요청이 실패해도 같은 로그인 세션에서는 하나의 갱신 요청을 공유한다. 갱신에 성공하면 액세스 토큰과 리프레시 토큰을 한 레코드로 교체하고, 원래 보호 요청을 한 번 다시 보낸다. 갱신에 실패해 서버가 토큰을 거부하면 앱은 저장된 세션을 정리한다. [클라이언트 세션 구현](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/mobile/src/lib/features/auth/session.ts)

서버에서는 세션 행에 잠금을 걸고 기존 리프레시 토큰을 사용 처리한 뒤 새 토큰을 발급한다. 이미 사용한 토큰이 다시 들어오면 세션 전체를 폐기한다. 앱에서 갱신 요청을 하나로 모으는 이유는 정상적으로 동시에 보낸 요청이 이 재사용 정책에 걸리지 않도록 하기 위해서다. 로그아웃하면 앱의 토큰을 지우고 서버에 세션 폐기를 요청한다. 서버에 연결하지 못하면 앱은 로컬 로그아웃 결과와 서버 폐기 실패를 구분해서 안내한다. [토큰 회전과 로그아웃](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/api/src/main/java/com/growtogether/auth/AuthService.java) · [클라이언트 로그아웃](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/mobile/src/lib/features/auth/session.ts)

## 네이티브와 PWA의 로그인 유지 범위

| 환경 | 저장과 복원 |
| --- | --- |
| iOS · Android | Expo SecureStore에 토큰을 저장한다. 앱을 종료한 뒤 다시 실행해도, 저장된 세션이 유효하면 서버 갱신을 거쳐 복원할 수 있다. |
| 웹 · PWA | 브라우저의 `sessionStorage`를 사용한다. 같은 탭을 새로고침하면 복원할 수 있고, 탭을 닫은 뒤 다시 여는 경우에는 브라우저의 페이지 세션 수명에 따른다. |

기준 커밋의 서버 기본값은 액세스 토큰 15분, 로그인 시점부터 세션 최대 14일이다. 액세스 토큰이 15분마다 만료돼도 유효한 리프레시 토큰으로 다시 발급받을 수 있다. 환경별 배포 설정에서 기본값을 재정의할 수 있다. [서버 설정](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/api/src/main/resources/application.yml) · [네이티브 토큰 저장소](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/mobile/src/lib/auth-storage.ts) · [웹 토큰 저장소](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/mobile/src/lib/auth-storage.web.ts)

별도 PR에서는 갱신 성공 후 30일의 미사용 기간과 최초 로그인부터 최대 180일의 상한을 제안했다. 이전 로그인 시각을 저장하지 않은 기존 세션은 만료 전에 첫 갱신에 성공하면 그 시점부터 새 정책을 적용받도록 설계했다. 2026년 12월 5일 기준 이 PR은 검토 중이다. [세션 갱신 정책 PR #286](https://github.com/LYJ0304/grow-together/pull/286)

## 비로그인 체험을 회원 기록으로 이어가기

Welcome에서 바로 로그인하면 일반 회원 화면으로 들어간다. **오늘 둘러보기**를 고르면 연령과 상황을 선택하고, 추천 일정과 한 줄 일기를 체험할 수 있다. 작성한 기록이 있으면 **로그인하고 저장하기** 화면으로 이어지고, 저장할 기록이 없으면 오늘 예시를 열어준다. [게스트 체험 화면](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/mobile/app/%28guest%29/guest-guide.tsx)

체험 기록과 저장 의도는 앱 메모리에 보관한다. 로그인과 회원가입 사이를 오갈 때 저장 의도를 유지하고, 인증에 성공한 세션에서만 일정·일기 API로 기록을 보낸다. 기존 일기가 있는 날짜에는 일기를 덮어쓰지 않고, 체험에서 쓴 문장을 복사할 수 있게 안내한다. 로그인할 이유를 사용자가 방금 한 작업과 연결하면서, 회원 데이터는 인증을 확인한 뒤에만 생성하는 구조다. [로그인과 저장 연결](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/mobile/src/components/auth-screen.tsx) · [체험 기록 저장](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/mobile/src/lib/guest/save.ts)

화면에서 체험을 시작해 저장까지 어떻게 이동하는지는 [로그인 전후 사용자 흐름](/posts/grow-together-user-flow/)에서 살펴본다.
