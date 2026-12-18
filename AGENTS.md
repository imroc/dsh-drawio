# AGENTS.md — 在本仓库工作的 AI agent 指引

你在参与开发 **dsh-drawio**（npm 包 `@imrocchan/dsh-drawio`）：DeepSeek Harness（DSH）的 drawio 画图插件——4 个 `drawio_*` 模型工具（template / edit / validate / render）+ 官方右侧栏「Drawio 画板」标签页。`README.md` 面向用户，本文件面向你。本仓库**公开**：只写可移植的项目约定，**不写任何机器事实**（本机路径、端口、宿主版本、重启脚本、设备清单等）。

## 结构

```
src/translate.ts          核心翻译器：mxfile XML → 布局盒 → SVG（纯 TS 零依赖，双端共用）
src/index.ts              宿主半入口：工具注册、/dsh-drawio/* 路由、watch、PNG 栅格化
src/client/index.ts       浏览器半入口：画板 tab 注册与装配、活动订阅
src/client/*              sidebar-tab / controller / header-entry / narrow-entry / board / prefs / workspace-root 等
scripts/prepare.mjs       build 驱动：tsc --noEmit + tsdown + 产物自检
test/                     冒烟 / 边界 / 结构化改图 / 工作区根解析 / 偏好 / 宿主根 / 窄样式用例
lib/                      构建产物（被 .gitignore 忽略，不入库）
cordis.patch.yml          bundle 挂载与默认配置（agentTools / pngScale / fontFamily / boardAutoOpen）
```

## 硬约束

1. **`lib/` 不入库**：交付必须构建。`npm run build`（`node scripts/prepare.mjs`）会跑 `tsc --noEmit`、`tsdown` 并自检产物是否与 `package.json` exports 对齐；改 `src/` 后必须重建并提交到本机生效，但**不要把 `lib/` 加进 git**。
2. **双端边界**：宿主半（`src/index.ts`）负责工具、HTTP 路由、文件监听与 PNG 栅格化；浏览器半（`src/client/*`）只通过官方右侧栏 / 会话标题栏的稳定 DOM 与 slot 结构面接入，尽量不 import 侧栏内部包。改任一侧要分别验证：宿主半改动需重启 dsh-web；浏览器半重建后刷新页面即生效（bundle rev 由产物 mtime/size 重算）。
3. **默认不自动弹侧栏**：`boardAutoOpen` 默认 `false`（v0.2.0 起），AI 改图不自动打开右侧栏；工具栏「自动弹出」开关存浏览器 `localStorage` 且优先于宿主默认值。
4. **公开 fork 约定**：本仓库 fork 自 `jean3690/dsh-drawio`，与上游差异见 README「安装」节（官方右侧栏标签页 + `boardAutoOpen` 默认关）。改渲染/翻译器时保持纯函数、双端共用（`src/translate.ts` 不得依赖宿主或 DOM）。
5. **配置**：`cordis.patch.yml` 的默认值可被 profile patch 层按 `id: dsh-drawio` 覆盖；`agentTools` 支持 `'*'` / `[]` / 子集。

## 开发闭环

```bash
npm install            # 首次
npm run build          # tsc 类型检查 + tsdown 双端打包 + 产物自检
npm test               # smoke / edge / edit / workspace-root / prefs / host-roots / narrow-styles
npm run typecheck      # 仅类型检查
```

改完先 build 再跑测试；需要真实 dsh-web 验证时用临时/测试实例，别打断别人正在跑的会话。本仓库不包含机器部署事实——安装到本机/多设备的操作按开发者私有工作区的部署指引执行。

## 文档与提交

行为、配置默认值、工具参数或界面入口变化时同 commit 更新 `README.md` / `README.en.md`（如有）与 `cordis.patch.yml` 注释。commit message 中文（如 `v0.2.0：AI 改图不再自动弹右侧栏`）。发布 npm 时同步版本号、tag 与 GitHub release（按维护者既定发布流程，不在仓库里写发布账号/token）。
