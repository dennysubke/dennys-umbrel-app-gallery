# YarrTube gallery sources

## Upstream artwork and screenshots

All screenshots below are original upstream documentation screenshots stored in the YarrTube v1.0.1 source tree at commit `ee86d4c3c8bbe19e0a15dc602f9ab471c77c2b0e`. They depict real YarrTube interfaces, including the original upstream example library. The visible `edge` badge is part of the upstream screenshots and has not been edited.

- `logo.png`: unchanged 512 × 512 upstream application icon from [web/public/icon-512.png](https://github.com/sergigp/yarrtube/blob/ee86d4c3c8bbe19e0a15dc602f9ab471c77c2b0e/web/public/icon-512.png).
- `1.webp`: home and continue-watching view from [doc/screenshot.jpeg](https://github.com/sergigp/yarrtube/blob/ee86d4c3c8bbe19e0a15dc602f9ab471c77c2b0e/doc/screenshot.jpeg).
- `2.webp`: browser playback and Up next view from [doc/watching.jpeg](https://github.com/sergigp/yarrtube/blob/ee86d4c3c8bbe19e0a15dc602f9ab471c77c2b0e/doc/watching.jpeg).
- `3.webp`: category feed from [doc/category.jpeg](https://github.com/sergigp/yarrtube/blob/ee86d4c3c8bbe19e0a15dc602f9ab471c77c2b0e/doc/category.jpeg).

The original MIT license, copyright Sergi Gonzalez, is included as `LICENSE`. Video titles, thumbnails and other examples remain as shown by upstream; they are not generated or replaced.

## Layout and typography

The layout follows Denny's approved [MoinPDF reference](https://github.com/dennysubke/dennys-umbrel-app-gallery/blob/45275c358a05586127f7ad9d2f64cc8484b27f50/denny-moinpdf/1.webp):

- Canvas: exactly 2160 × 1350 pixels, rectangular outside corners and full-bleed app-green vector backgrounds.
- Browser: x = 224, y = 462, width = 1710 pixels. Left edge is x = 224 and right edge is x = 1933, inclusive. Browser sides and content extend through the last canvas row, y = 1349, with no bottom gap or rounded lower corners.
- Browser screenshot: x = 226, y = 540, width = 1706 pixels. Each original is uniformly scaled by 1.06625 and clipped at the canvas bottom. Its aspect ratio is preserved; no UI labels, content, colors or controls are changed.
- Font: actual **SF Pro Display Bold** (`SF-Pro-Display-Bold.otf`), verified as family `SF Pro Display`, style `Bold`. Taglines are set at 108 px, with centered baselines at y = 198 and y = 326. Glyph outlines are derived from the verified font file. No font files are redistributed.
- Browser address uses SF Pro Text Regular.
- Rendering: deterministic native SVG layouts with original JPEGs embedded unmodified; SVG rendered with Inkscape and encoded as lossless WebP. The abstract background and browser chrome are native vector artwork, not generated app screenshots.

| File | Tagline | Words |
| --- | --- | ---: |
| 1.webp | Your favorite channels, ready to watch on your terms. | 9 |
| 2.webp | Pick up where you left off, right in your browser. | 10 |
| 3.webp | Bring channels together into a feed that fits your interests. | 10 |

## Verification

All three finished WebP files were checked at native dimensions and visually at a 720 × 450 store preview. Pixel checks confirm the browser top at y = 462, its two side edges for every row from y = 540 through y = 1349, and visible screenshot content on the last row. The screenshots retain the upstream aspect ratios and their demonstrated features remain visible after clipping.

SF Pro Display Bold source checksum (SHA-256): `7347fd1ee081b1d8a3906f8f36210e711645d0daa934f90ab7790458831fbbb4`.
