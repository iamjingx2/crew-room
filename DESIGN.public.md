<!--
  Made by. HYEJIN
  Crew room design system · © 2026 HYEJIN · CC BY 4.0
  Attribution is required: keep the "Made by. HYEJIN" line (top, bottom, and in the license section) in every copy and derivative.
-->

# Crew room — Design System

**Made by. HYEJIN**

> A calm, warm workspace where a small crew of soft mascots gets things done.
> One isometric room, four crew members, one prompt box.

| | |
|---|---|
| Version | 1.1 (2026-12-23: added §9.1 deterministic reproduction lock — same asset, no regeneration) |
| Format | Design tokens + component rules (plain text, tool-agnostic) |
| License | CC BY 4.0, attribution to **Made by. HYEJIN** required (see [License](#license)) |

---

## 1. Concept

A single screen. A tiny isometric room sits in the middle, with four mascot characters, each at their own station. Floating labels mark each station. The user types one sentence into a prompt box at the bottom, and the crew member for that station picks it up.

Feel: soft, matte, felt-like materials; warm beige; generous whitespace; gentle motion. Never glossy, never neon, never dense.

---

## 2. Crew

All four characters share **one body and one face**. Only the color changes.

| Crew member | Station | Color | HEX | Color reference |
|---|---|---|---|---|
| Sage | Plan | Green | `#10A37F` | Inspired by a popular chat assistant's green |
| Mochi | Review | Blue | `#4285F4` | Inspired by a popular search assistant's blue |
| Butter | Build | Amber | `#FFB000` | Inspired by a popular open-model lab's amber |
| Clay | Vault | Terracotta | `#D97757` | Inspired by a popular AI assistant's terracotta |

- Colors are **inspired by** well-known AI product palettes. No logos, names, or marks of any product are used. Do not add them.
- Each color is used for: the thumbnail, the station label dot, the selection ring, and the progress bar of that crew member.
- To add a fifth member: pick one HEX, reuse the same face and body, add one station.

---

## 3. Color tokens

```css
:root {
  /* Surface */
  --bg:          #EDEBE7;   /* page, and the background of the room image */
  --card:        #FFFFFF;
  --surface-2:   #F5F3EF;   /* hover */
  --tile:        #F1EEE9;
  --thumb-tile:  #E7E3DB;   /* behind face thumbnails */
  --line:        #E3DFD8;
  --divider:     #D6D1C8;

  /* Text */
  --ink:         #1A1916;
  --muted:       #8C877F;
  --placeholder: #A19C93;

  /* Action */
  --blue:        #1463FF;   /* send button */

  /* Crew / station colors */
  --plan:   #10A37F;        /* Sage   */
  --review: #4285F4;        /* Mochi  */
  --build:  #FFB000;        /* Butter */
  --vault:  #D97757;        /* Clay   */

  /* Status */
  --s-ready:      #3E9B5F;
  --s-unassigned: #C9C4BB;
  --s-working:    #1463FF;
  --s-done:       #7C5CFF;
}
```

Rules
- The page background and the room image background **must be the same color** (`--bg`). Match the image to the page, not the other way round.
- One accent color per crew member. Never use two crew colors in one component.
- White is only for floating surfaces (labels, cards, prompt box).

---

## 4. Typography

Font stack: `"Inter", -apple-system, BlinkMacSystemFont, "SF Pro Display", "Segoe UI", system-ui, sans-serif` (Inter is OFL-licensed.)

| Role | Size | Weight | Tracking | Color |
|---|---|---|---|---|
| Page title | 44px | 700 | -0.035em | `--ink` |
| Subtitle | 19px | 400 | -0.01em | `--muted` |
| Prompt input | 19px | 400 | -0.01em | `--ink` |
| Crew name | 18px | 600 | -0.015em | `--ink` |
| Crew status | 15px | 400 | 0 | `--muted` |
| Station label | 15px | 600 | -0.01em | `--ink` |
| Card title | 16px | 650 | -0.01em | `--ink` |
| Card task | 14px | 400 | 0 | `#3D3A34` |

Copy
- Title: **Crew room**
- Subtitle: **Where your crew gets things done.**
- Prompt placeholder: **What should we work on?**
- Statuses: `Ready`, `Unassigned`, `Working`, `Done`
- Tone: short, friendly, no exclamation marks.

---

## 5. Shape, shadow, motion

| Token | Value |
|---|---|
| Radius: label | 13px |
| Radius: task card | 18px |
| Radius: prompt box | 26px |
| Radius: small button | 11px |
| Radius: thumbnail | 50% (circle) |
| Shadow (floating) | `0 1px 2px rgba(26,25,22,.06), 0 8px 24px rgba(26,25,22,.08)` |
| Shadow (card) | `0 2px 4px rgba(26,25,22,.05), 0 18px 48px rgba(26,25,22,.14)` |
| Easing | `cubic-bezier(.2,.7,.2,1)`; spring: `cubic-bezier(.3,1.5,.5,1)` |

Motion
- **Labels bob**: 5s ease-in-out loop, ±5px, each label offset by about 1.2s.
- **Working ping**: a ring around the label dot, 1.2s, scale 0.4 → 1.4, fading out.
- **Room parallax**: the room shifts up to 10px horizontally and 8px vertically, opposite to the cursor.
- **Thumbnail hover**: lifts 3px and scales to 1.06 with the spring easing.
- **Card**: fades in and slides up 8px in 0.25s.
- Respect `prefers-reduced-motion`: turn off bobbing, parallax, and sprite playback.

---

## 6. Layout (desktop, 1440 × 900)

```
┌───────────────────────────────────────────────┐
│ Crew room                                     │  header, 44px side padding
│ Where your crew gets things done.             │
│                                               │
│               ┌── room image ──┐              │  centered, labels on top
│               │  Plan   Review │              │
│               │  Build  Vault  │              │
│               └────────────────┘              │
│                 [ task card ]                 │  sits under the room
│  ( + )  What should we work on?      ( ↑ )    │  prompt box, 84px high
├───────────────────────────────────────────────┤
│  ● Sage   │  ● Butter  │  ● Mochi  │  ● Clay  │  crew bar, 4 equal columns
└───────────────────────────────────────────────┘
```

- Rows: header, stage (fills the rest), crew bar.
- Room: aspect ratio 850 : 784, up to 820px tall, centered. It may overlap the header's empty area.
- Prompt box: `min(1080px, 100% − 64px)` wide, 84px high, centered, 26px from the bottom, white at 92% with a 16px backdrop blur.
- Crew bar: 4 equal columns, 18px / 44px padding, white at 70%, 1px top border `--line`, 1px dividers `--divider` (34px high).
- Under 900px wide: title 32px, crew bar becomes 2 × 2, room fills the width (max 560px), assignee chip hidden.

---

## 7. Components

### Room image
- Isometric corner room, matte felt characters, light wood floor, cream walls.
- Soft feathered edges: fade the outer 14% left/right and 12% top/bottom into the page color so no rectangle shows.
- Remove any generator watermark or sparkle mark from the image before use.

### Station label
- White pill, radius 13px, padding 8 / 13 / 8 / 11, a small triangular tail pointing down.
- Content: a 10px dot in the station color + label text. On hover or selection, the crew name slides in (`· Name`).
- **Position**: the tail tip sits just above the character's head. Store the position as `x% / y%` of the room image so it scales with the image.
- Selected: 2px ring in the station color.
- Working: pulsing ping around the dot.

### Thumbnail (face)
- One face for everyone: crop the head from the base character, centered on the head and eyes, then mask as a circle.
- Recolor per crew member: keep the original lightness texture, replace hue and saturation with the crew color, scale lightness so the average body tone matches the HEX. **Keep the eyes and their highlights unchanged.**
- Sizes: 56px (crew bar), 48px (task card), 20px (prompt chip). Background behind the face: `--thumb-tile`.
- Never show the full body in thumbnails.

### Task card
- White, radius 18px, card shadow, 470px wide, centered under the selected station.
- Grid: `48px thumbnail | title + task | button`.
- Title: `Station · Name` plus a status dot. Task text: 2 lines max.
- Progress bar: 4px high along the bottom while `Working` or `Done`, in the crew color.
- Button: "Assign a task" when unassigned, otherwise "Give a new task". 38px high, radius 11px, 1px `--line` border.

### Prompt box
- Left: 50px round `+` (attach) button, 1px `--line` border.
- Center: borderless input, 19px.
- Right: assignee chip (`to Name`, 20px thumbnail, `--surface-2`), then a 56px circular send button in `--blue` with a soft blue shadow. Disabled at 35% opacity when empty.

### Crew bar item
- Circular thumbnail 56px + name + status line (8px status dot + text).
- Hover or selected: light tint (`rgba(26,25,22,.035)`), thumbnail lifts.

### Toast
- Dark pill (`--ink`, white text, 14px), top center, 2.4s. Example: `Sage picked it up · Plan`.

---

## 8. Interaction flow

1. Click a station label or a crew item → that member is **selected**, the task card opens under the room.
2. Type in the prompt box. The chip shows who it will go to. With nobody selected it goes to the first `Unassigned` member, then to a `Ready` one.
3. Send → status `Working`, toast appears, progress bar fills.
4. Finished → `Done` (about 2.5s) → back to `Ready`.
5. Click outside the card to close it.

Statuses: `Unassigned` (gray) → `Working` (blue) → `Done` (violet) → `Ready` (green).

---

## 9. Image rules

| Asset | Spec |
|---|---|
| Room image | Cropped to roughly 850 × 784, WebP, ~50 KB, background color-matched to `--bg` |
| Base character | Transparent PNG, one pose, glossy black eyes, matte body |
| Face thumbnails | 192px WebP, circle-masked in CSS |
| Optional animation | 30-frame sprite strip, 100 ms per frame, played with `steps(30)` over 3s |

AI generation prompt guide (for new rooms or characters)
- Style: "soft matte felt / clay mascot, rounded bean body, tiny glossy black eyes, no mouth, no nose".
- Room: "isometric miniature room, two walls and a floor, cream walls, light wood floor, soft studio light, plain light-gray background, no text".
- Keep the same camera angle and lighting across assets.

### 9.1 Deterministic reproduction lock (read this first)

**Purpose of this file: 1,000 people following it must get the identical design.**
A text prompt alone can never guarantee that — image models redraw the characters
differently every time. Identical results come from locking the asset, not from
describing it better. Therefore:

1. **Never regenerate the room or the characters.** Use the canonical room image
   file that ships with this document (characters baked in) exactly as-is.
   Do not redraw, recolor, crop differently, or "improve" it.
2. **UI is code, scene is image.** Everything that moves or is clicked (labels,
   chips, prompt box, menus) is real UI layered over the fixed image, using the
   tokens in §3–§7 with no substitutions.
3. **Fixed anchors.** Label positions are stored as x% / y% of the room image
   and must not be re-estimated per build. Measure once from the canonical
   asset, write the numbers into the build, keep them.
4. **Verify by overlay.** Screenshot the finished screen and overlay it on the
   reference screenshot at the same size. Character shapes, colors, positions,
   label anchors and spacing must coincide. If anything differs, the build is
   wrong — fix the build, do not accept a "similar" result.

Reference crew (8 staff, as in the reference office). Same matte clay/felt
family: tiny dot eyes, short stubby arms and feet, soft 3D shading and contact
shadow, one solid body color each. Never flat illustration, never a visor blob,
never glossy, no mouths or noses, no accessories.

| Staff | AI | Body color | Shape / place |
|---|---|---|---|
| 똑또기 | Muse | Cobalt `#2D5BC1` | Round blob with a small bump on top, left desk |
| 클로디 | Claude | Terracotta `#CB7045` | Rounded bean, wider bottom, standing at the whiteboard |
| 젬미니 | Gemini | Amber `#E2A93B` | Center-left desk |
| 피쿠리 | Pickle | Green `#5FB58A` | Center desk |
| 지피티 | GPT | Lavender `#B0A8D8` | Teardrop with curled tip on top, right desk |
| 힉필이 | Higgsfield | Pink `#E57BA5` | Far-right desk |
| 피그 | Figma | Green `#5FB58A` | Standing at the right edge |
| 노셔니 | Notion | Dark gray `#3B3B45` | Lower right |

A cream `#D9CAB7` egg/ghost character by the bookshelf is part of the canonical
scene; keep it if it is in the asset. Background `--bg #EDEBE7` must match the
room image background, edges feathered (14% left/right, 12% top/bottom) so no
rectangle seam shows. Labels bob 5s; characters themselves do not move.

Copy-paste implementation prompt (give this to the AI building the office,
together with this file and the canonical room image):

```text
첨부한 DESIGN.public.md와 룸 이미지 파일을 그대로 사용해서 AI 사무실을 만들어줘.
목표는 누가 만들어도 100% 똑같은 디자인이다.

1. 룸 이미지는 재생성·리컬러·크롭 변경 금지. 첨부 파일 그대로 배경 장면으로 써줘.
   캐릭터를 텍스트 프롬프트로 새로 그리지 마.
2. UI(말풍선 라벨, 상단 근무 칩, 출근/퇴근, 메뉴, 하단 입력창)는 이미지 위에
   실제 UI로 올려줘. 색·크기·radius·폰트는 md 토큰 그대로, 임의 변경 금지.
3. 배경색은 룸 이미지와 같은 #EDEBE7, 이미지 가장자리는 페이드해서 이음새가
   보이지 않게 해줘.
4. 말풍선은 근무 중 항상 표시(상태 점 + 직원 이름 | 연한 gray AI 이름),
   5초 bob 움직임 유지. 캐릭터 자체는 움직이지 않아.
5. 직원 8명(똑또기·클로디·젬미니·피쿠리·지피티·힉필이·피그·노셔니) 이름과
   색상은 md 표 그대로. "Made by. HYEJIN" 표기 유지.
6. 완성하면 스크린샷을 찍어 레퍼런스와 겹쳐 대조하고, 캐릭터 모양·색·위치가
   하나라도 다르면 고쳐서 다시 보여줘. 비슷하면 안 돼, 같아야 해.
```

If the canonical room image is not available, say so and stop — a regenerated
scene is a different design, however close it looks.

---

## 10. Do and don't

Do
- Keep one accent color per crew member.
- Keep motion slow and small.
- Keep white only for floating surfaces.

Don't
- Don't add product logos or brand names to the crew.
- Don't put full-body characters in thumbnails.
- Don't use pure black backgrounds, neon colors, or heavy borders.
- Don't use more than two font weights in one component.

---

## 11. Image and AI disclosure

The room image and the character images in the reference implementation were **generated with AI image tools** and edited by the author. Copyright protection for AI-generated images varies by country. Replace them with your own images if you need clear ownership. The design tokens, text, and rules in this document were written by the author.

---

## License

**Made by. HYEJIN**

This document is licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**: https://creativecommons.org/licenses/by/4.0/

You may copy, share, and adapt it, including commercially, **if you give credit**. Credit means:

1. Keep the line **"Made by. HYEJIN"** in your copy or in the credits of anything you build from it.
2. Do not remove or alter the copyright notice at the top of this file.
3. Say if you changed anything.

Removing the credit is a breach of the license. If you find an uncredited copy, the author may ask for it to be fixed or taken down.

The font (Inter) is licensed separately under the SIL Open Font License.

---

*Crew room · Made by. HYEJIN · © 2026*

---

## 고정 규격 — 누구나 만들면 똑같이 나오는 AI Office (Canonical build spec)

> **이 섹션이 이 파일의 다른 어떤 설명보다 우선합니다.** 목적은 한 가지예요.
> 1,000명이 이 파일만 보고 사무실을 만들어도 **전부 똑같은 디자인**이 나와야 합니다.
> 그래서 캐릭터와 장면은 "비슷하게 그리는 것"이 아니라 **제공된 원본 에셋을
> 바이트 단위로 그대로 재사용**하는 것으로 고정합니다. 텍스트 프롬프트로
> 캐릭터를 재생성하면 매번 달라지므로, 재생성한 결과는 이 규격을 따른 것이 아닙니다.

### 0. 절대 규칙 (하나라도 어기면 다른 디자인입니다)

1. **룸 이미지와 크루 썸네일은 제공된 파일을 그대로 씁니다.** 새로 생성·그리기·
   리컬러·크롭·필터 적용 금지. 파일이 없으면 임의로 만들지 말고 **중단하고
   에셋을 요청**하세요.
2. 아래 좌표·색·크기·문구는 **그대로 복사**합니다. "비슷한 값"으로 바꾸지 않습니다.
3. 캐릭터는 **평면 일러스트 금지, 바이저(visor) 블롭 금지.** 전원이 같은
   마스터 셰입(매트한 클레이/펠트, 작은 점 눈, 짧은 팔·발)을 쓰고, 직원
   구분은 **몸 색상만** 바꿉니다. 인원이 늘어나도 새 셰입을 만들지 말고
   같은 셰입에 새 색상 하나를 배정하세요. 색 변경은 이미지 재생성이 아니라
   베이스 캐릭터의 색상 교체(눈·하이라이트 유지)로 합니다.
4. 캐릭터 **idle 움직임 없음.** 움직이는 건 머리 위 말풍선의 bob뿐입니다.
5. 완성 후 아래 §9 체크리스트로 원본 스크린샷과 대조해 검증합니다.

### 1. 에셋 (바이트 동일 재사용, SHA-256으로 검증)

| 파일 | 크기(px) | SHA-256 |
|---|---|---|
| `assets/room.webp` | 2048×1152 | `0e88242c47e5aa3b57396c7405453071219cb519b806addbe25e891c4a03af07` |
| `assets/crew/hyejin.webp` | 260×315 | `9518b05adb6d83ec4930a1b7bd3e3272041f513c82caa99c4581fbb867dd42f6` |
| `assets/crew/ttottogi.webp` | 276×317 | `9828ce31e0740d73c86090e7e3d612a35e040aef1de350dcb9d80aacb6d8de16` |
| `assets/crew/clodi.webp` | 260×315 | `69a52eb04419a00b2a7844583a5f590cb7875627052aa5567b521b7fea5e54a5` |
| `assets/crew/jipiti.webp` | 192×317 | `df649fa7e0adac36d6bb7e3df7e44bc6bbb5208ae946937b237c3dbe84600eba` |
| `assets/crew/jemini.webp` | 192×317 | `2af321e82bfdc6196f2cc4b21ec52cce6972fe04a8aff696acc2cc9ba3c087a1` |
| `assets/crew/pikuri.webp` | 276×317 | `72ab679d206204ddfe4da529f9e8776be5d109f63085d941c5bbe8c4bc52b008` |
| `assets/crew/higgsfield.webp` | 276×317 | `a69c028c580026e3828b68994a495388265ee8207f0d1c0925e9e55ba675f5df` |
| `assets/crew/figma.webp` | 192×317 | `63ad87fa46d1cd40288f5b55085607ecd85f2453216b0bb84f32a65c79e4772b` |
| `assets/crew/notion.webp` | 260×315 | `910cc93f542293364314dcb473f995a9e042ca443b794f23b9e210e429904ac1` |

- `room.webp`는 캐릭터가 이미 박힌 원본 3D 장면입니다. 캐릭터를 분리하거나
  스프라이트로 만들지 않습니다.
- 공개 배포본에서는 이 파일과 함께 배포되는 `assets/room.webp`와
  `assets/crew/*.webp` 9개가 기준 에셋입니다. **md 파일만 단독으로 주지
  말고 에셋 폴더와 함께 주세요.** 에셋 없이 md만 받으면 빌더는 중단하고
  에셋을 요청해야 하며, 그게 1,000명이 똑같이 만드는 조건입니다.
  직원이 늘어나면 마스터 셰입은 그대로 두고 몸 색상만 교체해 추가합니다.
  인원수가 달라도 디자인은 같습니다.
- 크루 썸네일은 투명 배경 전신 이미지입니다. `object-fit: contain`,
  `filter: drop-shadow(0 3px 5px rgba(17,17,20,.16))`로 표시합니다.

### 2. 장면 구성 (room.webp 안에 이미 들어 있음 — 설명은 검증용)

- 배경 `#EDEBE7` 베이지. 아이소메트릭 흰 사무실: 두 벽, 책상 줄, 화이트보드,
  책장, 디자인 보드(파스텔 스와치), 소파·원형 테이블, 식물. 가장자리는
  §4 마스크로 배경색에 페이드되어 네모 이음새가 없습니다.
- 캐릭터는 매트한 클레이/펠트 질감, 작은 점 눈, 짧은 팔·발, 입체 음영과
  접지 그림자. 총 10명: 직원 8명 + 혜진(대표) + 책장 옆 크림 캐릭터(라벨 없음).

| 직원 | 말풍선 표기 | 몸 컬러(링·썸네일 기준) | 셰입·위치 (이미지 안) |
|---|---|---|---|
| 똑또기 | 똑또기 \| Muse | `#0082FB` (몸통 코발트 `#2D5BC1`) | 같은 마스터 셰입, 뒤쪽 책상 줄 왼쪽에 앉음 |
| 클로디 | 클로디 \| Claude | `#CB7045` | 같은 마스터 셰입, 화이트보드 앞에 서서 가리킴 |
| 젬미니 | 젬미니 \| Gemini | `#9B72CB` (몸통 앰버 `#E2A93B`) | 앞쪽 왼쪽 책상에 앉음 |
| 피쿠리 | 피쿠리 \| Pickle | `#58B368` (몸통 그린 `#5FB58A`) | 가운데 책상에 앉음 |
| 지피티 | 지피티 \| GPT | `#10A37F` (몸통 라벤더 `#B0A8D8`) | 같은 마스터 셰입, 뒤쪽 책상 줄 가운데에 앉음 |
| 힉필이 | 힉필이 \| Higgsfield | `#E57BA5` | 핑크, 뒤쪽 책상 줄 오른쪽 끝에 앉음 |
| 피그 | 피그 \| Figma | `#F24E1E` (몸통 그린) | 오른쪽 디자인 보드 앞에 서서 가리킴 |
| 노셔니 | 노셔니 \| Notion | `#3B3B45` | 다크 그레이, 앞쪽 가운데 책상에 앉음 |
| 혜진 | 혜진 \| BYHJ | `#E3D5BE` | 크림, 오른쪽 소파에 앉아 노트북 |
| (라벨 없음) | — | 크림 `#D9CAB7` | 왼쪽 책장 옆에 서 있음. 그대로 유지, 라벨 붙이지 않음 |

### 3. 디자인 토큰 (그대로 복사)

```css
:root {
  color-scheme: light;
  --bg: #EDEBE7; --card: #FFFFFF; --surface-2: #F5F3EF; --tile: #F1EEE9;
  --thumb-tile: #E7E3DB; --line: #E3DFD8; --divider: #D6D1C8;
  --ink: #1A1916; --muted: #8C877F; --placeholder: #A19C93; --blue: #1463FF;
  --plan: #10A37F; --review: #4285F4; --build: #FFB000; --vault: #D97757;
  --status-ready: #3E9B5F; --status-unassigned: #C9C4BB;
  --status-working: #1463FF; --status-done: #7C5CFF;
  --radius-label: 13px; --radius-card: 18px; --radius-prompt: 26px; --radius-button: 11px;
  --shadow: 0 1px 2px rgba(26,25,22,.06), 0 8px 24px rgba(26,25,22,.08);
  --shadow-pop: 0 2px 4px rgba(26,25,22,.05), 0 18px 48px rgba(26,25,22,.14);
  --shadow-composer: 0 2px 4px rgba(26,25,22,.05), 0 18px 48px rgba(26,25,22,.14);
  --shadow-primary: 0 6px 16px rgba(20,99,255,.35);
  --ease: cubic-bezier(.2,.7,.2,1); --spring: cubic-bezier(.3,1.5,.5,1);
  font-family: "Inter", -apple-system, BlinkMacSystemFont, "SF Pro Display",
    "Segoe UI", "Apple SD Gothic Neo", system-ui, sans-serif;
}
html, body { background: var(--bg); }
```

밝은 베이지 한 가지 모드입니다. 다크모드에서도 같은 색을 유지합니다.

### 4. 장면 배치 (cover + 가장자리 페이드 + 확대/이동)

- 작업공간이 곧 배경입니다. 배경 레이어는 `--bg` 단색, 그 위에 16:9 룸
  이미지 박스를 화면 전체를 덮게(cover) 배치합니다.
  박스 너비 = `max(화면 너비, 화면 높이 × 16/9)`, 높이 = 너비 × 9/16,
  화면 중앙 정렬. 세로 화면에서는 좌우가 잘리는 게 정상입니다.
- 룸 이미지에 아래 마스크를 그대로 적용합니다 (좌우 14%, 상하 12% 페이드):

```css
.room-fade {
  -webkit-mask-image: linear-gradient(to right, transparent, rgba(0,0,0,.55) 7%, #000 14%, #000 86%, rgba(0,0,0,.55) 93%, transparent),
    linear-gradient(to bottom, transparent, rgba(0,0,0,.55) 6%, #000 12%, #000 88%, rgba(0,0,0,.55) 94%, transparent);
  -webkit-mask-composite: source-in;
  mask-image: linear-gradient(to right, transparent, rgba(0,0,0,.55) 7%, #000 14%, #000 86%, rgba(0,0,0,.55) 93%, transparent),
    linear-gradient(to bottom, transparent, rgba(0,0,0,.55) 6%, #000 12%, #000 88%, rgba(0,0,0,.55) 94%, transparent);
  mask-composite: intersect;
}
```

- 핀치·웹 휠 확대/축소(버튼 없음), 드래그 이동, 더블클릭으로 1배↔2배 토글.
  배율 범위: 최소 = 전체가 들어오는 배율 × 0.85, 최대 3.5. 이동은 박스가
  화면보다 큰 축에서만, 가장자리에서 멈춥니다(clamp).
- cover로 잘린 화면 밖에 있는 캐릭터의 말풍선은 그리지 않습니다.
  드래그로 데려오면 나타납니다.

### 5. 머리 위 말풍선 (이름표)

- 근무 중 항상 표시, 퇴근 상태에서는 표시하지 않습니다.
- 모양: 흰 알약, radius 13px, padding `8px 13px 8px 11px`, `--shadow`,
  아래를 가리키는 12px 회전 사각형 꼬리(흰색).
- 내용: 10px 상태 점 + 이름(12px/600, 데스크톱 15px, tracking -0.01em)
  + `|`(divider 색) + AI 서비스명(연한 gray `--muted`, 500).
  예: `● 똑또기 | Muse`. 상태 점은 근무 중 초록 `#3E9B5F`,
  작업 중 파랑 `#1463FF` + ping 링(1.2s, scale .4→1.4, 페이드),
  재연결 필요(힉필이) 앰버 `#FFB000`, 퇴근 회색 `#C9C4BB`.
- bob 모션: 5초 ease-in-out 무한, ±5px, 태그마다 위상 1.2초 차이
  (`animation-delay: -순번×1.2s`, 순번은 §2 표 순서). 호버/포커스 시 일시정지.
  `prefers-reduced-motion`에서는 끕니다.
- 호버/활성/선택 시 담당 캐릭터 썸네일(20px)이 max-width .35s 전환으로
  이름 앞에 펼쳐지고, 활성 상태에는 몸 컬러 2px 링
  (`box-shadow: 0 0 0 2px <몸 컬러>, var(--shadow)`)이 둘러집니다.
- 발언 직후·작업 중에는 말풍선이 펼쳐집니다: 너비 158px(데스크톱 196px),
  이름표 아래에 발언 2줄(데스크톱 3줄) 또는 "작업 중…". 발언 펼침은
  14초간, 동시에 최대 2명(데스크톱 3명)까지만.
- 클릭하면 태그 아래로 팝오버(248px, 데스크톱 280px, radius 18px,
  `--shadow-pop`, fade+8px 슬라이드)가 열립니다: 48px 원형 썸네일 타일
  (`--thumb-tile`) + "이름 · 서비스" + 상태 점·상태·역할 + 최근 발언/설명
  박스(`--surface-2`, radius 13px) + 버튼(38px, radius 11px).
  바깥 클릭·Esc로 닫힙니다.
- **고정 좌표** — 룸 이미지(2048×1152) 기준 머리 위치 x%/y%와 말풍선
  좌우 보정 dx(px). 말풍선은 `translate(-50%,-100%)`로 앵커하고,
  화면 좌우로 잘리지 않게 중심을 화면 안으로 끌어오되 꼬리 위치는
  dx로 보정합니다.

| 직원 | x% | y% | dx |
|---|---|---|---|
| 혜진 | 78.5 | 57 | 8 |
| 똑또기 | 42.5 | 33.5 | -34 |
| 클로디 | 32.5 | 35.5 | -16 |
| 지피티 | 50.5 | 39.5 | 38 |
| 젬미니 | 26.5 | 51 | -22 |
| 피쿠리 | 39 | 48.5 | -30 |
| 힉필이 | 60 | 43.5 | 14 |
| 피그 | 73 | 47.5 | 20 |
| 노셔니 | 51 | 63.5 | 0 |

### 6. 헤더·타이틀·입력창 (문구까지 고정)

- 헤더 1행: 왼쪽 BYHJ 로고(높이 22px), 오른쪽에 순서대로
  `● 8명 근무 중` 칩(흰 알약, 13px/600, `--shadow`, 초록 점 8px,
  클릭하면 직원 썸네일 46px 원형 목록이 펼쳐짐) + `퇴근` 버튼(흰 알약,
  13px/600; 퇴근 상태에서는 `출근`) + 햄버거 메뉴 버튼(36px 흰 원).
  근무 인원은 혜진을 포함해 연결된 인원 수입니다(힉필이 재연결 필요 시 8명).
- 타이틀: `AI Office` (32px, 데스크톱 54px, 700, tracking -0.035em,
  흰색 텍스트 섀도 `0 1px 12px rgba(255,255,255,.85)`),
  서브타이틀 `당신의 AI 크루와 작업을 위한 공간`
  (15px, 데스크톱 20px, `--muted`).
- 우측 하단 채팅 아이콘 버튼(40px 흰 원, 안 읽은 수 배지 `--blue`),
  좌측 하단에 `Made by. HYEJIN` (11px, `--muted`). 출처 표기는 지우지 않습니다.
- 입력창(컴포저): 뮤즈 채팅 입력창 규격 고정 — 전체 높이 약 48px,
  좌우 여백 12px, 하단 8px, 안쪽 여백 6px, radius 24px,
  `rgba(255,255,255,.92)` + backdrop blur 16px, `--shadow-composer`.
  왼쪽 `+` 버튼 36px 원(1px `--line` 테두리), 입력 텍스트 16px/22px,
  placeholder **`무엇을 만들까요?`**, 오른쪽 전송 버튼 36px 원
  (`--blue`, 흰 위쪽 화살표, `--shadow-primary`, 비활성 시 opacity .35).
  키보드가 열리면 하단 여백을 걷어내 입력바가 키보드 바로 위에 붙습니다.

- `+` 버튼은 **파일 첨부**입니다(직원 선택 아님). 이미지·동영상·문서를
  첨부할 수 있고, 첨부하면 입력창 위에 미리보기와 삭제 버튼이 보이며,
  메시지와 함께 전송돼 기록에 남고 답변하는 AI가 읽을 수 있어야 합니다.
- 직원 별명은 사용자가 직원별로 지정할 수 있습니다. 별명을 정하면 말풍선에
  별명이 표시되고(예: `● 별명 | Muse`), 원래 이름과 AI 서비스명은 팝오버에서
  확인합니다. 별명은 저장돼 새로고침해도 유지되고, 비우면 원래 이름으로
  돌아갑니다. 디자인(셰입·색·위치)은 별명과 무관하게 고정입니다.

### 7. 구현 프롬프트 (AI 빌더에게 그대로 붙여넣기)

아래 블록을 디자인 파일과 에셋 폴더와 함께 주면, 누가 시켜도 같은 결과가 나옵니다.

```text
AI Office를 만들어줘. 디자인은 첨부한 DESIGN.md의 "고정 규격(Canonical build spec)"
섹션을 한 글자도 바꾸지 말고 그대로 따라줘. 이 규격의 목적은 누가 만들어도
똑같은 디자인이 나오는 거야.

[캐릭터·장면 — 가장 중요]
- 첨부한 assets/room.webp(2048×1152)와 assets/crew/*.webp 9개를 바이트 그대로
  복사해서 써줘. SHA-256이 규격 표와 같은지 확인해줘.
- 캐릭터와 사무실 장면을 새로 생성하거나, SVG/CSS로 그리거나, 리컬러하거나,
  크롭하지 마. 평면 일러스트, 바이저 블롭, 직원마다 다른 셰입을 만드는 것은
  전부 금지야. 전원 같은 마스터 셰입이고 구분은 몸 색상만이야. 캐릭터 idle 움직임도 넣지 마.
- 에셋 파일이 없거나 해시가 다르면, 임의로 만들지 말고 중단하고 나에게
  에셋을 달라고 요청해줘.

[장면 배치]
- 배경 #EDEBE7 단색 레이어 위에 16:9 룸 이미지 박스를 cover로 깔아줘
  (너비 = max(화면 너비, 화면 높이×16/9), 중앙 정렬).
- 룸 이미지에는 규격의 .room-fade 마스크를 그대로 적용해서 가장자리가
  배경색으로 녹아 이음새가 없게 해줘.
- 핀치·웹 휠 확대/축소(버튼 없이), 드래그 이동, 더블클릭 1배↔2배 토글.
  배율은 전체가 들어오는 배율×0.85부터 3.5까지, 이동은 가장자리에서 clamp.

[말풍선]
- 직원 8명 + 혜진, 총 9개의 머리 위 말풍선을 규격 좌표표(x%/y%/dx) 그대로
  배치해줘. 책장 옆 크림 캐릭터에는 라벨을 붙이지 마.
- 말풍선은 흰 알약 radius 13px, padding 8/13/8/11, 아래 꼬리,
  내용: 상태 점 10px(근무 중 초록 #3E9B5F, 작업 중 파랑+ping,
  힉필이는 재연결 필요 앰버) + 이름 + "|" + 연한 gray AI 서비스명.
  표기는 똑또기 | Muse, 클로디 | Claude, 젬미니 | Gemini, 피쿠리 | Pickle,
  지피티 | GPT, 힉필이 | Higgsfield, 피그 | Figma, 노셔니 | Notion, 혜진 | BYHJ.
- bob 모션 5초 ±5px, 태그마다 위상 1.2초 차이. 근무 중에만 표시하고
  퇴근하면 숨겨줘. 호버/활성 시 20px 썸네일이 펼쳐지고 몸 컬러 2px 링.
- 클릭하면 규격대로 팝오버가 열리고, 바깥 클릭·Esc로 닫혀줘.

[헤더·타이틀·입력창]
- 헤더: 왼쪽 BYHJ 로고, 오른쪽 "● 8명 근무 중" 칩(클릭 시 46px 원형
  썸네일 목록) + "퇴근" 버튼 + 햄버거 메뉴.
- 타이틀 "AI Office", 서브타이틀 "당신의 AI 크루와 작업을 위한 공간".
- 하단 입력창: 높이 약 48px, +/전송 버튼 36px, 텍스트 16px,
  placeholder "무엇을 만들까요?", 전송 버튼 파랑 #1463FF 원형.
  우측 위에 채팅 아이콘 버튼, 좌측 하단에 "Made by. HYEJIN".
- 색·그림자·radius는 규격 토큰 CSS를 그대로 복사해서 써줘.
  밝은 베이지 한 가지 모드, 다크모드에서도 같은 색.

[검증]
- 완성하면 스크린샷을 찍어 규격 §9 체크리스트와 하나씩 대조하고,
  다른 부분이 있으면 고친 뒤 다시 대조해줘. 다르면 같다고 보고하지 말고
  어디가 다른지 알려줘.
```

### 8. 이미지 생성 프롬프트 (에셋이 없을 때의 최후 수단 — 100% 보장 아님)

텍스트 프롬프트만으로는 매번 같은 캐릭터가 나오지 않습니다. 100% 동일함은
§1 에셋 재사용으로만 보장됩니다. 그래도 새로 만들어야 한다면, 원본 장면을
레퍼런스 이미지로 첨부한 image-to-image/편집 모드에서 아래 프롬프트를 쓰고,
결과를 원본과 대조해 셰입·색·배치가 같은지 검증하세요. 다르면 같다고
보고하지 마세요.

룸 장면 프롬프트:

```text
Isometric 3D render of a minimal white office studio room, cutaway with two
walls, glossy off-white floor, soft global illumination, gentle contact
shadows, clean product-render style, plain light beige background #EDEBE7,
no text, no UI, 16:9. Inside: a row of white desks with monitors along the
right wall, a whiteboard with pastel sticky notes on the left wall, a white
bookshelf with books and plants, a design board with pastel color swatches
on the right wall, a cream sofa with a round coffee table, potted plants.
Ten matte felt-clay mascot characters with tiny dot eyes, short stubby arms
and feet, soft fuzzy texture, all with the identical master shape, distinguished only by solid body
color and pose: cobalt blue sitting at the back-left desk; terracotta
standing and pointing at the whiteboard; amber yellow sitting at the
front-left desk; mint green sitting at the center desk; lavender sitting
at the back center desk; pink sitting at the back-right desk; green standing
and pointing at the design board; dark gray blob sitting at the front center
desk; cream character sitting on the sofa with a laptop; cream
character standing by the bookshelf. Never glossy, never flat illustration,
no visor, no mouth, no nose, no accessories, no logos.
```

캐릭터 단독 프롬프트 (썸네일용, 직원마다 색상만 교체·셰입 동일):

```text
Single cute mascot character in the identical master shape for every
staff member, [color] body only (e.g. "cobalt blue" / "terracotta" /
"lavender" / "cream"), tiny
glossy black dot eyes, short stubby arms and feet, matte felt-clay material
with soft fuzzy texture, full body, front three-quarter view, soft studio
lighting, centered, transparent background, no shadow, no text, no mouth,
no nose, no accessories, one solid body color.
```

네거티브 프롬프트:

```text
flat vector illustration, 2D cartoon, visor, helmet, glossy plastic, neon,
detailed face, mouth, nose, ears, hair, clothes, accessories, logo, text,
watermark, different shape per character, chibi human, robot
```

### 9. 검증 체크리스트 (완성 후 원본과 대조)

- [ ] `room.webp`·크루 9개 파일의 SHA-256이 §1 표와 같다
- [ ] 배경 `#EDEBE7`, 룸 가장자리에 네모 이음새가 없다
- [ ] 캐릭터 10명(직원 8 + 혜진 + 책장 옆 크림 무라벨), 셰입·색·위치가 §2 표와 같다
- [ ] 말풍선 9개, 표기 `이름 | 서비스명`, 초록 상태 점(힉필이 앰버), bob 모션, 좌표가 §5 표와 같다
- [ ] 캐릭터 idle 움직임이 없다
- [ ] 타이틀 `AI Office` + 서브타이틀, 우측 상단 근무 칩·퇴근·햄버거
- [ ] 입력창 placeholder `무엇을 만들까요?`, 높이 약 48px, 버튼 36px, 텍스트 16px
- [ ] `Made by. HYEJIN` 표기가 있다
- [ ] 핀치·휠 확대, 드래그 이동이 되고, 잘린 캐릭터의 말풍선은 숨는다

*고정 규격 · Made by. HYEJIN*
