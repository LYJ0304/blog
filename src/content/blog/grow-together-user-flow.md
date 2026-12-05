---
title: 'Grow Together의 로그인 전후 사용자 흐름'
description: '로그인 없이 추천 일정과 한 줄 일기를 체험하고, 그 기록을 내 계정에 저장하기까지의 흐름을 살펴본다.'
pubDate: 'Dec 1 2026'
updatedDate: 'Dec 5 2026'
tags: ['Grow Together', 'Expo Router']
---

Grow Together(같이 키우기)는 보호자가 아이와 함께할 활동을 계획하고 일상을 기록하는 앱이다. 처음 방문한 보호자가 계정을 만들기 전에 이 앱으로 무엇을 할 수 있는지 알아볼 수 있도록, 시작 화면에 **오늘 둘러보기**를 두었다. 이 글에서는 체험을 시작한 사람이 언제 로그인을 만나고, 방금 만든 기록을 어떻게 이어서 저장하는지 살펴본다.

## 로그인 없이 오늘의 일정과 일기를 체험한다

**오늘 둘러보기**를 누르면 아이 연령, 오늘의 상황, 일정 추천, 일기 작성 순으로 진행한다. 각 단계는 건너뛸 수 있다. 연령을 고르지 않으면 공통 놀이를 볼 수 있고, 추천 화면에서는 활동을 바꿔 보거나 시작 시간을 골라 일정에 담을 수 있다. 마지막에는 오늘 기억하고 싶은 일을 한 줄로 적을 수 있다. [게스트 체험 화면](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/mobile/app/%28guest%29/guest-guide.tsx)

| 진입 경로 | 다음 화면 |
| --- | --- |
| 체험을 마치고 저장할 일정이나 일기가 있음 | **로그인하고 저장하기** |
| 체험을 마치고 저장할 기록이 없음 | 비로그인 오늘 화면 |
| 시작 화면에서 바로 **로그인**을 선택함 | 일반 로그인 후 회원 화면 |

## 로그인한 뒤 체험 기록을 내 계정에 남긴다

체험에서 만든 일정과 일기 초안은 앱 메모리에 임시로 보관한다. 새 계정이 필요하면 가입한 뒤 로그인할 수 있으며, 로그인 화면과 가입 화면 사이를 오가는 동안 저장 의도가 이어진다. 인증에 성공하면 일정과 일기를 계정에 저장한다. 같은 날짜에 기존 일기가 있으면 그 일기를 보존하고 체험에서 쓴 문장을 복사할 수 있게 안내한다. [인증 화면](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/mobile/src/components/auth-screen.tsx) · [체험 기록 저장](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/mobile/src/lib/guest/save.ts)

비로그인 오늘 화면에서 별도로 **일정 만들어보기**를 시작할 수도 있다. 이 경로에서 내 일정에 저장하기를 선택하면, 로그인 후 선택한 날짜의 캘린더에서 입력값이 채워진 일정 추가 폼을 확인하고 직접 저장한다. [일정 체험 화면](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/mobile/app/schedule-trial.tsx) · [캘린더 일정 폼](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/mobile/src/components/calendar-schedule-day.tsx)

## 계정을 요청하는 시점

연령을 기준으로 일상 활동을 좁혀 보는 방식은 Vroom을 참고했다. 이 앱에서는 연령을 선택 사항으로 두어 아이 정보를 입력하기 전에도 놀이를 볼 수 있게 했다. [Vroom](https://www.vroom.org/support)

Apple의 계정 관리 가이드는 계정이 필요한 시점까지 로그인 요청을 미루는 방식을 안내한다. 시작 화면에 로그인 진입점을 두되, 처음 체험하는 보호자에게는 계정에 남기고 싶은 기록이 생겼을 때 저장과 로그인을 연결했다. 초기 설계에서 참고한 Dishcover와 IKEA의 사례는 당시 PR에서 확인할 수 있다. [Apple HIG — Managing Accounts](https://developer.apple.com/design/human-interface-guidelines/managing-accounts) · [초기 설계 PR #276](https://github.com/LYJ0304/grow-together/pull/276) · [체험 저장 PR #282](https://github.com/LYJ0304/grow-together/pull/282)
