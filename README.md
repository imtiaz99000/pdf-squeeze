<h1 align="center">📄 PDF Squeeze</h1>

<p align="center"><b>Scan, shrink and merge PDFs on your phone. Nothing is uploaded.</b></p>

<p align="center">
  <a href="https://imtiazkarim.com/tools/pdf-squeeze/"><img src="https://img.shields.io/badge/Open_the_tool-imtiazkarim.com-2f4bd6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open the tool"></a>
  <img src="https://img.shields.io/badge/Runs-100%25_on_device-1f9d55?style=for-the-badge" alt="Runs on device">
  <img src="https://img.shields.io/badge/No_install-single_HTML_file-16203f?style=for-the-badge" alt="Single HTML file">
</p>

<p align="center">
  <img src="docs/mobile.png" alt="PDF Squeeze on a phone" width="300">
</p>

## Why I built it

In the field, my team scans agreements, receipts and ID documents every day. Free scanner apps add watermarks, ask for sign-ups or upload files to unknown servers. PDF Squeeze does the job in the browser, so documents never leave the phone.

## What it does

**Scan to PDF**
- Snap many pages in a row with the camera, or pick photos from the gallery
- Auto crop to page edges, or drag the four corners by hand
- Clean up the page with looks such as Magic Color
- Preview, then save as PDF or JPEG

**Compress and merge**
- Shrink existing PDFs to a smaller size for email and WhatsApp
- Merge several PDFs into one

**History** (optional) keeps the files you save on this device.

## How it works

Everything runs in the browser with JavaScript:

| Job | Library |
|---|---|
| Read and render PDFs | [pdf.js](https://mozilla.github.io/pdf.js/) |
| Build and merge PDFs | [pdf-lib](https://pdf-lib.js.org/) |
| Zip several files | [JSZip](https://stuk.github.io/jszip/) |

The whole app is one `index.html`. Open it in any modern browser, or serve the folder with any static host.

```bash
# run locally
python3 -m http.server 8000
# then open http://localhost:8000
```

## Author

Built by **[Mohd Imtiaz Karim](https://imtiazkarim.com)**, Direct Channel Manager at Robi Axiata, as part of my move into business analytics. More of my work is on my [GitHub profile](https://github.com/imtiaz99000).

## License

© 2026 Mohd Imtiaz Karim. All rights reserved.

This code is shared publicly so you can see how it works and use the live tool. It is not open source: please do not copy, modify, redistribute or use it in your own projects without written permission. The third-party libraries it uses keep their own licenses.
