---
title: 'Grow Together 프로젝트에 RAG를 도입한 과정'
description: 'Worker에 기본 벡터 검색과 답변 생성을 연결하고, 근거가 없는 경우를 구분한 이유를 설명한다.'
pubDate: 'Nov 27 2026'
updatedDate: 'Dec 5 2026'
tags: ['Grow Together', 'RAG']
---

언어 모델에 문서 근거를 전달해 답변을 만들려면 두 가지를 확인해야 한다. 질문에 맞는 자료를 찾았는지, 그리고 찾은 자료를 답변에 연결할 수 있는지다. Grow Together에서는 검색·생성의 기본 흐름을 먼저 확인할 수 있도록 FastAPI Worker에 독립적인 RAG 기준 구현을 만들었다. 이 글은 2026년 12월 5일 기준 소스의 구현 범위를 다룬다. [Worker RAG 문서](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/worker/docs/rag.md)

## 문서 등록과 질문 처리를 분리했다

운영자는 CLI로 텍스트를 등록한다. Worker는 정규화된 텍스트를 최대 800자 단위로 나누고, 문맥이 경계에서 끊기는 일을 줄이기 위해 인접 청크가 최대 120자 겹치게 한다. OpenRouter를 통해 만든 임베딩은 원문과 출처 정보와 함께 RAG 전용 PostgreSQL에 저장한다. 등록 과정은 임베딩을 모두 준비한 뒤 한 트랜잭션에서 기존 문서와 청크를 교체한다. 이 방식으로 임베딩 생성이나 쓰기가 실패하더라도 기존 버전을 유지한다. [텍스트 등록 구현](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/worker/app/features/rag/ingestion.py) · [RAG PostgreSQL 구성](https://github.com/LYJ0304/grow-together/blob/3ba23fa/infra/docs/rag-postgres.md)

질의를 처리하는 Worker에는 조회 권한을 부여한다. 내부 서비스 키가 필요한 `POST /internal/v1/rag/query`에서 지정된 컬렉션을 검색한다. 질문과 문서에 같은 임베딩 공간을 사용하고, pgvector의 코사인 유사도로 후보를 정렬한다. 코드의 기본값은 최대 4개, 최소 유사도 0.35다. 이 기준값은 운영 품질을 평가해 확정한 수치가 아니라 조정 가능한 초기값이다. [내부 질의 계약과 초기값](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/worker/docs/rag.md)

## 근거 없음과 시스템 오류를 구분했다

검색 결과에 쓸 만한 청크가 있으면 질문과 함께 생성 모델에 전달한다. Worker는 생성 결과에 나온 인용 ID가 실제로 전달한 출처에 속하는지 확인한다. 이 검증으로 인용을 출처와 연결할 수 있다. 출처가 답변 내용을 뒷받침하는지는 별도의 품질 평가가 필요하다. [답변 처리 구현](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/worker/app/features/rag/service.py)

컬렉션이 비어 있거나 기준값을 넘는 청크가 없으면 생성 모델을 호출하지 않고 `no_context`를 반환한다. 저장소에 연결할 수 없을 때는 오류를 반환한다. 이 구분이 있어야 근거를 못 찾아 답변을 보류한 경우와 서비스 장애를 따로 확인할 수 있다. [응답 상태 및 오류 계약](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/worker/docs/rag.md#internal-query-contract)

## 이 구현으로 확인할 수 있는 범위

RAG는 기본 설정에서 꺼져 있으며, 이 시점의 구현은 모바일 상담이나 일정·일기 기능에 연결되어 있지 않다. 테스트용 문서로 확인하는 범위는 검색과 응답의 계약이다. 실제 문서에서 검색 품질이 개선되는지 판단하려면 기대하는 출처가 표시된 질문으로 검색 결과와 답변을 평가해야 한다. 그래야 이후 키워드 검색이나 리랭킹을 추가했을 때 어느 단계가 개선됐는지 비교할 수 있다. [RAG 서비스 테스트](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/worker/tests/test_rag_service.py) · [Worker RAG 문서](https://github.com/LYJ0304/grow-together/blob/3ba23fa/apps/worker/docs/rag.md)
