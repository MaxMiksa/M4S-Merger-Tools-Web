<p align="center">
  <img src="assets/banners/m4s-web-hero.png" alt="M4S 合并工具 (Web) — 无需安装、无需上传的浏览器本地 WASM 音视频混流工具" width="100%" />
</p>

<p align="center">
  <strong>M4S 合并工具 (Web) — 无需安装、无需上传数据，在浏览器本地直接合并 <code>.M4S</code>、<code>.MP4</code> 与 <code>.MP3</code>。</strong>
</p>

<p align="center">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-blue.svg" />
  <img alt="React" src="https://img.shields.io/badge/React-19-61dafb.svg" />
  <img alt="Tailwind" src="https://img.shields.io/badge/Tailwind-3.0-38bdf8.svg" />
  <img alt="FFmpeg" src="https://img.shields.io/badge/FFmpeg-WASM-005900.svg" />
  <a href="https://vercel.com/new/clone?repository-url=https://github.com/MaxMiksa/M4S-Merger-Tools-Web"><img alt="部署到 Vercel" src="https://vercel.com/button?project-id=prj_mWqfgbJr0KSXyGdGtCfyM8Hjbn6o&button-logo=vercel&button-text=部署到%20Vercel" /></a>
  &nbsp;
  <a href="README.md"><img alt="English" src="https://img.shields.io/badge/English-1f2937" /></a>
</p>

<p align="center">
  🌐 <strong>在线版</strong>：<a href="https://m4s-merger-tools-web.vercel.app/">m4s-merger-tools-web.vercel.app</a> &nbsp;·&nbsp; 🖥️ <strong>离线桌面版</strong>：<a href="https://github.com/MaxMiksa/M4S-Merger-Tools">M4S-Merger-Tools</a>
</p>

---
## 🚀 点开即用 : **https://m4s-merger-tools-web.vercel.app/**

<img src="Presentation/Presentation%20Video%20-%20v1.0.0.gif" 
     width="850"/>

| 特性 | 描述 |
| :--- | :--- |
| **零安装** | 完全在浏览器中运行。无需下载 Python、FFmpeg 或 EXE 文件。 |
| **隐私优先** | 使用 WebAssembly 在本地处理文件。您的媒体文件从未离开您的设备。 |
| **现代化界面** | 精美的“深色 SaaS”风格与磨砂玻璃质感。支持 **浅色**、**深色** 和 **跟随系统** 主题。 |
| **灵活合并** | 支持单独合并视频片段、音频片段，或将其混流为最终的 MP4。 |
| **双语支持** | 全面支持简体中文和英文（界面与日志）。 |
| **极速处理** | **v2.0.0 全新升级**：智能流复制技术，速度提升 **10 倍以上**。默认使用 Copy 模式，并在必要时自动回退以保证兼容性。 |


## 其他
   
<details>
   <summary>1. 需求与限制</summary>
   
   - **浏览器**: 需要现代浏览器（Chrome, Edge, Firefox）。
   - **SharedArrayBuffer**: 托管此应用的服务器必须发送 `Cross-Origin-Opener-Policy: same-origin` 和 `Cross-Origin-Embedder-Policy: require-corp` 响应头，以便 FFmpeg WASM 正常工作。
   - **内存**: 合并非常大的文件可能会消耗大量 RAM，因为文件需要加载到浏览器内存中。
   
</details>

<details>
   <summary>2. 开发与对应技术栈</summary>

   **主要包与框架 (Packages & Frameworks):**
   * **核心框架:** React 19 (`react`, `react-dom`)
   * **构建工具:** Vite (`vite`)
   * **样式:** Tailwind CSS v3 (`tailwindcss`), PostCSS (`postcss`), Autoprefixer (`autoprefixer`)
   * **语言:** TypeScript (`typescript`)
   * **图标库:** Lucide React (`lucide-react`)

   **接口与服务 (Interfaces & Services):**
   * **FFmpeg WASM:** 项目使用 FFmpeg 的 WebAssembly 版本进行浏览器端的视频/音频处理。
       * 核心文件位于 `public/scripts/ffmpeg/` (`ffmpeg.min.js`, `ffmpeg-core.js` 等)。
       * 服务封装在 `services/ffmpegService.ts` 中，提供 `load()` (加载 FFmpeg) 和 `mergeFiles()` (合并视频/音频) 等方法。
       * 它通过 `window.FFmpeg` 全局对象进行交互 (典型的 FFmpeg WASM v0.11.x 或类似版本的用法)。

   **语言 (Languages):**
   * **TypeScript:** (`.ts`, `.tsx`) 主要开发语言。
   * **HTML/CSS:** (`.html`, `.css`) 基础结构和样式。
   
</details>

<details>
   <summary>3. 开发者手册</summary>
   
   1. **克隆仓库**
      ```bash
         git clone https://github.com/MaxMiksa/M4S-Merger-Tools-Web.git
         cd M4S-Merger-Tools-Web/m4s-merger-pro
         ```
      

   开发环境固定为 Node.js **24.11.1**（`.node-version`）和 **pnpm 12.16.1**（`packageManager`）。本机先在当前会话 PATH 前置 `D:\Apps\pnpm\12.16.1`，再运行 pnpm；系统 pnpm 9 无法转发到此原生版本，不要修改全局工具。

   `pnpm typecheck` 执行类型检查；`pnpm build` 生成 `dist/`；`pnpm preview` 在 `http://localhost:4173` 预览生产构建。开发端口仍为 3000（见 `vite.config.ts`）。独立验收时运行 `pnpm dev --port 43119 --strictPort` 和 `pnpm preview --port 43219 --strictPort`。

   `pnpm-workspace.yaml` 启用全局虚拟存储，沿用 pnpm 默认仓库位置；本机 `pnpm store path` 解析为 `D:\.pnpm-store\v11`，配置中不写机器路径。如需覆盖，可在安装命令中传入 `--store-dir <本机仓库>`。仅允许 `esbuild@0.25.12` 运行安装脚本。提交 `pnpm-lock.yaml`，CI 使用冻结安装（Vercel 也已配置）。仓库已缓存完整依赖时，可运行 `pnpm install --offline --frozen-lockfile` 离线恢复。

   托管 `dist/` 时保留现有 `public/scripts/ffmpeg/` 本地资源和 COOP/COEP 响应头。

   2. **安装依赖**
      ```bash
      pnpm install --frozen-lockfile
      ```
   3. **启动开发服务器**
      ```bash
      pnpm dev
      ```
   4. **在浏览器中打开**
      访问 `http://localhost:3000` (或终端显示的端口)。
      
</details>

<details>
   <summary>4. 许可证</summary>
   
   本项目采用 **MIT 许可证** - 详情请参阅 [LICENSE](LICENSE) 文件。
   
</details>

## 🤝 贡献与联系

欢迎提交 Issue 和 Pull Request！  
如有任何问题或建议，请联系 Zheyuan (Max) Kong (卡内基梅隆大学，宾夕法尼亚州)。

Welcome to submit Issues and Pull Requests!  
Any questions or suggestions？Please contact Max Kong (Carnegie Mellon University, Pittsburgh, PA).

Zheyuan (Max) Kong: kongzheyuan@outlook.com | zheyuank@tepper.cmu.edu
本项目 GitHub 链接：https://github.com/MaxMiksa/M4S-Merger-Tools-Web
