# Morphly

**Morphly** is a private, 100% in-browser file converter supporting 350+ formats—including images, video, audio, documents, spreadsheets, PDFs, archives, and more. Drop a file, preview it in each target format first, and save the one you want.

## Key Features

- **100% Private & Client-Side**: Nothing is ever uploaded. All conversion engines (WebAssembly / JS workers) are loaded into your browser tab and run locally on your device.
- **350+ Supported Formats**: Convert between images, video, audio, documents, spreadsheets, PDFs, archives, and more.
- **Multi-Step & Fallback Routing**: When no single converter goes directly from format A to format B, Morphly automatically chains two converters through a common intermediate format (e.g., `HEIC → PNG → PDF`). If one converter fails to read a file, a second converter steps in automatically.
- **Live Previews**: Preview your own file rendered inside each format card before downloading.
- **Batch & Zip Support**: Convert multiple files at once or receive multi-file results packaged cleanly in a `.zip` archive.
- **Built-in Extras**:
  - **Font Style Switcher**: Switch the entire UI font between Default (Instrument Sans), Grotesk (Space Grotesk), Serif (Fraunces), Rounded (Nunito), Mono (JetBrains Mono), and Handwritten (Caveat).
  - **Unicode Font Generator**: Type text and copy it in 40+ styled Unicode variants.
  - **Light & Dark Mode**: Automatically adapts to your system theme.

## Project Structure

- `index.html` — Main application shell, layout, styles, modals (About, File Types, Licences, Terms, Font Generator), and font-style/generator scripts.
- `favicon.svg` — Morphly brand logo and browser favicon.
- `app.js` — Main application logic, format registry, conversion routing, and state management.
- `core.js` — Core conversion orchestration, multi-step pathfinding, and engine management.
- `ui.js` — UI rendering, format poster cards, previews, drag-and-drop, and batch controls.
- `worker.js` — Web Worker that dynamically loads conversion engines and their WebAssembly/binary assets, executes `convert(job, ctx)`, and transfers output buffers back to the main thread.
- `assets/`, `engines/`, `samples/` — Asset chunks (WASM/fonts/data), conversion engines, and sample/example files.
- `notices.txt` & `build-scripts.txt` — Open-source licences, notices, and build scripts for third-party components.

## Running Locally

Because Morphly loads Web Workers and ES modules via `fetch`, serve the folder over a local HTTP server rather than opening `index.html` directly via `file://`:

```bash
# Using Python
python -m http.server 8080

# Or using Node.js
npx serve .
```

Then open `http://localhost:8080` in your browser.

## Author & Contact

- **Creator:** Jay Bhatt
- **Version:** `v1.0.0`
- **GitHub:** [github.com/jaybhatt124/morphly](https://github.com/jaybhatt124/morphly)
- **Contact / Feedback:** [jay.bhatt1@outlook.com](mailto:jay.bhatt1@outlook.com)

## Licence

Morphly's own page code is proprietary; third-party open-source components remain under their respective licences listed in `notices.txt` (accessible via the **Licences** modal in the app).
