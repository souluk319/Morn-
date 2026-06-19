# Morn Implementation Prompt

Use this prompt when asking Codex to build the first prototype.

---

You are building the first prototype for `Morn`, a mobile-first morning proof social app.

## Product summary

`Morn` lets users hide their sleepy morning face with a cute character mask while showing their morning routine proof to a private room.

Core line:

> Hide your face. Show your morning.

Korean line:

> 쌩얼은 숨기고, 아침은 남긴다.

## Build goal

Build a polished mobile-first web prototype, not a full native alarm app.

The prototype must validate:

1. Face-masked morning proof photo
2. Private morning room feed
3. Streak/status motivation
4. The feel of a social morning routine app

## Recommended stack

Use Vite + TypeScript or Next.js + TypeScript.  
If starting from scratch, prefer Vite for speed unless the repo already has a Next.js template.

## Required screens

### Home

- Brand: `Morn`
- Main line: `Hide your face. Show your morning.`
- Korean support copy: `쌩얼은 숨기고, 아침은 남긴다.`
- Today's status card
- Current streak
- Primary CTA: `오늘 아침 인증하기`
- Morning room preview

### Camera Proof

- Camera preview area
- Face character mask overlay
- 3 selectable masks:
  - sleepy frog
  - sunny bear
  - robot face
- Capture button
- If real camera is blocked, show a simulated preview mode
- Do not store raw face image in the UI language

### Proof Preview

- Result card with character face mask
- Time
- Mission label
- Streak count
- Share to room button

### Morning Room

- Private room feed
- Member status rows:
  - done
  - not yet
  - late
- Proof cards
- Lightweight reactions

### Challenge

- 7-day morning challenge
- Calendar/streak display
- Success rate

## Visual direction

- Mobile-first
- Clean lifestyle app, not alarm punishment app
- Warm morning palette, but avoid beige overload
- Use real UI hierarchy, not a landing page only
- The first screen should feel like an actual app dashboard
- Use rounded corners sparingly, around 8px
- Do not make decorative gradient blobs

## Functional requirements

- Use local mock data
- Use local state for proof flow
- Support camera fallback/simulation
- Use canvas or CSS overlay for character mask
- Keep layout stable at 390px mobile width
- No backend required
- No auth required
- No public feed

## Non-goals

- No actual native alarm
- No payments or penalties
- No real social network backend
- No public discovery feed
- No AI face generation
- No raw face upload

## Acceptance criteria

- `npm install` succeeds
- `npm run build` succeeds
- App has at least Home, Camera Proof, Proof Preview, Morning Room, Challenge views
- 390px mobile viewport has no overflow
- User can complete the mock proof flow from Home to Room
- The product reads as `morning proof social app`, not a generic habit tracker

## Important product judgment

If trade-offs are needed, prioritize:

1. Proof card shareability
2. Face-mask camera experience
3. Private room motivation
4. Alarm/QR/NFC details

The app should make users think:

> I would post this to a small group in the morning.

