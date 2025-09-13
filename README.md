# UPS-Style Label Scanner (Single File)

A single-file progressive web app (PWA) that scans UPS labels on your phone:
- Live barcode decode (ZXing)
- Optional image enhancement (OpenCV.js) for faded labels
- OCR fallback (Tesseract.js) to surface partial 1Z or other fragments
- "Open in Tracking" button when a full 1Z is detected
- All on-device; no images uploaded

## Quick Deploy to GitHub Pages

1. Create a **new repo** on GitHub (public or private): e.g., `ups-scanner`.
2. Upload **`index.html`** from this ZIP into the repo root and commit.
3. Enable **GitHub Pages**:
   - Go to **Settings → Pages**
   - **Source**: choose **Deploy from a branch**
   - **Branch**: select `main` (or `master`) and folder `/ (root)` → **Save**
4. Wait ~1 minute. Your app will be live at:
   - `https://<your-username>.github.io/<your-repo>/`
5. On iPhone: open the URL → **Share → Add to Home Screen**.

> Camera requires HTTPS or `localhost`. GitHub Pages is HTTPS by default.

## Usage Tips

- Tap **Start Camera**. Use **Enhance** for low-contrast print; enable **OCR Fallback** for damaged labels.
- Torch appears if your device supports it.
- Partial results will display if a full decode isn't possible.

## Notes

- This project pulls libraries from public CDNs:
  - `@zxing/library` and `@zxing/browser`
  - `opencv.js` (OpenCV 4.x)
  - `tesseract.js` v2
- No server-side code required.
