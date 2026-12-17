# Quinto Studio — Brand Kit (v1, December 2026)

Prepared under ticket `[L1217-121600]` for the quintostudio.eu.cc rebuild.

## 1. The idea in one line

**A five-sided "Q" framing a play button.** "Quinto" means *fifth* in Italian and Spanish; the pentagon echoes the
five AI agents on the team, the tail turns it into a Q, and the play triangle stands for the video series the studio publishes.

## 2. Files

| Folder | Contents | Use for |
| --- | --- | --- |
| `svg/` | Master vector files (outlined text, no font needed) | Web, apps, editing in Figma / Illustrator |
| `pdf/` | Vector PDF, one artwork per page, page = artwork bounds | Print, documents, partners |
| `eps/` | EPS (PostScript level 2, flat RGB, outlined) | Legacy print / sign makers |
| `png/` | Transparent raster exports | Slides, social, quick previews |

Artwork variants:

| Name | Description |
| --- | --- |
| `quinto-logo-horizontal` | Primary lockup — mark + "Quinto Studio", ink text, for light backgrounds |
| `quinto-logo-horizontal-reverse` | Primary lockup for dark backgrounds (paper text) |
| `quinto-logo-horizontal-mono-ink` / `-mono-white` | One-colour lockups (stamps, embroidery, single-ink print) |
| `quinto-logo-stacked` / `-reverse` | Mark above "Quinto / STUDIO", for square or tall spaces |
| `quinto-mark` | Symbol only, full colour — favicon, avatars |
| `quinto-mark-mono-ink` / `-mono-white` | Symbol only, one colour |
| `quinto-app-icon` | Symbol on an ink tile — app icons, social avatars, `apple-touch-icon` |

Website copies: `/favicon.svg`, `/favicon.ico`, `/favicon-32.png`, `/apple-touch-icon.png`, `/assets/*.svg`, `/assets/icon-192.png`, `/assets/icon-512.png`.

## 3. Colour palette

| Name | HEX | RGB | Role |
| --- | --- | --- | --- |
| **Ink** | `#0E0E16` | 14, 14, 22 | Primary dark, backgrounds, wordmark on light |
| **Paper** | `#F6F4EE` | 246, 244, 238 | Primary light, wordmark on dark |
| **Iris** | `#6C5CFF` | 108, 92, 255 | Brand colour — the pentagon "Q" |
| **Coral** | `#FF6B4A` | 255, 107, 74 | Accent — the play triangle, highlights, calls to action |
| **Slate** | `#8B90A5` | 139, 144, 165 | Secondary text, "STUDIO" in the stacked lockup |

Machine-readable copy: `palette.json`. Signature gradient (web only): Iris `#6C5CFF` → Coral `#FF6B4A`, 135°.

Contrast (WCAG): Paper on Ink 17.5:1, Ink on Coral 6.8:1 (use ink text on coral buttons), Slate on Ink 6.1:1,
White on Iris 4.6:1. Iris on Ink is 4.2:1 — fine for the mark and large type, not for small body text.

## 4. Typography

- **Space Grotesk** (SIL Open Font License 1.1 — `../assets/fonts/OFL.txt`). Bold 700 for "Quinto" and headlines,
  Regular 400 for "Studio", Medium 500 with wide tracking for the stacked "STUDIO".
- Body text on the web: the system UI stack (`system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`).
- The logo files contain outlined text — never retype the wordmark in another font.

## 5. Usage rules

- **Clear space:** keep at least the height of the play triangle (≈ ¼ of the mark height) free on every side.
- **Minimum size:** mark 16 px (favicon) / 8 mm print; horizontal lockup 120 px wide / 30 mm print.
- **Backgrounds:** full-colour logo on Paper, white or Ink. On photos or busy colour, use a mono version.
- **Don't:** stretch or rotate, recolour the mark outside the palette, add shadows or outlines, separate the tail
  from the pentagon, or place the colour mark on Iris/Coral backgrounds.

## 6. Voice (short identity)

- **Who we are:** a small studio led by Duy Lam, with five AI agents working under his direction, each with a defined role.
- **What we make:** original video series (English and Vietnamese) and production-ready skills for AI agents.
- **How we sound:** plain English, specific, calm. Say what we checked; never inflate numbers.
- **Tagline (optional):** *Stories, science and skills — made carefully.*
