# 盛惠 SHENGHUI（静态托管版）

全息粒子 AI 伴侣的前端静态包：WebGL2 粒子引擎（3 万粒子）、6 种形态切换、本地运行的手势识别、全双工语音打断、本地记忆与本地意图对话。

## 目录

| 路径 | 说明 |
| --- | --- |
| `index.html`、`css/`、`js/` | 页面、样式与 9 个前端模块 |
| `vendor/mediapipe/hands/` | 本地手势模型，11 个文件约 24 MB，不依赖外网 CDN |
| `api/search` | 静态占位文件，返回空结果；没有后端时前端会退到维基百科或本地兜底卡片 |
| `.nojekyll` | 关闭 GitHub Pages 的 Jekyll 处理，保证文件按原样发布 |

## 本地运行

任意静态服务器都能跑，但 `.wasm` 必须返回 `application/wasm`，否则浏览器无法流式编译手势模型（Emscripten 会回退到整包解析，明显变慢）：

```
npx serve .
# 或
python -m http.server 8000
```

Windows 上 Python 自带的 `http.server` 可能把 `.js` 报成 `text/plain`，ES 模块会被浏览器拒绝、页面空白；遇到这种情况换 `npx serve`，或用开发目录里的 `serve.py`（本地开发用，不在本仓库内）。

摄像头和麦克风只在 `https://` 或 `http://localhost` 下可用，用局域网 IP 通过 http 访问会被浏览器禁用。

## 静态版少了什么

- 本地神经声线（Piper）依赖本机跑 TTS 服务，静态版没有，会自动退回浏览器系统声线。
- 实时必应检索依赖后端 `/api/search`，静态版退化为维基百科 + 本地兜底卡片。
- 大模型对话是前端直连，需要在页面右下角填自己的 Base URL、模型名和 API Key（只写入浏览器 localStorage）。

记忆与画像同样只存在浏览器 localStorage，不上传任何服务器。
