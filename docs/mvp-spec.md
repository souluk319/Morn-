# Morn MVP Spec

## MVP goal

검증할 질문:

> 얼굴을 가린 아침 인증샷 + 친구방이 실제로 기상/운동 루틴 공유를 만들 수 있는가?

MVP는 실제 알람앱 완성보다, 인증샷 생성과 친구방 공유 욕구를 먼저 검증한다.

---

## MVP scope

### Include

- 모바일 우선 웹/앱 프로토타입
- 온보딩
- 얼굴 캐릭터 마스크 카메라
- 인증샷 preview
- 친구방 mock 피드
- 오늘 인증 상태
- streak 표시
- QR/NFC 강제 기상 모드 설명 또는 mock
- 캐릭터 선택 3종

### Exclude

- 공개 피드
- 실제 결제/벌금
- 실시간 채팅
- 복잡한 추천 알고리즘
- 얼굴 원본 저장
- 완전한 iOS 네이티브 알람 대체
- 실제 GPS/운동앱 연동

---

## Primary user flow

1. 사용자가 아침 인증 시간대를 설정한다.
2. 친구방에 들어간다.
3. 아침에 인증 버튼을 누른다.
4. 카메라가 켜진다.
5. 얼굴 위치에 캐릭터 마스크가 씌워진다.
6. 사용자는 인증샷을 확인한다.
7. 인증샷이 친구방에 올라간다.
8. 친구방에서 멤버별 인증 상태와 streak를 확인한다.

---

## Screens

### 1. Home

내용:

- 오늘 상태
- 인증하기 버튼
- 현재 streak
- 친구방 요약
- 오늘 아직 안 일어난 친구 수

핵심 문구:

```text
Show your morning, not your face.
```

### 2. Camera Proof

내용:

- 카메라 preview
- 얼굴 캐릭터 마스크 overlay
- 캐릭터 선택
- 촬영 버튼
- retake

MVP fallback:

- 실제 face tracking이 어렵다면 얼굴 위치를 중앙으로 가정한 mock overlay부터 허용
- 단, 최종 MVP 목표는 MediaPipe/FaceLandmarker 기반 face box 감지

### 3. Proof Preview

내용:

- 마스크 적용된 인증샷
- 시간
- 미션
- streak
- 공유 버튼

### 4. Morning Room

내용:

- 방 이름
- 멤버 리스트
- 오늘 인증 여부
- 인증 카드 피드
- 반응 버튼

### 5. Challenge

내용:

- 7-day challenge
- 성공/실패 캘린더
- 이번 주 성공률

---

## Data model draft

### User

- id
- display_name
- avatar_mask_preference
- timezone
- created_at

### Room

- id
- name
- invite_code
- visibility: private
- created_by
- created_at

### RoomMember

- room_id
- user_id
- role
- joined_at

### Proof

- id
- user_id
- room_id
- proof_type: face_mask | qr | nfc | workout | recheck
- proof_image_url
- mask_type
- captured_at
- local_date
- streak_count
- status: success | late | failed

### Reaction

- id
- proof_id
- user_id
- type
- created_at

---

## Technical recommendation

### First prototype

Use mobile web first.

Recommended stack:

- Next.js or Vite + TypeScript
- CSS modules or Tailwind
- browser `getUserMedia`
- canvas overlay
- mock room data
- localStorage for prototype

Why:

- Fastest visual proof
- Easy sharing/testing
- Camera + overlay can be validated without App Store friction
- Social feed UX can be tested quickly

### Real product path

For real alarm and stronger mobile behavior:

- Expo React Native or native iOS/Android
- MediaPipe/Google ML Kit face detection
- local notifications
- native camera
- NFC support where possible
- backend with Supabase or Firebase

### iOS caution

iOS has constraints around background alarms, persistent loud sounds, and app behavior while locked.  
Do not promise native alarm replacement before testing platform constraints.

---

## Prototype success criteria

The prototype passes if:

- A user can understand the app in 5 seconds.
- A user can take or simulate a face-masked proof photo.
- The proof card looks shareable, not embarrassing.
- The room feed makes the user want to invite 2-3 friends.
- The app feels like a morning routine social app, not a punishment alarm.

---

## MVP copy

### Hero

```text
Morn
Hide your face. Show your morning.
```

### Korean

```text
쌩얼은 숨기고, 아침은 남긴다.
```

### CTA

```text
Prove this morning
```

```text
오늘 아침 인증하기
```

---

## Risks to test early

- Does face masking feel cute or awkward?
- Do users want to show body/background while hiding face?
- Does a private room create enough pressure?
- Is QR/NFC necessary for target users, or only for hardcore mode?
- Does the product skew too fitness-heavy?
- Does it create comparison pressure?

