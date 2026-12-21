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
| Version | 1.0 |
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
