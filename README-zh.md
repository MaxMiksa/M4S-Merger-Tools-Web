# M4S 合并工具 (Web) | [English Doc](README.md)

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![React](https://img.shields.io/badge/React-19-61dafb.svg)
![Tailwind](https://img.shields.io/badge/Tailwind-3.0-38bdf8.svg)
![FFmpeg](https://img.shields.io/badge/FFmpeg-WASM-005900.svg)
[![部署到 Vercel](https://vercel.com/button?project-id=prj_mWqfgbJr0KSXyGdGtCfyM8Hjbn6o&button-logo=vercel&button-text=部署到%20Vercel)](https://vercel.com/new/clone?repository-url=https://github.com/MaxMiksa/M4S-Merger-Tools-Web)     

✅ 无需安装（即点即用）| 无需上传数据 | 双语支持（中/英）| 快速且免费  
✅ 视频合并 | 音频合并 | 音视频混流  
✅ .M4S | .MP4 | .MP3  

🌐 在线版（即点即用） ➡️ 本仓库 | https://github.com/MaxMiksa/M4S-Merger-Tools-Web  
 🖥️ 离线版（可随身携带） ➡️ 桌面对应版本 | https://github.com/MaxMiksa/M4S-Merger-Tools  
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
         cd M4S-Merger-Tool
         ```
      
   2. **安装依赖**
      ```bash
      npm install
      ```
   3. **启动开发服务器**
      ```bash
      npm run dev
      ```
   4. **在浏览器中打开**
      访问 `http://localhost:5173` (或终端显示的端口)。
      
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
