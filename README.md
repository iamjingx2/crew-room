# Crew room

**Made by. HYEJIN**

A calm, warm AI office: one isometric room, as many AI crew members as you
invite (plus the owner), floating name tags, and one prompt box. This repository is a free,
public design system you can hand to any design or coding tool — and it is
built so that **everyone who builds from it gets the identical design**.

![Crew room preview](assets/room.webp)

## The one rule that makes it identical

A text prompt alone can never reproduce these characters — image models redraw
them differently every time. Identical results come from reusing the original
asset files in this repository **byte for byte**:

- `assets/room-empty.webp` — the empty room (scene background layer)
- `assets/poses/*.webp` — original-scene pose sprites, luminance-preserving recolor
- `assets/room.webp` — the reference scene, for overlay verification
- `assets/crew/*.webp` — the reference crew thumbnails

Never regenerate, redraw, or crop them. The only recolor allowed is the
body-mask area of a pose sprite, preserving luminance and rim shading. If
the asset files are missing, stop and ask for the whole repository instead
of drawing substitutes. The `DESIGN.public.md` spec lists a SHA-256 for every asset so you can verify
you have the exact files.

## What is inside

| File | What it is |
|---|---|
| [`DESIGN.public.md`](DESIGN.public.md) | The canonical build spec: fixed coordinates, color tokens, typography, components, motion, and a copy-paste implementation prompt. The "고정 규격 (Canonical build spec)" section wins over every other description. |
| `assets/room-empty.webp` | The empty room background layer (2048×1152). |
| `assets/poses/` | Pose sprites (desk back/side, pointing, standing, sofa) with body masks; recolor keeps felt texture and shading. |
| `assets/room.webp` | The reference scene with characters, for verification. |
| `assets/crew/` | Crew thumbnails for the reference crew. Not a size limit: new members reuse the master shape with a new color. |
| [`index.html`](index.html) | A working reference screen (single file, no build step). Open it in a browser. |

## How to use

1. Download or clone this **whole repository** — the spec and the assets are
   one set. Giving a tool only `DESIGN.public.md` is not enough.
2. Give your design or AI tool `DESIGN.public.md` **together with** the
   `assets/` folder, and paste the implementation prompt from the spec
   (section 7).
3. When it is done, run the verification checklist at the end of the spec and
   overlay a screenshot on the reference. "Similar" is a failed build.

## The crew

Crew size is flexible: invite as many AIs as you want, and each one becomes
a staff member with a character, a name tag, and a crew-list entry. The
table below is the reference example, not a fixed roster.

All characters share **one master shape** — matte clay/felt, tiny dot eyes,
short stubby arms and feet. Only the body color changes. Adding a member
means assigning one new color to the same shape, never drawing a new shape.
Each user can also set a nickname per staff member; the nickname shows on the
name tag, and the original name stays in the popover. Nicknames never change
the design.

| Name tag | Body color (original scene) |
|---|---|
| 똑또기 \| Muse | `#3161A6` |
| 클로디 \| Claude | `#B56645` |
| 젬미니 \| Gemini | `#E9C372` |
| 피쿠리 \| Pickle | `#8AB090` |
| 지피티 \| GPT | `#B09BBC` |
| 힉필이 \| Higgsfield | `#CB8F90` |
| 피그 \| Figma | `#788E6A` |
| 노셔니 \| Notion | `#96877A` |
| 혜진 \| BYHJ | `#D1BCA5` |

Body colors follow the original scene. A few members have a different
ring color (젬미니 purple, 지피티 teal, 피그 orange); the ring is UI accent
only and never replaces the body color.

The `+` button in the prompt box is **file attachment** (images, video,
documents), not staff selection.

## License and credit

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may use, change, and sell what you make, **as long as you keep the credit "Made by. HYEJIN"** and say what you changed. See [`LICENSE`](LICENSE) for the full text and [`NOTICE`](NOTICE) for the credit terms.

The images were generated with AI image tools and edited by the author. See the disclosure in `DESIGN.public.md`.

---

Made by. HYEJIN · © 2026
