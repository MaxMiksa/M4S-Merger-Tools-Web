<p align="center">
  <img src="assets/banners/m4s-web-hero.png" alt="M4S Merger Web — Zero-install browser muxing for M4S, MP4 & MP3" width="100%" />
</p>

<p align="center">
  <strong>M4S Merger Tool (Web) — Zero-install, zero-upload local WASM muxing for <code>.M4S</code>, <code>.MP4</code>, and <code>.MP3</code>.</strong>
</p>

<p align="center">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-blue.svg" />
  <img alt="React" src="https://img.shields.io/badge/React-19-61dafb.svg" />
  <img alt="Tailwind" src="https://img.shields.io/badge/Tailwind-3.0-38bdf8.svg" />
  <img alt="FFmpeg" src="https://img.shields.io/badge/FFmpeg-WASM-005900.svg" />
  <a href="https://vercel.com/new/clone?repository-url=https://github.com/MaxMiksa/M4S-Merger-Tools-Web"><img alt="Vercel Deploy" src="https://vercel.com/button?project-id=prj_mWqfgbJr0KSXyGdGtCfyM8Hjbn6o&button-logo=vercel&button-text=Deploy%20to%20Vercel" /></a>
  &nbsp;
  <a href="README-zh.md"><img alt="中文说明" src="https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1f2937" /></a>
</p>

<p align="center">
  🌐 <strong>Online</strong>: <a href="https://m4s-merger-tools-web.vercel.app/">m4s-merger-tools-web.vercel.app</a> &nbsp;·&nbsp; 🖥️ <strong>Desktop</strong>: <a href="https://github.com/MaxMiksa/M4S-Merger-Tools">M4S-Merger-Tools</a>
</p>

---

## 🚀  Web : **https://m4s-merger-tools-web.vercel.app/**

<img src="Presentation/Presentation%20Video%20-%20v1.0.0.gif" 
     width="850"/>

| Feature | Description |
| :--- | :--- |
| **Zero Installation** | Runs entirely in the browser. No need to download Python, FFmpeg, or executable files. |
| **Privacy First** | Files are processed locally using WebAssembly. Your media never leaves your device. |
| **Modern UI/UX** | Features an elegant "Dark SaaS" style with a frosted glass aesthetic. Supports **Light**, **Dark**, and **System Default** themes. |
| **Flexible Merging** | Supports merging video fragments, audio fragments separately, or muxing them into the final MP4. |
| **Bilingual Support** | Full support for Simplified Chinese and English (UI and logs). |
| **Blazing Fast Processing** | **v2.0.0 Upgrade**: Intelligent Stream Copy technology, boosting speed by **10x+**. Defaults to Copy mode with automatic fallback for compatibility. |


## Other Information
   
<details>
   <summary>1. Requirements & Limitations</summary>
   
   - **Browser**: Requires a modern browser (Chrome, Edge, Firefox).
   - **SharedArrayBuffer**: The server hosting this application must send the `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp` response headers for FFmpeg WASM to function correctly.
   - **Memory**: Merging very large files may consume significant RAM, as the files need to be loaded into browser memory.
   
</details>

<details>
   <summary>2. Development Stack</summary>

   **Packages & Frameworks:**
   * **Core Framework:** React 19 (`react`, `react-dom`)
   * **Build Tool:** Vite (`vite`)
   * **Styling:** Tailwind CSS v3 (`tailwindcss`), PostCSS (`postcss`), Autoprefixer (`autoprefixer`)
   * **Language:** TypeScript (`typescript`)
   * **Icons:** Lucide React (`lucide-react`)

   **Interfaces & Services:**
   * **FFmpeg WASM:** The project uses the WebAssembly version of FFmpeg for in-browser video/audio processing.
       * Core files are located in `public/scripts/ffmpeg/` (`ffmpeg.min.js`, `ffmpeg-core.js`, etc.).
       * The service is encapsulated in `services/ffmpegService.ts`, providing methods like `load()` (load FFmpeg) and `mergeFiles()` (merge video/audio).
       * It interacts via the global `window.FFmpeg` object (typical usage for FFmpeg WASM v0.11.x or similar versions).

   **Languages:**
   * **TypeScript:** (`.ts`, `.tsx`) Primary development language.
   * **HTML/CSS:** (`.html`, `.css`) Basic structure and styling.
   
</details>

<details>
   <summary>3. Developer Guide</summary>
   
   1. **Clone the Repository**
      ```bash
         git clone https://github.com/MaxMiksa/M4S-Merger-Tools-Web.git
         cd M4S-Merger-Tool
         ```
      
   2. **Install Dependencies**
      ```bash
      npm install
      ```
   3. **Start the Development Server**
      ```bash
      npm run dev
      ```
   4. **Open in Browser**
      Visit `http://localhost:5173` (or the port displayed in the terminal).
      
</details>

<details>
   <summary>4. License</summary>
   
   This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.
   
</details>

## 🤝 Contribution & Contact

Issues and Pull Requests are welcome!  
For any questions or suggestions, please contact Zheyuan (Max) Kong (Carnegie Mellon University, Pittsburgh, PA).

Welcome to submit Issues and Pull Requests!  
Any questions or suggestions? Please contact Max Kong (Carnegie Mellon University, Pittsburgh, PA).

Zheyuan (Max) Kong: kongzheyuan@outlook.com | zheyuank@tepper.cmu.edu
GitHub: https://github.com/MaxMiksa/M4S-Merger-Tools-Web

<!-- Project view counter -->
<img src="https://count.getloli.com/@MaxMiksa-M4S-Merger-Tools-Web?theme=3d-num&length=7&darkmode=auto" width="1" height="1" alt="" />

<!-- Global view counter (aggregates into MaxMiksa profile README) -->
<img src="https://count.getloli.com/@MaxMiksa?theme=3d-num&length=7&darkmode=auto" width="1" height="1" alt="" />
