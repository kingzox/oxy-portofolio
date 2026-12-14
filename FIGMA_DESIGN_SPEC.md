# Figma Design Specification: Photography Portfolio (13 Slides, 16:9)

Build reference for replicating [index.html](file:///D:/portofolio/Photography/00_Portfolio_Selection/Figma_Slide_Preview/index.html) 1:1 in Figma.

## 1. Frame & Layout Grid
- **Frame Size:** `1920 x 1080 px` (Presentation 16:9)
- **Layout Grid (Columns):** `Count: 12`, `Type: Stretch`, `Margin: 80 px`, `Gutter: 24 px`
- **Safe Area:** Top bar `68 px`, Bottom bar `64 px`, `1 px` hairlines (`rgba(244, 241, 234, 0.22)` on dark / `rgba(20, 20, 22, 0.20)` on paper)

## 2. Color Tokens (WCAG AA Verified)
| Token | Hex | Contrast Verified | Usage |
|---|---|---|---|
| `Obsidian Charcoal` | `#0C0C0E` | `17.33:1` with Paper | Primary dark slide background |
| `Crimson Editorial` | `#8F1818` | `8.05:1` with Paper | Cover & Closing color block (from Canva reference) |
| `Crimson Light` | `#F87171` | `7.07:1` on Obsidian | Section kickers and active accents on dark |
| `Warm Paper` | `#F4F1EA` | `16.31:1` with Ink | Primary dark-mode text; light contrast background on Slides 05, 09 & 12 |
| `Paper Ink` | `#141416` | `16.31:1` on Paper | Primary text on Warm Paper slides |
| `Muted Dark` | `#B8B3A8` | `9.35:1` on Obsidian | Body copy, running headers, footers on dark |
| `Muted Light` | `#4A4640` | `8.31:1` on Paper | Body copy, running headers, footers on paper |

## 3. Typography (Google Fonts, Built Into Figma)
| Role | Font Family | Weight / Style | Size (1920x1080) |
|---|---|---|---|
| **Cover & Closing Display** | `Anton` | Regular, Uppercase | `164 to 196 px` (Line-height `90%`) |
| **Section Headlines** | `Anton` | Regular, Uppercase | `56 to 124 px` (Line-height `92 to 96%`) |
| **Editorial Accent** | `Instrument Serif` | Italic | `42 to 92 px` |
| **Body & Running Meta** | `DM Sans` | Regular 400 / SemiBold 600, `tabular-nums` | `13 to 22 px` (Line-height `158%`) |

## 4. Slide Map (No Overlaid Captions Inside Photos)
1. **Slide 01 (Cover):** Crimson `#8F1818` left (`920 px`) + clean B&W `D:\gw\profile.jpg` right (`1000 px`, `object-position: center 94%`).
2. **Slide 02 (Profile):** Left monochrome fade + clean right editorial bio and 4-row hairline practice index.
3. **Slide 03 (Contents):** 3-pillar vertical triptych (Java Heritage, Sunset Coast `1000477017`, Crimson Concept `DSC_0380`) + clickable chapter jump bar.
4. **Slide 04 (BRILian Fest: Java Heritage):** Left editorial column + tall red-carpet portrait beside right 2-row asymmetric gala/concert gallery.
5. **Slide 05 (BRILian Fest: Palawi, Warm Paper):** Panoramic forest top spread (`DSC06931-2`, `DSC06917-2`) over left story column + 3 candid frames (`DSC07029-2`, `DSC07019`, `DSC07078`).
6. **Slide 06 (Graduation Stories):** Tall left portrait, central father-daughter embrace hero over mother-daughter/candid pair, right title + auditorium + close-up.
7. **Slide 07 (Monochrome & Motion):** Left vertical essay column beside 2+3 black-and-white slow-shutter & stillness frames.
8. **Slide 08 (After Hours Flash):** Horizontal-first spread showcasing the edited corridor flash portraits (`DSC01141`, `DSC01117`, `DSC01126`, `DSC01128`, `DSC01142`).
9. **Slide 09 (Youth in Golden Light, Warm Paper):** Fashion lookbook spread for `mami - edit`.
10. **Slide 10 (Dark Concept & Light Trails):** Balanced diptych: left `680 px` 2x2 vertical crimson portraits (`DSC_0380`, `DSC_0392`, `DSC_0400`, `DSC_0403`) + right 2 full-height teal light-painting frames (`IMG_8574-2`, `IMG_8580-2`).
11. **Slide 11 (Night Sky, Auto & Street):** 3-pillar study: Night Sky (new Milky Way + Crescent Moon only), Automotive (`Car_03`, `Car_04`, `Car_01`), Morning Street (`IMG_3216`, bridge grandma `IMG_3269`, `IMG_3262`).
12. **Slide 12 (Motion, Geometry & Coast, Warm Paper):** 4-column editorial spread pairing the 2 B&W slow-shutter street motion photos (`1000438549`, `1000438550`) with golden sunlit apartment geometry (`1000434372`) and minimalist sunset coastline (`1000477017`).
13. **Slide 13 (Contact):** Crimson/Obsidian split with two closing prints (`DSC_0380`, `DSC01141`) and direct contact details (`satrioowibowo29@gmail.com`, `@str.oow`, `087824253298`).
