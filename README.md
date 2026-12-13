<div align="center">

# 1-Bit WebP Multi-QR — Offline Image-to-16-QR Encoder & Reconstructor

**Compress any photo or screenshot into an ultra-compact 1-bit WebP, split it into 16 grid tiles, encode each tile into offline scannable QR codes (V25-L), and stitch the full image back together — 100% client-side in your browser.**

[![Try It Live](https://img.shields.io/badge/Try_It_Live-Open_Web_App-2563eb?style=for-the-badge&logo=googlechrome&logoColor=white)](https://leo24pm.github.io/1bit-webp-multi-qr/)
[![Zero Dependencies](https://img.shields.io/badge/Single_File-100%25_Client--Side-16a34a?style=for-the-badge)](#key-features)
[![QR Target: V25-L](https://img.shields.io/badge/QR_Budget-16_%C3%97_1%2C273_B-8a63ff?style=for-the-badge)](#payload-modes--byte-budgets)
[![License: MIT](https://img.shields.io/badge/License-MIT-00c8ff?style=for-the-badge)](LICENSE)

**[Launch Live Demo -> https://leo24pm.github.io/1bit-webp-multi-qr/](https://leo24pm.github.io/1bit-webp-multi-qr/)**

![1-Bit WebP Multi-QR Preview](og-image.png)

</div>

---

## Overview

**1-Bit WebP Multi-QR** is a free, open-source, zero-backend web application for transferring images completely **offline** using standard black-and-white QR codes. By binarizing images into crisp 1-bit WebP, auto-fitting them to exact byte budgets, splitting them across 16 tiles, and encoding each tile into a scannable QR code, you can transfer a recognizable photo or document across air-gapped devices without Wi-Fi, Bluetooth, or cloud servers.

---

## How It Works

1. **1-Bit WebP Conversion:** Converts any uploaded, dropped, or clipboard-pasted (`Ctrl+V`) image (up to `4096 px`) into 1-bit monochrome using **Otsu Auto-Thresholding**, **Fixed Threshold**, **Atkinson**, **Bayer 4×4**, or **Floyd-Steinberg** dithering. An automatic 3-phase binary-search encoder (**Auto-Fit + Quality Polish**) maximizes resolution and WebP quality within your exact byte budget (default `14,976 B` = `16 × 936 B`).
2. **16-Part Grid Splitter:** Slices the 1-bit image into **16 tiles** (`4×4`, `2×8`, `8×2`, `1×16`, or `16×1`), individually byte-fitting each tile and packaging all 16 files into a built-in pure-JS **ZIP archive** (`16_parts.zip`).
3. **16-QR Encoder & Offline Reconstructor:** Encodes each tile into a high-contrast PNG QR code (default target **QR V25-L <= 1,273 B**) with fullscreen **Prev / Next** zoom-to-scan navigation, ZIP export (`16_qr_codes.zip`), and a built-in **16-Slot Offline Reconstructor** supporting both pasted Data-URIs and live `BarcodeDetector` camera scanning.

---

## Payload Modes & Byte Budgets

Default target is **QR Version 25-L** (`117 × 117` modules, max `1,273 B` byte-mode payload — reliably scannable on modern phone cameras):

| Payload Mode | Format Inside QR | Max WebP Tile Size (at 1,273 B) | Best For |
| :--- | :--- | :--- | :--- |
| **Data-URI (Default)** | `data:image/webp;base64,...` | `<= 936 B` | Copy/paste offline into Chrome/Safari or built-in Reconstructor |
| **HTML Wrapper Link** | `data:text/html,<img src="data:...">` | `<= 915 B` | Rendering directly inside a browser address bar |
| **Raw WebP Bytes** | Raw binary WebP stream | `<= 1,273 B` | Maximum image fidelity with binary-capable QR scanners |

---

## Key Features

- **5 Binarization & Dithering Modes:** Otsu (Auto Text with bias control), Threshold, Atkinson, Bayer 4×4, and Floyd-Steinberg, plus Contrast and Invert controls.
- **Auto-Fit + Quality Polish:** Automatically binary-searches scale and WebP quality to spend your byte budget efficiently, with a **Hold Original** button for instant before/after comparison.
- **Drag & Drop + Clipboard Paste:** Upload via file picker, drag-and-drop, or `Ctrl+V` anywhere on the page.
- **Built-In Pure-JS ZIP Generator:** Exports `16_parts.zip` and `16_qr_codes.zip` locally with CRC-32 checksums and zero external ZIP libraries.
- **Fullscreen Scan Carousel:** Click any generated QR code to open fullscreen with **Prev / Next** buttons and `ArrowLeft` / `ArrowRight` / `Esc` keyboard navigation.
- **16-Slot Offline Reconstructor:** Stitch scanned tiles back into a single crisp image via live camera (`BarcodeDetector`) or manual paste, with instant download and Web Share support.
- **100% Private & Portable:** Everything runs in a single self-contained `index.html` — your images never leave your device.

---

## Run Locally

Use the hosted version directly at **https://leo24pm.github.io/1bit-webp-multi-qr/**, or run locally by cloning the repo and opening `index.html`:

```bash
git clone https://github.com/leo24pm/1bit-webp-multi-qr.git
cd 1bit-webp-multi-qr
# Open index.html in any modern browser, or serve locally:
python -m http.server 8080
```

---

## FAQ

- **Do my images get uploaded to any server?** No — image processing, WebP encoding, ZIP creation, QR rendering, and reconstruction all run 100% locally in your browser.
- **Why does it fall back to PNG on some browsers?** Safari/older browsers without `canvas.toBlob('image/webp')` automatically fall back to PNG with an inline format badge.
- **Why doesn't my phone's default camera open `data:` links automatically?** Mobile OS camera apps treat `data:` URIs as plain text offline. Copy the scanned text and paste it into the **Offline Reconstructor** (or directly into Chrome/Safari).

---

## Related Projects

- **[16-Color QR Code](https://github.com/leo24pm/16-color-qr-code)** — Encode up to **16 links** inside a single colorful, phone-scannable QR code ([Live Demo](https://leo24pm.github.io/16-color-qr-code/)).
- **[Particle Galaxy to 2.5D](https://github.com/leo24pm/particle-galaxy-to-2.5D)** — Turn any photo into a **1.2-million-star interactive 2.5D/3D galaxy** with client-side Depth Anything V2 AI ([Live Demo](https://leo24pm.github.io/particle-galaxy-to-2.5D/)).

## License

Released under the [MIT License](LICENSE).
