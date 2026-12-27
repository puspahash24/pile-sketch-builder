# Pile Sketch Builder

A browser app that draws stockyard pile sketches (piles A, B, C and D) to scale from a daily report and exports them to Excel. Nothing to install.

## What it does

- Draws each yard on a 300 m by 20 m scale, with 3D piles
- Reads pile reports (one sheet per pile) for prepared quantity, grades, shifting fines, piles behind and barrel reclaiming
- Shows shift-wise layers inside a pile, coloured by grade, with **Pile details**
- Can also roll balances forward from the daily report
- Offers conical, rhombus, trapezoidal, rectangular and free pile shapes
- Lets you raise part of a pile for point stacking on top, or drag control points along the whole outline
- Shows a barrel reclaimer on piles under consumption and a twin boom stacker on piles under preparation
- Works out a pile's grade from its sources
- Adds a dated sheet to an existing Pile Sketch workbook, or makes a new one, with editable shapes
- Saves or copies the sketch as a picture

## Daily use

1. **Load reports**: choose one or more pile reports (.xlsx), or drop them on the page.
2. Check the list of changes, then **Apply to sketch**. If you use the daily report instead, check the tonnes under **Update balances**.
3. **Export**: add the sheet to your workbook, or save a picture.

## Data and privacy

Files are read in the browser and are not uploaded anywhere. Sketches are saved only in the browser you use. Use **More > Backup to file** to keep a copy or move to another computer.

The app opens with made-up sample piles. **Do not commit reports, workbooks or backup files to this repository.**

## How sizes are worked out

Height comes from prepared tonnes, pile length and bulk density (2.2 t/m3 by default), for a triangular pile with 37 degree slopes, up to 20 m. The drawn length shrinks with the balance. These are calculated sizes, not a survey.

## Publish with GitHub Pages

1. Upload all files in this folder to the top level of the repository.
2. Open **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then **main** and **/ (root)**, and save.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app |
| `manifest.webmanifest`, `sw.js` | Let the app be installed and opened offline |
| `icon.svg`, `icon-192.png`, `icon-512.png`, `favicon.png` | Icons |

## Third-party code

`index.html` includes [JSZip](https://stuk.github.io/jszip/) 3.10.1, used under the MIT licence.
