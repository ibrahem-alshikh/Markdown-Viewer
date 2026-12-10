# Markdown Viewer

A lightweight Markdown editor and live preview with Arabic/RTL support.

## Features

- Live Markdown preview (GitHub Flavored Markdown).
- Open `.md`, `.markdown`, and `.txt` files.
- Export documents to PDF with light and dark themes.
- Print preview.
- RTL / LTR text direction.
- Dark and light application themes.
- Adjustable font size and synchronized scrolling.
- Syntax highlighting for code blocks.

## Run

1. Download `markdownviewer_pdf_fixed.html`.
2. Open it in a modern browser (Chrome or Edge recommended).
3. Internet access is required to load the CDN libraries and web fonts.
4. Write Markdown or open an existing `.md` file, then choose **Export PDF**.

## PDF export troubleshooting

The PDF export creates a dedicated, visible-to-canvas staging element behind the preview dialog. It avoids negative stacking order and near-transparent rendering, two conditions that can cause html2canvas to capture a blank page.

If PDF export does not start, check that the browser can access the CDN libraries and inspect the browser Developer Tools console.

## Libraries

- [Marked](https://marked.js.org/)
- [highlight.js](https://highlightjs.org/)
- [html2pdf.js](https://github.com/eKoopmans/html2pdf.js)
- [Google Fonts](https://fonts.google.com/)

## Notes

This is a client-side single-file project. No server or build step is required.
