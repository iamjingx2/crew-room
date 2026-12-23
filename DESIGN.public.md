<!--
  Made by. HYEJIN
  Crew room design system · © 2026 HYEJIN · CC BY 4.0
  Attribution is required: keep the "Made by. HYEJIN" line (top, bottom, and in the license section) in every copy and derivative.
-->

# Crew room — Design System

**Made by. HYEJIN**

> A calm, warm AI office. One isometric room, as many AI crew members as the
> user invites, floating name tags, and one prompt box.

| | |
|---|---|
| Version | 1.5 (2026-12-23: whole-repository distribution, slot-pose layer map, implementation prompt and checklist aligned) |
| Format | Design tokens + component rules (plain text, tool-agnostic) |
| License | CC BY 4.0, attribution to **Made by. HYEJIN** required (see [License](#license)) |

---

## 1. Concept

A single screen. An isometric room fills the workspace, AI crew members sit
at their stations, and a floating name tag above each head shows who they
are. The user types one sentence into the prompt box at the bottom and the
crew picks it up.

Feel: soft, matte, felt-like materials; warm beige; generous whitespace;
gentle motion. Never glossy, never neon, never dense.

The detailed, copy-exact rules live in the "고정 규격 (Canonical build spec)"
section at the end of this file. That section wins over every other
description. This front part is the summary.

---

## 2. Crew — flexible size, one shape

**The crew size is not fixed.** The user invites as many AIs as they want,
and each invited AI becomes one staff member. Inviting or removing a member
adds or removes exactly one character, one name tag, and one entry in the
crew list. Nothing else in the design changes.

All characters share **one master shape**: matte clay/felt, tiny dot eyes,
short stubby arms and feet, soft 3D shading and a contact shadow. Staff are
distinguished **only by body color**. Never draw a new shape for a new
member, never flat illustration, never a visor blob, never glossy, no
mouths or noses, no accessories.

- New member = same master shape + one new body color, produced by recoloring
  the base character (keep the eyes and highlights unchanged), never by
  regenerating the character with an image model.
- Assign body colors in this fixed palette order, skipping colors already in
  use: cobalt `#3161A6`, terracotta `#B56645`, amber `#E9C372`, mint
  `#8AB090`, lavender `#B09BBC`, pink `#CB8F90`, green `#788E6A`,
  gray-brown `#96877A`, then repeat the palette with a lighter tint of each.
  Cream `#D1BCA5` is the owner character's color, not a staff palette color.
- Each member gets a station slot. Slots are filled in the fixed order of
  the coordinate table in the canonical spec (§5); members beyond the table
  use the overflow slots defined there.
- The owner character (cream, on the sofa) and the unlabeled cream character
  by the bookshelf are part of the reference scene, not staff. They do not
  count toward the crew size.
- **Nicknames**: each user can set a nickname per staff member. The nickname
  shows on the name tag (`● 별명 | Service`); the original name and service
  stay visible in the popover. Nicknames are saved, survive reload, and
  clearing one restores the original name. Nicknames never change the
  design (shape, color, position).
- No product logos or brand marks on the characters. The AI service name
  appears only as text in the name tag.

---

## 3. Color tokens

```css
:root {
  color-scheme: light;
  --bg: #EDEBE7; --card: #FFFFFF; --surface-2: #F5F3EF; --tile: #F1EEE9;
  --thumb-tile: #E7E3DB; --line: #E3DFD8; --divider: #D6D1C8;
  --ink: #1A1916; --muted: #8C877F; --placeholder: #A19C93; --blue: #1463FF;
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

Rules
- The page background and the room image background **must be the same
  color** (`--bg`), and the room image edges feather into it so no rectangle
  seam shows.
- One accent color per crew member. Never use two crew colors in one
  component.
- White is only for floating surfaces (name tags, cards, prompt box).
- One light beige mode. Dark mode keeps the same colors.

---

## 4. Typography and copy

| Role | Size | Weight | Color |
|---|---|---|---|
| Page title `AI Office` | 32px (desktop 54px) | 700 | `--ink`, white text shadow |
| Subtitle `당신의 AI 크루와 작업을 위한 공간` | 15px (desktop 20px) | 400 | `--muted` |
| Name tag | 12px (desktop 15px) | 600 | `--ink`, service name `--muted` 500 |
| Prompt input | 16px / 22px | 400 | `--ink`, placeholder `--placeholder` |
| Working chip | 13px | 600 | `--ink` |

- Prompt placeholder: **`무엇을 만들까요?`**
- Working chip: `● N명 근무 중`, where N is the number of invited staff
  currently working. It is computed, never hardcoded.
- Credit: `Made by. HYEJIN`, bottom left, 11px, `--muted`. Never remove it.
- Tone: short, friendly, no exclamation marks.

---

## 5. Shape, shadow, motion

- Radius: name tag 13px, popover/card 18px, prompt box 26px, small button
  11px, thumbnails circular.
- Shadows and easing: the tokens in §3, copied exactly.
- **Name tags bob**: 5s ease-in-out loop, ±5px, each tag offset by 1.2s in
  invite order. Pause on hover/focus; off under `prefers-reduced-motion`.
- **Characters do not move.** No idle animation. Only the name tags bob.
- **Working ping**: a ring around the status dot, 1.2s, scale 0.4 → 1.4,
  fading out.
- Popover: fade + 8px slide, 0.25s.

---

## 6. Layout

- The workspace is the background: `--bg` layer, then the 16:9 room image
  box covering the screen (width = `max(viewport width, viewport height ×
  16/9)`, centered). On portrait screens the sides crop; that is correct.
- Room image edges feather with the fixed mask in the canonical spec (§4):
  14% left/right, 12% top/bottom.
- Pinch and mouse-wheel zoom (no buttons), drag to pan, double-click toggles
  1× ↔ 2×. Scale range: fit × 0.85 to 3.5, pan clamped at the edges.
- Name tags of characters cropped out of view are not drawn; panning brings
  them back.
- Header: logo left; right side, in order, the `● N명 근무 중` chip, the
  `퇴근`/`출근` button, and the hamburger menu.
- Prompt box at the bottom: about 48px high, 12px side margins, radius
  24px, white at 92% with 16px backdrop blur. When the keyboard opens, the
  bottom margin collapses so the bar sits right above the keyboard.

---

## 7. Components

### Name tag (speech bubble)
- White pill, radius 13px, padding 8 / 13 / 8 / 11, floating shadow, 12px
  rotated-square tail pointing down at the character's head.
- Content: 10px status dot + name (or nickname) + `|` + AI service name in
  `--muted`. Example: `● 똑또기 | Muse`.
- Status dot: working green `#3E9B5F`, busy blue `#1463FF` with ping,
  reconnect-needed amber `#FFB000`, off-duty gray `#C9C4BB`.
- Anchored `translate(-50%,-100%)` at the slot coordinate (x% / y% of the
  room image, dx px tail correction). Coordinates are in the canonical
  spec (§5).
- Hover/active/selected: a 20px character thumbnail expands before the name;
  active state gets a 2px ring in the member's body color.
- While a member speaks or works, the tag expands (158px, desktop 196px)
  with up to 2 lines (desktop 3) for 14s, at most 2 at once (desktop 3).
- Shown only while working; hidden when off duty.

### Popover
- Clicking a tag opens a popover under it (248px, desktop 280px, radius
  18px): 48px circular thumbnail, "이름 · 서비스", status and role, latest
  message box, and buttons (38px, radius 11px). This is where the nickname
  is edited. Outside click or Esc closes it.

### Prompt box
- Left: 36px round `+` button, 1px `--line` border. **`+` is file
  attachment** (images, video, documents), never staff selection.
- Attached files show a preview with file name/size and a remove button
  above the input, are sent with the message, stay in the conversation
  record, and must be readable by the answering AI.
- Center: borderless input, 16px, placeholder `무엇을 만들까요?`.
- Right: 36px circular send button in `--blue`, white up arrow, disabled at
  35% opacity when empty.

### Crew list
- The working chip expands to the invited staff as 46px circular thumbnails.
  The list grows and shrinks with invitations; it is never a fixed count.

---

## 8. Interaction flow

1. The user invites an AI → a staff member appears: master shape, next
   palette color, next free slot, name tag, crew-list entry.
2. Click a name tag → popover with status, role, latest message, and the
   nickname editor.
3. Type in the prompt box, optionally attach files with `+`, send → the
   crew answers in the conversation; working members show the blue ping.
4. `퇴근` hides the name tags and marks everyone off duty; `출근` restores.
5. Removing a member removes their character, tag, and list entry. Their
   color and slot return to the pool.

---

## 9. Image rules — identical by asset lock

**Purpose of this file: 1,000 people building from it must get the identical
design.** A text prompt alone can never guarantee that — image models redraw
the characters differently every time. Identical results come from locking
the assets, not from describing them better.

1. **Never regenerate the room or the characters.** Use the canonical asset
   files that ship with this document (`assets/room.webp`,
   `assets/room-empty.webp`, `assets/poses/*.webp`,
   `assets/poses/meta.json`, `assets/crew/*.webp`) byte for byte. Do not
   redraw, crop differently, or "improve" them. The one recolor exception is
   a character layer: recolor only the body-mask area of the slot's pose
   sprite to the assigned palette color, preserving luminance, eyes,
   highlights, rim shading, and the contact shadow.
2. **UI is code, scene is image.** Labels, chips, prompt box, and menus are
   real UI layered over the fixed image, using the tokens above with no
   substitutions.
3. **Fixed anchors.** Slot positions are x% / y% of the room image from the
   canonical spec. Do not re-estimate them per build.
4. **Verify by overlay.** Screenshot the finished screen and overlay it on
   the reference at the same size. Shapes, colors, positions, and spacing
   must coincide. "Similar" is a failed build.
5. If the canonical assets are not available, say so and stop — a
   regenerated scene is a different design, however close it looks. Never
   hand out this md file alone. Download or clone the whole repository
   (https://github.com/iamjingx2/crew-room) so this file travels with the
   complete `assets/` folder.

The scene is two layers: `assets/room-empty.webp` (the room with no
characters) plus one character layer per staff member, using the slot pose
assets in `assets/poses/` recolored to the member's palette color. That is
what makes the visible crew size flexible. `assets/room.webp` remains the
reference scene for overlay verification and is shown unchanged for the
reference crew configuration. Layer characters keep each slot's original
pose (desk back/side, pointing, standing, sofa); never replace them with a
front pose.

---

## 10. Do and don't

Do
- Keep one accent color per crew member.
- Keep motion slow and small.
- Keep white only for floating surfaces.
- Let the crew size follow the user's invitations.

Don't
- Don't add product logos or brand names to the characters.
- Don't put full-body characters in thumbnails.
- Don't use pure black backgrounds, neon colors, or heavy borders.
- Don't hardcode a crew count anywhere (labels, chips, lists, copy).
- Don't use more than two font weights in one component.

---

## 11. Image and AI disclosure

The room image and the character images in the reference implementation were
**generated with AI image tools** and edited by the author. Copyright
protection for AI-generated images varies by country. Replace them with your
own images if you need clear ownership. The design tokens, text, and rules
in this document were written by the author.

---

## License

**Made by. HYEJIN**

This document is licensed under **Creative Commons Attribution 4.0
International (CC BY 4.0)**: https://creativecommons.org/licenses/by/4.0/

You may copy, share, and adapt it, including commercially, **if you give
credit**. Credit means:

1. Keep the line **"Made by. HYEJIN"** in your copy or in the credits of
   anything you build from it.
2. Do not remove or alter the copyright notice at the top of this file.
3. Say if you changed anything.

Removing the credit is a breach of the license. If you find an uncredited
copy, the author may ask for it to be fixed or taken down.

The font (Inter) is licensed separately under the SIL Open Font License.

---

*Crew room · Made by. HYEJIN · © 2026*

---

## 고정 규격 — 누구나 만들면 똑같이 나오는 AI Office (Canonical build spec)

> **이 섹션이 이 파일의 다른 어떤 설명보다 우선합니다.** 목적은 한 가지예요.
> 1,000명이 이 파일과 에셋 폴더를 보고 사무실을 만들어도 **전부 똑같은 디자인**이 나와야 합니다.
> 직원수는 고정하지 않습니다. 사용자가 부르는 AI 수만큼 직원이 생기고,
> 인원이 달라도 셰입·색·슬롯·UI 규칙은 같습니다.
> 그래서 캐릭터와 장면은 "비슷하게 그리는 것"이 아니라 **제공된 원본 에셋을
> 바이트 단위로 그대로 재사용**하는 것으로 고정합니다. 텍스트 프롬프트로
> 캐릭터를 재생성하면 매번 달라지므로, 재생성한 결과는 이 규격을 따른 것이 아닙니다.

### 0. 절대 규칙 (하나라도 어기면 다른 디자인입니다)

1. **룸 이미지와 크루 썸네일은 제공된 파일을 그대로 씁니다.** 새로 생성·그리기·
   리컬러·크롭·필터 적용 금지. 파일이 없으면 임의로 만들지 말고 **중단하고
   에셋을 요청**하세요. 유일한 예외는 제공 썸네일에 없는 새 직원으로,
   마스터 베이스 캐릭터의 몸 색상만 교체해(눈 유지) 만듭니다.
2. 아래 좌표·색·크기·문구는 **그대로 복사**합니다. "비슷한 값"으로 바꾸지 않습니다.
3. 캐릭터는 **평면 일러스트 금지, 바이저(visor) 블롭 금지.** 전원이 같은
   마스터 셰입(매트한 클레이/펠트, 작은 점 눈, 짧은 팔·발)을 쓰고, 직원
   구분은 **몸 색상만** 바꿉니다. 인원이 늘어나도 새 셰입을 만들지 말고
   같은 셰입에 새 색상 하나를 배정하세요. 색 변경은 이미지 재생성이 아니라
   베이스 캐릭터의 색상 교체(눈·하이라이트 유지)로 합니다.
4. 캐릭터 **idle 움직임 없음.** 움직이는 건 머리 위 말풍선의 bob뿐입니다.
5. **직원수는 유동적입니다.** 사용자가 초대한 AI 수만큼 직원을 만듭니다.
   초대하면 캐릭터·말풍선·직원 목록 항목이 하나씩 늘고, 빼면 하나씩
   줄어듭니다. 직원수를 코드·문구·칩 숫자에 고정하지 마세요. 색상은
   §2 팔레트 순서로, 자리는 §5 슬롯 순서로 배정합니다.
6. 완성 후 아래 §9 체크리스트로 원본 스크린샷과 대조해 검증합니다.
7. **장면은 두 레이어입니다.** 캐릭터 없는 빈 룸 `assets/room-empty.webp`
   위에 직원별 캐릭터 레이어(`assets/poses/` 포즈 스프라이트를 휘도 보존 재색상으로 교체)를 얹습니다. 그래서 보이는 직원수도 유동적입니다. `room.webp`는
   대조 검증용 기준 장면으로 유지합니다. 레이어 캐릭터는 슬롯별 원본
   자세(책상 앉기 뒷모습·옆모습, 가리키기, 서기, 소파 앉기)를 그대로
   쓰며, 정면 포즈로 바꾸지 않습니다.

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
| `assets/room-empty.webp` | 2048×1152, 778342 bytes | `92dbbacfc3cda1ccc3fe0ec968e8bee94834904a67f938ad59e4aa6d5ad11f85` |
| `assets/poses/desk-yellow-mask.webp` | — | `0b2c5ece2210b0e9a2882c823e3238cf31d26e52a4fec020473be5fd4e881dfc` |
| `assets/poses/stand-bookshelf.webp` | — | `2b4598a8488bebd490adad57dbc8fadc668041941e388aa6c323a0a851628d7b` |
| `assets/poses/point-whiteboard-rim.webp` | — | `2c406594c7f889b74fc3910926b27be6aff1eb4f8c1ca4ba817b545f31c13391` |
| `assets/poses/desk-blue.webp` | — | `3244f00c6b0108a9b13e10b4fdf0b771a3899b8053cfe4ff4d298a80768d215b` |
| `assets/poses/desk-mint.webp` | — | `4b6cfd7003db658e1a28894b3dedb78b207e5ff40e9ab824c78c02e014401ec6` |
| `assets/poses/desk-grey.webp` | — | `4f43231189042a10c0c5b7f085f7b57d7a78917a5a0d64df144771fe9eb9c209` |
| `assets/poses/point-whiteboard-mask.webp` | — | `546f9de587ef4fa6d8a612f288dc8be95146506d612583d6f2744c2e6f0c1c3f` |
| `assets/poses/desk-lavender-mask.webp` | — | `55e3b3050fe0076fbb35e269c985a9d732aa3ead99c4ecf1cc5ba15f843a1431` |
| `assets/poses/desk-pink.webp` | — | `5a7e93fdcd672c3c962bfba6e133f34e5491140aec11ae6b9b43eaabd71aaa65` |
| `assets/poses/desk-pink-rim.webp` | — | `78d5f12d457f5697fcdf0794edb847fc2c9b73ff2fdada12bcf679945c8af9d9` |
| `assets/poses/point-whiteboard.webp` | — | `7d24fe72f4466214c63b7392f1f5f03232da6ec4ea7423f4637c85ce71f96dd8` |
| `assets/poses/desk-yellow-rim.webp` | — | `820e6c363fcf16e303d5758497fbdef776d885857d3b5977f39e9cda71a5ed9b` |
| `assets/poses/stand-bookshelf-rim.webp` | — | `823a1140e74a48783f43d3eae0828405036a0123b041c595d5e1bedc7ac7d4e6` |
| `assets/poses/sofa.webp` | — | `8f51c257f31008dbc68254ecc63a787b7c604a2780397be11fa052ed9a5955d0` |
| `assets/poses/desk-grey-rim.webp` | — | `9a448a18fb5d467e69450e43a59851474cdb4d5ab76c7b2b8202bfbec0f408a5` |
| `assets/poses/point-board-mask.webp` | — | `aa5bf36a1f15933840145345ee9b380ee0f5f771dbc2e53a2351627cd6bd6745` |
| `assets/poses/desk-pink-mask.webp` | — | `ac0398cfe27ded5bfa1aba58493aabeb82720e0e2161c134958821b34f8db41b` |
| `assets/poses/desk-blue-rim.webp` | — | `aeba48232cc28c870202d13bf6531a74496d6be3bf456215cebaf6275b7d0328` |
| `assets/poses/point-board.webp` | — | `b469bf113123ced118adb02a6c4662dd78fb4946234be179b7e3b5d383d70d69` |
| `assets/poses/stand-bookshelf-mask.webp` | — | `b4a2e3cb1c378f19ac335b034d16ac2b019316f4c14ae20a6b562b4e7bb693a8` |
| `assets/poses/desk-yellow.webp` | — | `bea75ea82e3f995c4ca0c1ce38a9b47a8a9b27c1c7b15a97e3b62c49b9c4af56` |
| `assets/poses/desk-mint-mask.webp` | — | `c1ea55a0ff6321dac5419c504d6cddcc5a80d062453563b1f851735efc43a4be` |
| `assets/poses/meta.json` | — | `c5558fc5434533f7e24129389976ae12751fb9a0800163a5ad33c581cac8b0d5` |
| `assets/poses/sofa-mask.webp` | — | `c55a6e20378802460a29478c68ddf51abd6342b2340cfb3805d48531d87b9d8a` |
| `assets/poses/desk-grey-mask.webp` | — | `d2bbadda8810366d1d07930f1d01d1ca807adc38c8130919a981a5d22208aad1` |
| `assets/poses/sofa-rim.webp` | — | `d59711cbda87590c4e98c59eecee9b902f8331b3251a15e878195f6f8f38dad6` |
| `assets/poses/desk-lavender-rim.webp` | — | `d5b816889855608255a87339d1a5a2b04169aeb5254324f6450b4e644ee80b6f` |
| `assets/poses/point-board-rim.webp` | — | `d603aedcc7f7e8e34bcbcd305e06be19ca032a41ebfd5bd404a32b0112b593aa` |
| `assets/poses/desk-blue-mask.webp` | — | `eb3488a3a477c26e23c1fd700fe8ac7e2fdd014a64e5c6c7a8189112ac98abb2` |
| `assets/poses/desk-mint-rim.webp` | — | `efdb3ddfe799a2f6981a13825b51bc13679f78c1dae317fc279857ece0447d11` |
| `assets/poses/desk-lavender.webp` | — | `f1b6901b5dd8ad7b637ec7d0dcb91939f9571b5faaf8241b6020913419e5d17a` |

- `room.webp`는 캐릭터가 이미 박힌 원본 3D 장면입니다. 캐릭터를 분리하거나
  스프라이트로 만들지 않습니다.
- 공개 배포본의 기준 에셋은 `assets/room.webp`,
  `assets/room-empty.webp`, `assets/poses/` 전체(포즈·마스크·림·
  `meta.json`), `assets/crew/*.webp` 9개입니다. **md 파일만 단독으로
  주지 말고 저장소 전체(또는 이 파일+`assets/` 폴더 전체)를 주세요.**
  저장소 주소는 https://github.com/iamjingx2/crew-room 입니다. 에셋 없이
  md만 받으면 빌더는 중단하고 에셋을 요청해야 하며, 그게 1,000명이
  똑같이 만드는 조건입니다.
  직원이 늘어나면 마스터 셰입은 그대로 두고 몸 색상만 교체해 추가합니다.
  인원수가 달라도 디자인은 같습니다. 위 9개는 기준 예시 구성의 썸네일이며
  직원수 상한이 아닙니다.
- 크루 썸네일은 투명 배경 전신 이미지입니다. `object-fit: contain`,
  `filter: drop-shadow(0 3px 5px rgba(17,17,20,.16))`로 표시합니다.

### 2. 장면 구성 (room.webp 안에 이미 들어 있음 — 설명은 검증용)

- 배경 `#EDEBE7` 베이지. 아이소메트릭 흰 사무실: 두 벽, 책상 줄, 화이트보드,
  책장, 디자인 보드(파스텔 스와치), 소파·원형 테이블, 식물. 가장자리는
  §4 마스크로 배경색에 페이드되어 네모 이음새가 없습니다.
- 캐릭터는 매트한 클레이/펠트 질감, 작은 점 눈, 짧은 팔·발, 입체 음영과
  접지 그림자. 기준 장면에는 직원 예시 8명 + 혜진(대표) + 책장 옆 크림
  캐릭터(라벨 없음)가 들어 있습니다. 이 구성은 예시이며 직원수는 사용자가
  초대한 AI 수만큼 유동적입니다. 아래 표는 슬롯 배정 순서와 색상 예시입니다. 몸통색은 원본 장면 색이
  기준이며, 링 색상과 다를 수 있습니다. 캐릭터 레이어에는 몸통색을 씁니다. 포즈는 슬롯별 원본 자세(책상 앉기
  뒷모습·옆모습, 가리키기, 서기, 소파 앉기)를 따르고, 재색상은 휘도를
  유지해 펠트 질감·음영을 살립니다. 정면 단색 캐릭터로 바꾸지 마세요. 기본 직원 구성에서는 원본 장면
  (`assets/room.webp`)을 그대로 표시해 원본과 픽셀 단위로 같게 하고,
  초대·제거로 구성이 바뀔 때만 빈 룸+레이어로 전환하세요. 몸통색은
  원본에서 실측한 파스텔 값을 쓰고 원색 팔레트를 쓰지 마세요. 외곽 림 셰이딩 맵(`*-rim.webp`)을
  재색상 결과에 곱해 원본 외곽 음영을 유지하세요. 검은 테두리는 금지입니다.

| 슬롯 순서 예시 직원 | 말풍선 표기 | 몸통색(원본 장면 기준) / 링 색상 | 셰입·위치 (이미지 안) |
|---|---|---|---|
| 똑또기 | 똑또기 \| Muse | `#3161A6` / 링 `#0082FB` | 같은 마스터 셰입, 뒤쪽 책상 줄 왼쪽에 앉음 |
| 클로디 | 클로디 \| Claude | `#B56645` | 같은 마스터 셰입, 화이트보드 앞에 서서 가리킴 |
| 젬미니 | 젬미니 \| Gemini | `#E9C372` / 링 `#9B72CB` | 앞쪽 왼쪽 책상에 앉음 |
| 피쿠리 | 피쿠리 \| Pickle | `#8AB090` / 링 `#58B368` | 가운데 책상에 앉음 |
| 지피티 | 지피티 \| GPT | `#B09BBC` / 링 `#10A37F` | 같은 마스터 셰입, 뒤쪽 책상 줄 가운데에 앉음 |
| 힉필이 | 힉필이 \| Higgsfield | `#CB8F90` | 핑크, 뒤쪽 책상 줄 오른쪽 끝에 앉음 |
| 피그 | 피그 \| Figma | `#788E6A` / 링 `#F24E1E` | 오른쪽 디자인 보드 앞에 서서 가리킴 |
| 노셔니 | 노셔니 \| Notion | `#96877A` | 다크 그레이, 앞쪽 가운데 책상에 앉음 |
| 혜진 | 혜진 \| BYHJ | `#D1BCA5` | 크림, 오른쪽 소파에 앉아 노트북 |
| (라벨 없음) | — | 크림 `#D1BBA4` | 왼쪽 책장 옆에 서 있음. 그대로 유지, 라벨 붙이지 않음 |

### 3. 디자인 토큰 (그대로 복사)

```css
:root {
  color-scheme: light;
  --bg: #EDEBE7; --card: #FFFFFF; --surface-2: #F5F3EF; --tile: #F1EEE9;
  --thumb-tile: #E7E3DB; --line: #E3DFD8; --divider: #D6D1C8;
  --ink: #1A1916; --muted: #8C877F; --placeholder: #A19C93; --blue: #1463FF;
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
  재연결 필요 직원 앰버 `#FFB000`, 퇴근 회색 `#C9C4BB`.
- bob 모션: 5초 ease-in-out 무한, ±5px, 태그마다 위상 1.2초 차이
  (`animation-delay: -순번×1.2s`, 순번은 초대 순서). 호버/포커스 시 일시정지.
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

슬롯 배정은 위 표 순서(혜진 제외)대로 초대 순서에 맞춰 합니다. 표의 슬롯을
넘는 직원은 오버플로 슬롯을 씁니다. 아래 좌표는 1·4·8·12명 렌더링으로
겹침을 검증한 최종값입니다(x%, 바닥 기준 y%, 캐릭터 너비 %, 말풍선 lift px).
1행: (20,69,5.5,18) (33,73,5.8,0) (44,79,6.0,18) (62,78,6.1,0) (74,74,5.9,18)
2행: (26,81,6.3,0) (40,84,6.5,18) (54,86,6.7,0) (68,84,6.5,18) (80,81,6.3,0)
오버플로 직원은 색상 교체한 마스터 셰입 캐릭터 에셋을 그 위치에 세우고
말풍선은 같은 규칙으로 답니다. 13명을 넘는 배치는 아직 검증되지 않았습니다.

**슬롯별 포즈 에셋 고정표** — 초대 순서대로 아래 슬롯을 배정합니다.
레이어 모드에서는 `assets/room-empty.webp` 위에 각 포즈 스프라이트를
`assets/poses/meta.json`의 `spriteBox`(2048×1152 원본 좌표
`[left, top, right, bottom]`) 위치·크기 그대로 얹습니다. 몸통 재색상은
같은 이름의 `-mask.webp`가 255인 영역에만 적용하고, 원본 휘도 비율을
압축 없이 곱해 질감·음영을 유지한 뒤 `-rim.webp` 림 셰이딩을 곱합니다.
눈·하이라이트·노트북·접지 그림자는 바꾸지 않습니다.

| 초대 순서 슬롯 | 포즈 에셋 |
|---|---|
| 1 | `assets/poses/desk-blue.webp` |
| 2 | `assets/poses/point-whiteboard.webp` |
| 3 | `assets/poses/desk-lavender.webp` |
| 4 | `assets/poses/desk-yellow.webp` |
| 5 | `assets/poses/desk-mint.webp` |
| 6 | `assets/poses/desk-pink.webp` |
| 7 | `assets/poses/point-board.webp` |
| 8 | `assets/poses/desk-grey.webp` |
| 대표(고정) | `assets/poses/sofa.webp` |
| 책장 옆 크림(고정, 라벨 없음) | `assets/poses/stand-bookshelf.webp` |
| 오버플로 | `assets/poses/point-board.webp`를 오버플로 좌표에 세우고, 짝수 번째 오버플로 직원은 좌우 반전합니다 |

기본 기준 구성(위 8슬롯+대표+책장 옆 크림)에서는 레이어 합성 대신
`assets/room.webp` 원본 장면을 그대로 표시합니다. 초대·제거로 구성이
바뀌면 빈 룸+레이어로 전환합니다.

### 6. 헤더·타이틀·입력창 (문구까지 고정)

- 헤더 1행: 왼쪽 BYHJ 로고(높이 22px), 오른쪽에 순서대로
  `● N명 근무 중` 칩(흰 알약, 13px/600, `--shadow`, 초록 점 8px,
  클릭하면 직원 썸네일 46px 원형 목록이 펼쳐짐) + `퇴근` 버튼(흰 알약,
  13px/600; 퇴근 상태에서는 `출근`) + 햄버거 메뉴 버튼(36px 흰 원).
  N은 초대한 직원 중 근무 중인 수로 계산합니다. 숫자를 고정하지 마세요.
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
- 저장소 전체에서 assets/room.webp, assets/room-empty.webp,
  assets/poses/ 전체(포즈·마스크·림·meta.json), assets/crew/*.webp 9개를
  바이트 그대로 복사해서 써줘. SHA-256이 규격 표와 같은지 확인해줘.
- 기본 기준 구성에서는 assets/room.webp 원본 장면을 그대로 표시해줘.
  초대·제거로 구성이 바뀌면 assets/room-empty.webp 위에 규격의
  슬롯별 포즈 에셋 고정표와 meta.json spriteBox 좌표대로 캐릭터 레이어를
  얹어줘. 오버플로는 point-board 포즈를 쓰고 짝수 번째는 좌우 반전해줘.
- 캐릭터와 사무실 장면을 새로 생성하거나, SVG/CSS로 그리거나, 크롭하지 마.
  재색상은 포즈 스프라이트의 -mask 영역에만, 휘도 비율과 -rim 셰이딩을
  유지해서 몸 색상만 바꿔줘. 평면 일러스트, 바이저 블롭, 정면 포즈로
  교체, 직원마다 다른 셰입은 전부 금지야. 전원 같은 마스터 셰입이고
  구분은 몸 색상만이야. 캐릭터 idle 움직임도 넣지 마.
- 에셋 파일이 없거나 해시가 다르면, 임의로 만들지 말고 중단하고 나에게
  저장소 전체를 달라고 요청해줘. md만으로는 만들지 마.

[장면 배치]
- 배경 #EDEBE7 단색 레이어 위에 16:9 룸 이미지 박스를 cover로 깔아줘
  (너비 = max(화면 너비, 화면 높이×16/9), 중앙 정렬).
- 룸 이미지에는 규격의 .room-fade 마스크를 그대로 적용해서 가장자리가
  배경색으로 녹아 이음새가 없게 해줘.
- 핀치·웹 휠 확대/축소(버튼 없이), 드래그 이동, 더블클릭 1배↔2배 토글.
  배율은 전체가 들어오는 배율×0.85부터 3.5까지, 이동은 가장자리에서 clamp.

[말풍선]
- 직원수는 고정하지 마. 사용자가 초대한 AI 수만큼 직원을 만들고, 각자
  머리 위 말풍선을 규격 좌표표(x%/y%/dx) 슬롯 순서대로 배치해줘. 슬롯을
  넘으면 규격의 오버플로 슬롯을 써줘. 대표 캐릭터 말풍선은 기준 장면
  그대로 두고, 책장 옆 크림 캐릭터에는 라벨을 붙이지 마.
- 말풍선은 흰 알약 radius 13px, padding 8/13/8/11, 아래 꼬리,
  내용: 상태 점 10px(근무 중 초록 #3E9B5F, 작업 중 파랑+ping,
  재연결 필요 직원은 앰버) + 이름 + "|" + 연한 gray AI 서비스명.
  표기 예시는 똑또기 | Muse, 클로디 | Claude, 젬미니 | Gemini, 피쿠리 | Pickle,
  지피티 | GPT, 힉필이 | Higgsfield, 피그 | Figma, 노셔니 | Notion, 혜진 | BYHJ이고,
  새 직원은 같은 형식으로 추가해줘. 전원 같은 마스터 셰입에 몸 색상만
  규격 팔레트 순서로 배정해줘.
- bob 모션 5초 ±5px, 태그마다 위상 1.2초 차이. 근무 중에만 표시하고
  퇴근하면 숨겨줘. 호버/활성 시 20px 썸네일이 펼쳐지고 몸 컬러 2px 링.
- 클릭하면 규격대로 팝오버가 열리고, 바깥 클릭·Esc로 닫혀줘.

[헤더·타이틀·입력창]
- 헤더: 왼쪽 BYHJ 로고, 오른쪽 "● N명 근무 중" 칩(N은 근무 중인 직원 수로
  계산, 클릭 시 46px 원형 썸네일 목록) + "퇴근" 버튼 + 햄버거 메뉴.
- 타이틀 "AI Office", 서브타이틀 "당신의 AI 크루와 작업을 위한 공간".
- 하단 입력창: 높이 약 48px, +/전송 버튼 36px, 텍스트 16px,
  placeholder "무엇을 만들까요?", 전송 버튼 파랑 #1463FF 원형.
  + 버튼은 파일 첨부(이미지·동영상·문서)야. 직원 선택이 아니야. 첨부하면
  미리보기와 삭제 버튼이 뜨고, 메시지와 함께 전송돼 기록에 남으며 답변
  AI가 읽을 수 있어야 해.
- 직원 별명은 사용자가 직원별로 지정할 수 있게 해줘. 별명을 정하면
  말풍선에 별명이 뜨고(예: ● 별명 | Muse), 원래 이름과 AI 서비스명은
  팝오버에서 보여줘. 별명은 저장돼 새로고침해도 유지되고 비우면 원래
  이름으로 돌아가. 별명이 디자인(셰입·색·위치)을 바꾸면 안 돼.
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
Matte felt-clay mascot characters, one per invited AI staff member, with tiny dot eyes, short stubby arms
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

- [ ] `room.webp`·`room-empty.webp`·`poses/` 전체·크루 9개 파일의 SHA-256이 §1 표와 같다
- [ ] 기본 구성은 원본 장면 그대로이고, 초대·제거 시 빈 룸+슬롯별 포즈 레이어로 전환되며 정면 포즈로 바뀌지 않는다
- [ ] 배경 `#EDEBE7`, 룸 가장자리에 네모 이음새가 없다
- [ ] 기준 장면 캐릭터(예시 직원 + 혜진 + 책장 옆 크림 무라벨)의 셰입·색·위치가 §2 표와 같고, 직원수는 초대한 AI 수와 같다
- [ ] 말풍선 수가 직원수와 같고, 표기 `이름 | 서비스명`, 상태 점, bob 모션, 좌표가 §5 슬롯 규칙과 같다
- [ ] 캐릭터 idle 움직임이 없다
- [ ] 타이틀 `AI Office` + 서브타이틀, 우측 상단 근무 칩·퇴근·햄버거
- [ ] 입력창 placeholder `무엇을 만들까요?`, 높이 약 48px, 버튼 36px, 텍스트 16px
- [ ] `+` 버튼이 파일 첨부를 열고, 첨부 미리보기·삭제·전송·기록 반영이 된다
- [ ] 직원 별명을 지정·초기화할 수 있고 새로고침해도 유지된다
- [ ] 직원수를 고정 숫자로 박은 곳이 없다(칩 숫자·목록·말풍선 모두 계산값)
- [ ] `Made by. HYEJIN` 표기가 있다
- [ ] 핀치·휠 확대, 드래그 이동이 되고, 잘린 캐릭터의 말풍선은 숨는다

*고정 규격 · Made by. HYEJIN*
