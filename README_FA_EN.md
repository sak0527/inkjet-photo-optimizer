# Inkjet Photo Optimizer v1.0

A bilingual (English/Persian), offline-first PWA for preparing photos for inkjet printing. Default target: Canon PIXMA G2430, Plain Paper.

## Included
- Automatic tonal adjustment based on a simple luminance histogram analysis.
- Manual brightness, contrast, saturation and sharpening controls.
- Original/optimized preview.
- Output sizing for 10×15, 13×18, 15×21, A4, custom sizes or original pixels.
- Resampling to selected pixel dimensions at target PPI (150/200/240/300).
- JPEG high-quality or PNG export.
- Offline cache after the first visit.

## Important limitations
- This is a practical first version, not a certified color-management system.
- It does not contain a measured ICC profile for your exact printer, ink and paper.
- The “automatic” adjustment is a conservative heuristic, not machine-learning prediction of paper appearance.
- The app exports the right pixel dimensions for the chosen PPI. Browser canvas exports do not reliably embed a physical 300-PPI print-density tag in every format. In the print dialog choose the matching paper size and disable “Fit to page” for exact sizing.
- The app cannot control Canon's driver. Use Canon driver settings: Media Type = Plain Paper; Quality = High or highest available; Color = On; Grayscale = Off.
- Sharpening is applied at export, but the live preview uses a scaled image. Very large photos can take time to export.

## Run locally
For a quick test, open `index.html` in a modern browser. Image editing and export work locally. PWA installation/offline caching require serving over HTTPS or localhost.

## Install as a PWA
Host the contents of this folder on an HTTPS static host (for example, GitHub Pages or another static web host), then:
- Android Chrome: open the HTTPS URL → browser menu → Install app / Add to Home screen.
- Windows Chrome or Edge: open the HTTPS URL → install icon in the address bar or menu → Install.

After the first successful load, the app shell is cached and can open offline.

## Private processing
The app contains no analytics, accounts, remote image uploads or external JavaScript dependencies. Images are processed in the browser on the device.
