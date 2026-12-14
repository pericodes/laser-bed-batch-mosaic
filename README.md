# LaserBatch Mosaic

**Zero-dependency HTML, CSS & Vanilla JS tool to arrange batch items on a laser bed, optimize leftover space, customize multi-image layouts with margins and alignment, and export lossless high-DPI PNGs.**

Ideal for laser engraving and cutting workflows (such as LaserGRBL or LightBurn) when you need to repeat multiple identical pieces in a single run, fit extra rotated pieces into remaining bed space, or assign sequential images across pieces with exact physical scale.

---

## Key Features

- **Configurable Laser Bed Area**: Set custom bed dimensions in centimeters (e.g., `13 × 13 cm`), piece spacing/gap (`mm`), outer border margin (`mm`), and the laser origin corner (`X=0, Y=0`: bottom-left, bottom-right, top-left, or top-right).
- **Piece Sizing, Fill & Space Optimization**:
  - Define item width and height in centimeters.
  - Automatically fill the bed to maximum capacity or choose a specific piece count.
  - **Space optimization**: Keeps existing placed pieces intact and packs additional `90°`-rotated pieces into remaining free space.
  - **Individual & global rotation**: Rotate all pieces `90°` or click any piece on the canvas to rotate it individually—automatically rotating its assigned image, margins, and alignment with it.
- **Multi-Image Batch Customization**:
  - Upload single or multiple images at once (`PNG`, `JPG`, `SVG`, `WebP`) to occupy consecutive pieces.
  - Set piece count per image (from `1` up to remaining available pieces) with validation on blur/change so you can type any number freely.
  - Choose fit mode (`contain`, `stretch`, `cover`), horizontal alignment (`left`, `center`, `right`), vertical alignment (`top`, `middle`, `bottom`), individual top/bottom/left/right margins (`mm`), `90°` image rotation, and horizontal mirror flip.
- **Live Canvas & Lossless High-DPI PNG Export**:
  - Toggle piece guide lines, origin-anchored centimeter rulers/grid, and piece numbers in real time.
  - Export exact physical-scale PNG files at `254 DPI` (`10 px/mm`), `300 DPI`, `600 DPI`, or `1000 DPI`, with optional cut lines (`#FF0000` or `#000000`) and white or transparent background.
- **Save, Load, Export & Import JSON**: Persist configurations in `localStorage` or export/import portable `.json` files including embedded images.

---

## Usage

1. Open `index.html` (or your HTML file) directly in any modern browser—no `npm`, build step, or server required.
2. Configure your **Laser Bed** size, origin corner, and spacing.
3. Configure your **Piece** dimensions, fill/count mode, and optional **Space Optimization**.
4. Drop or select one or more **Images**, adjust their piece counts, margins, fit, and alignment.
5. Click **Descargar PNG Alta Res.** to generate a lossless PNG at your target DPI.

---

## License

MIT
