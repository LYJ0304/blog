---
title: 'Grow Together의 로그인 전후 사용자 흐름'
description: '놀이 탐색과 일정 체험에서 시작해, 로그인 후 내 캘린더에 일정을 저장하기까지의 흐름을 정리했다.'
pubDate: 'Dec 1 2026'
tags: ['Grow Together', 'Expo Router']
---

Grow Together(같이 키우기)는 보호자가 아이와 함께할 활동을 계획하고 일상을 기록하는 앱이다. 처음 방문하면 로그인 없이 놀이를 찾아보고 샘플 일정을 만들어 볼 수 있다. 체험에서 고른 활동을 내 일정에 남기고 싶을 때 로그인한다. 이 글에서는 그 선택을 캘린더까지 어떻게 이어가는지 살펴본다.

![세션이 있으면 앱 탭으로 이동한다. 비로그인 사용자는 놀이를 탐색하고 일정을 체험한 뒤, 로그인하거나 가입 후 로그인해 캘린더 추가 폼에서 저장할 수 있다.](../../assets/grow-together-user-flow.svg)

## 로그인 전에는 놀이를 찾아보고 일정을 체험한다

시작 화면에서 **놀이 둘러보기**를 누르면 놀이 탐색 목록이 열린다. 연령, 카테고리, 소요 시간으로 결과를 좁히고 놀이 상세를 확인할 수 있다. 탐색 화면의 **서비스 미리보기**에서는 일정·일기·상담 예시를 보고, **일정 체험하기**에서는 샘플 활동과 시간을 고를 수 있다.

활동과 시간을 고른 뒤 **내 일정에 저장**을 누르면 로그인과 회원가입 선택지가 나온다. 이때 날짜와 활동, 시간은 앱 메모리에 임시로 보관된다. 앱을 완전히 종료하면 이 선택은 사라진다.

## 로그인 후에는 홈 또는 체험 날짜의 캘린더로 이동한다

시작 화면에서 바로 로그인하면 홈으로 이동한다. 로그인 상태에서는 **홈 · 캘린더 · 상담 · 마이** 탭을 이용할 수 있다. 캘린더에서 일정을 관리하고 일기를 기록하며, 상담 탭에서 육아 질문을 할 수 있다.

일정 체험을 거쳐 로그인할 때는 이어서 할 작업이 있다. 기존 사용자는 바로 로그인하고, 새 사용자는 회원가입을 끝낸 뒤 로그인한다. 두 경우 모두 로그인에 성공하면 체험 날짜의 캘린더가 열리고 일정 추가 폼에 활동명, 시작 시간, 소요 시간이 채워진다. 사용자가 폼에서 내용을 확인하고 **저장**을 눌러야 일정이 등록된다.

## 레퍼런스에서 가져온 설계 결정

- **Vroom**에서는 아이의 연령을 기준으로 일상 활동을 좁혀 보는 방식을 참고했다. Grow Together에서는 **놀이 둘러보기**를 누르면 전체 목록부터 열리고, 연령은 필요한 사람만 선택하는 필터로 뒀다. 첫 화면에서 아이 정보를 입력하는 단계 없이 놀이를 살펴볼 수 있다. [Vroom](https://www.vroom.org/support)
- **Dishcover**에서는 콘텐츠 탐색을 열어 두고 개인 저장이나 캘린더를 사용할 때 계정을 연결하는 흐름을 참고했다. Grow Together에서는 활동과 시간을 고르는 단계까지 열어 두고, **내 일정에 저장**을 눌렀을 때 로그인이나 회원가입을 안내한다. [Dishcover](https://dishcover.food/)
- **IKEA Scan and Pack**에서는 게스트로 이용할 수 있는 기능과 계정에 남는 기록을 구분하는 방식을 참고했다. Grow Together의 저장 안내에는 방금 고른 활동명과 시간이 표시된다. 사용자는 로그인하면 이어서 어떤 일정을 캘린더에 담게 되는지 확인할 수 있다. [IKEA Scan and Pack](https://www.ikea.com/gb/en/customer-service/mobile-apps/scan-and-pack-as-you-shop-pubc3fed9a0/)
- **Apple Human Interface Guidelines**의 계정 관리 가이드에서는 로그인 요청을 가능한 늦추는 원칙을 가져왔다. 시작 화면에는 로그인 진입점을 두고, 놀이를 둘러보거나 일정을 체험하는 동안에는 계정을 요구하지 않는다. [Apple HIG — Managing Accounts](https://developer.apple.com/design/human-interface-guidelines/managing-accounts)

이 설계 결정은 비로그인 진입과 일정 저장 안내를 다듬은 PR에 기록했다. [Grow Together PR #276](https://github.com/LYJ0304/grow-together/pull/276)

## 구현에서 살펴볼 부분

Expo Router의 보호 라우트가 로그인 상태에 따라 시작·탐색 화면과 앱 탭의 접근을 제어한다. 일정 체험에서 진입한 경우에는 로그인과 회원가입 화면 사이에서도 `trial` 파라미터를 유지한다. 인증이 끝나면 루트 레이아웃이 선택한 날짜의 캘린더로 이동시키고, 캘린더가 임시 선택값을 읽어 추가 폼을 한 번 연다.

[인증 라우팅](https://github.com/LYJ0304/grow-together/blob/main/apps/mobile/app/_layout.tsx) · [일정 체험 화면](https://github.com/LYJ0304/grow-together/blob/main/apps/mobile/app/schedule-trial.tsx) · [로그인·회원가입 화면](https://github.com/LYJ0304/grow-together/blob/main/apps/mobile/src/components/auth-screen.tsx) · [캘린더 일정 폼](https://github.com/LYJ0304/grow-together/blob/main/apps/mobile/src/components/calendar-schedule-day.tsx)
