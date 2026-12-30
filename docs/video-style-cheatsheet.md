# K Productions website style cheat sheet for video

Source reference is the website at commit `2ebb948`. The styles and six titles were read from the repository and checked against the live site in a Windows browser. Website values below assume the normal 16 CSS pixel root size. The 1920 × 1080 preset is a proposed video adaptation.

## Quick title recipe

Use **Segoe UI Bold in warm white** for the setup. Put the payoff on a new line in **Georgia Italic in pale lime**, at the same font size. Keep both left aligned and tighten the tracking. Use a dark olive-black background with a soft olive light in the upper right.

The website font stack is `Aptos, Segoe UI, Arial, sans-serif`. This Windows browser actually resolves the sans-serif text to Segoe UI. Georgia Italic and Consolas Bold also resolved to installed fonts. The site does not bundle these fonts, so another machine can resolve the fallback stack differently.

## Fonts and type settings

| Element | Website specification | Practical video font |
| --- | --- | --- |
| Slide setup | Aptos / Segoe UI / Arial, weight **710**, normal style | **Segoe UI Bold** |
| Slide payoff | Georgia, weight **400**, italic | **Georgia Italic** |
| Small category label | ui-monospace / Consolas / monospace, weight **650**, uppercase | **Consolas Bold** |
| Body copy | Aptos / Segoe UI / Arial, weight **400** | **Segoe UI Regular** |
| Price and watch link | Inherited sans-serif, weight **700** | **Segoe UI Bold** |

The browser reports CSS weight 710 for slide setups but draws the installed Segoe UI Bold face. Labels have CSS weight 650 and draw Consolas Bold. Select those named font faces in the video editor. Use Georgia's actual Italic face for the payoff.

| Setting | Setup | Payoff | Category label |
| --- | --- | --- | --- |
| Fill | `#F4EFE4` | `#D8EB9D` | `#D8EB9D` |
| Letter spacing | **−0.062 em** | **−0.064 em** | **+0.105 em** |
| Tracking in apps using 1/1000 em | **−62** | **−64** | **+105** |
| Line height / leading | **99% of font size** | **99% of font size** | **140%** |
| Case | Sentence case | Sentence case | UPPERCASE |

Both title parts share a font size. The payoff is a separate block with an additional top gap of **0.07 em**. At 84 px, that gap is 5.88 px. Browser line boxes and video text boxes can position glyphs differently, so use these as the starting values and check the visual spacing.

Desktop title size is `clamp(2.35rem, 4.3vw, 4.6rem)`, equivalent to a 37.6 px minimum, 4.3% of viewport width, and a 73.6 px maximum. At a 1440 px browser viewport it is **61.92 px**. At 1920 px it caps at **73.6 px**. At widths up to 760 px, the site uses `clamp(2.25rem, 8vw, 4.6rem)`.

The label is **11.52 px**, with **1.2096 px** letter spacing. Body text in these slides is **16 px**, with **25.6 px** leading and a maximum width of **460 px**. Price text is **14.08 px**. The small square before the label is **7 × 7 px**, in the accent color.

## Color swatches

| Use | Hex | RGB |
| --- | --- | --- |
| Main site background, ink | `#111210` | 17, 18, 16 |
| Slide background, panel | `#191C17` | 25, 28, 23 |
| Main text, warm white | `#F4EFE4` | 244, 239, 228 |
| Secondary text, muted | `#BCBCB0` | 188, 188, 176 |
| Accent and italic payoff, pale lime | `#D8EB9D` | 216, 235, 157 |
| Dividers and outlines | `#383B31` | 56, 59, 49 |
| Slide background's olive light | `#303B26` | 48, 59, 38 |
| Media backing's center light | `#313929` | 49, 57, 41 |
| Inactive slide indicators | `#888E7E` | 136, 142, 126 |

Use these RGB colors in an sRGB reference composition. The website color values alone do not define a video export color pipeline. Compare the rendered result in your chosen video color space.

## Stinger gradient for video

The latest K Productions stinger uses an After Effects Gradient Ramp with these two colors.

| Ramp color | Hex | RGB |
| --- | --- | --- |
| Muted blue-teal | `#2B4047` | 43, 64, 71 |
| Deep blue-black | `#05080B` | 5, 8, 11 |

Reuse the existing stinger composition's ramp direction, endpoints, and ramp shape to match that video. Those settings have not been supplied here.

Pair this gradient with the same **warm-white setup text** (`#F4EFE4`), **pale-lime italic payoff** (`#D8EB9D`), and **muted supporting copy** (`#BCBCB0`). Keep the Segoe UI Bold / Georgia Italic title pairing and tracking from this sheet.

This cooler background is a compatible option for the six-card video promotion and gives it continuity with the existing stinger. The website's olive gradient remains the reference for matching the website itself.

## Gradients and surface treatment

The six-slide block uses this exact background, with a thin `#383B31` top border.

```css
background:
  radial-gradient(ellipse at top right, #303b26, transparent 70%),
  #191c17;
```

For a video background, make a solid `#191C17` layer. Place a broad elliptical `#303B26` light at the upper-right corner, fading smoothly to zero opacity across the frame. The lower-left should read as the base panel color. The 70% stop belongs to CSS radial-gradient geometry and is not simply 70% of the frame width.

The media area's backing uses a separate centered gradient.

```css
background: radial-gradient(ellipse at center, #313929, #111210);
```

Standard film stills cover that media backing completely. It is most apparent around contained artwork such as the portrait poster.

Title text uses solid fills. Shapes are rectangular, with restrained one-pixel outlines. The visual hierarchy comes from typography, spacing, and the warm-white/lime pairing.

The opening hero uses dark overlays over its photograph.

```css
background:
  linear-gradient(
    90deg,
    #111210f5 0%,
    #111210d9 23%,
    #11121075 51%,
    #1112100a 87%
  ),
  linear-gradient(0deg, #111210e8 1%, transparent 35%);
```

Those horizontal overlay stops are approximately 96%, 85%, 46%, and 4% opacity. The bottom overlay begins around 91% opacity and fades out by 35%.

## Six title cards

Keep the category label above each two-part title. The setup is bold warm white and the payoff is lime Georgia Italic.

| Slide | Category label | Setup | Payoff |
| --- | --- | --- | --- |
| 1 | SEASON FILMS | Not a slideshow. | A movie. |
| 2 | PROGRAM STINGER | Make a statement | on the first play. |
| 3 | SEASON POSTER | Not a collage. | The movie poster. |
| 4 | SPOTLIGHT STORIES | Not a reel. | Just the real. |
| 5 | PERSONALLY THERE | Anyone can cut clips. | We were there. |
| 6 | ORIGINAL MUSIC | We ran out of songs. | So we made our own. |

The source has **no period after “Make a statement”** on slide 2, and its payoff begins with lowercase “on”. Each payoff starts on a new line. Allow longer phrases to wrap within their text column and keep their words intact.

## Suggested 1920 × 1080 video preset

These are production starting values selected to carry the website style into a full video frame.

| Element | Suggested setting |
| --- | --- |
| Canvas | 1920 × 1080 |
| Left and right safe margin | 96 px |
| Text column | 820 px |
| Gap between text and image | 80 px |
| Media column | 828 px wide, approximately 466 px tall for 16:9 |
| Setup | Segoe UI Bold, **84 px**, tracking **−62**, fill `#F4EFE4` |
| Payoff | Georgia Italic, **84 px**, tracking **−64**, fill `#D8EB9D` |
| Title leading | Start at **83.16 px** |
| Extra gap before payoff | Approximately **6 px** |
| Category label | Consolas Bold, **18 px**, tracking **+105**, lime |
| Category square | 10 × 10 px, lime |
| Body copy | Segoe UI Regular, **24 px**, leading about **38 px**, muted |
| Optional watch link | Segoe UI Bold, **24 px**, lime |
| Background | `#191C17` with the upper-right olive light |
| Alignment | Left-align the label, setup, payoff, body, and any link |

Build all six cards from one master composition. Judge the longest titles at the chosen text width before duplicating it. For 3840 × 2160 delivery, double the pixel sizes and positions, while keeping the same tracking and relative leading.

The website itself has a centered **1220 px maximum content width**. Its slide grid splits the usable width in a **1 : 0.9** ratio with a gap up to **72 px**. At a 1440 px viewport, the content starts at x = 110 px, the text column is about 604 px, and the media column is about 544 px. At 1920 px, that shell still stays 1220 px wide. The video preset expands the composition for a video frame.

## Timing for a faithful adaptation

The website's title reveal is a **600 ms ease-out opacity fade**. The setup begins immediately. The payoff and description begin **1.3 seconds after the setup begins**, each with the same 600 ms fade. Both are fully visible around 1.9 seconds after reveal begins.

Each slide has a **9-second automatic rotation interval** under normal motion settings. Sliding between cards uses a **360 ms horizontal transition** with `cubic-bezier(.22,.65,.32,1)`. The opacity fade has no title scale or position change. These are website timings; choose the video hold length for the edit.

At 30 fps, 600 ms is 18 frames and 1.3 seconds is 39 frames. At 60 fps they are 36 and 78 frames. A 360 ms transition is about 11 frames at 30 fps or 22 frames at 60 fps.

## Source files

- `src/styles/site.css` holds colors, the font stack, heading weight, labels, and the hero overlays.
- `src/styles/differentiators.css` holds title sizes, spacing, gradients, and reveal timing.
- `src/data/differentiators.ts` holds the six category labels and exact title phrases.
- `src/lib/carousel.ts` holds the horizontal transition.
- `src/components/DifferentiatorCarousel.astro` sets the nine-second rotation interval.

