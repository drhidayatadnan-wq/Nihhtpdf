# NightPDF 1.0 — Android reader prototype

Selective night mode: ordinary page backgrounds become black, text paint becomes white, and normal embedded bitmap images are drawn without a colour filter. Day mode shows the ordinary PDF. It is a display-only operation; original PDFs are never written back.

## Build the APK

The project requires Java 17, Gradle 8.9, Android SDK 35, Node.js and npm for the initial build. Run `bash bundle-pdfjs.sh` followed by `gradle :app:assembleDebug`. The APK is at `app/build/outputs/apk/debug/app-debug.apk`. Alternatively upload the contents of this folder (including `.github/workflows/build.yml`) to a GitHub repository and run the **Build NightPDF APK** workflow. Download the `NightPDF-APK` artifact from the completed Actions run. The ZIP is source code, not an APK.

Android app: uses system file picker, local bundled Mozilla PDF.js 5.4.624 and WebViewAssetLoader. No INTERNET permission, no analytics, no account, no PDF upload endpoint. PDF engine downloads at build time only. Password-protected PDFs have a password prompt. Page navigation, zoom buttons, pinch zoom and day/night toggle included. Update Android System WebView if module loading fails.

## Browser preview

`index.html` may also be opened in a browser outside the Android app, where it downloads PDF.js from jsDelivr. No PDF upload is implemented, but third-party code is fetched in the browser preview; do not use confidential files in that version. Use the offline Android build for sensitive material, after validating it. For local HTTP testing, bundle the engine and serve the `app/src/main/assets` directory on localhost (e.g. `python -m http.server 8000`).

## Rendering boundaries

The prototype intercepts main-canvas painting operations rather than applying a CSS inversion filter to the entire page. Normal raster image draw operations are not altered. Scanned PDFs (whole-page images) are left as images, not OCR-processed. Vector figures, text converted to outlines, transparency groups, coloured backgrounds, image masks, annotations, and unusual PDF graphics may not reproduce as intended in night mode. Transparent pixels can look different against black. Colour-coded text is rendered white where directly drawn as text. Use day mode for diagnostic or colour-critical review. There is no promise of exact display pixel equivalence across all PDF constructs.

## Verification

`node tests/paint-test.cjs` exercises the selective colour mapping, image-object passthrough, and restoration; it does not exercise actual PDF rendering. JavaScript syntax checked. APK compilation and Android/PDF rendering have not been tested in the authoring environment (no Android SDK or network package access).
