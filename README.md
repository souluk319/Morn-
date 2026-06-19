# Morn

## One-line

`Morn`은 쌩얼은 숨기고 아침 루틴은 보여주는 **기상 인증 소셜 앱**이다.

## Core concept

알람을 못 끄게 만드는 앱이 아니라, 사용자가 실제로 일어났고 아침 루틴을 시작했다는 것을 친구방에 인증하게 만드는 앱이다.

핵심 문장:

> Hide your face. Show your morning.

한국어 슬로건:

> 쌩얼은 숨기고, 아침은 남긴다.

## Why this exists

아침에 일어나기 힘든 사람은 알람을 끄고 다시 잔다.  
기존 QR/바코드 알람은 몸을 침대 밖으로 보내는 데 도움은 되지만, 제품 감성과 리텐션은 약하다.

`Morn`은 문제를 다르게 본다.

- 사람은 알람보다 친구의 시선을 더 무서워한다.
- 아침형 인간/운동하는 사람은 성취를 보여주고 싶다.
- 하지만 아침 쌩얼은 보여주고 싶지 않다.
- 얼굴만 귀여운 캐릭터로 가리면 공유 장벽이 낮아진다.

## Product direction

`Morn`은 아래 세 가지를 묶는다.

1. 기상 인증
2. 얼굴 캐릭터 마스크
3. 친구방/챌린지 기반 루틴 인증

초기 포지션:

> BeReal for morning routines, with face masks.

## Current status

- 프로젝트 폴더 생성: `projects/experiments/morn-wake-proof`
- 초기 산출물 저장:
  - `docs/product-brief.md`
  - `docs/mvp-spec.md`
  - `docs/idea-notes.md`
  - `docs/implementation-prompt.md`
- 브랜드명 가칭은 `Morn`
- 핵심 기능은 `얼굴만 캐릭터로 가리는 아침 인증샷 + 친구방 + 연속 인증`
- QR/NFC 알람 해제는 메인 기능이 아니라 `강제 기상 모드`로 둔다

## Recommended next step

1. `docs/product-brief.md`로 제품 가설 확인
2. `docs/mvp-spec.md`로 첫 MVP 범위 고정
3. Next.js 또는 Expo 기반 클릭/카메라 프로토타입 제작
4. 얼굴 원본 저장 없이 캐릭터 마스크 인증샷 생성 검증
5. 친구방 mock 피드와 연속 인증 기록 검증

## Important guardrails

- 처음부터 공개 SNS로 만들지 않는다. 초대 기반 친구방부터 검증한다.
- 얼굴 원본은 저장하지 않는다. 캐릭터 마스크가 씌워진 인증샷만 저장한다.
- 몸이 보이는 앱이 될 수 있으므로 공개 피드, 추천 알고리즘, 낯선 사람 노출은 MVP 범위에서 제외한다.
- 알람앱으로만 포지셔닝하지 않는다. 핵심은 `기상 인증 소셜`이다.

