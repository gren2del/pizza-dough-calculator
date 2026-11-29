# Third-party notices

The app is a single page that contains the following components. Each keeps its own license; the full texts are in the `licenses` folder.

| Component | Version | Used for | License | Text |
|---|---|---|---|---|
| qrcode-generator (Kazuhiko Arase) | 1.4.4 | drawing QR codes | MIT | `licenses/LICENSE-qrcode-generator.txt` |
| jsQR (Cosmo Wolfe) | 1.4.0 | reading QR codes from pictures and the camera | Apache-2.0 | `licenses/LICENSE-jsqr.txt` |
| pako (Vitaly Puzrin, Andrei Tuputcyn) | 2.1.0 | compressing recipes for links and QR codes, PDF image data | MIT and Zlib | `licenses/LICENSE-pako.txt` |
| Barlow Semi Condensed (The Barlow Project Authors) | Medium, SemiBold | interface font (subset, embedded) | SIL Open Font License 1.1 | `licenses/OFL-barlow.txt` |
| Source Serif 4 (Adobe) | variable | text font for the steps (subset, embedded) | SIL Open Font License 1.1 | `licenses/OFL-sourceserif4.txt` |

The fonts were reduced to Latin and Latin Extended-A characters (Polish and German letters included) and embedded as web fonts. No component is modified except that the fonts are subset.

Checksums of the downloaded originals are recorded in the project's `vendor/VERSIONS.txt`.
