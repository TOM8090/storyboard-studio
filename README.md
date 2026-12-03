# 分镜工坊 · Storyboard Studio

一个**纯前端、零依赖**的 AI 短剧 / 漫剧分镜与画面提示词生成器。输入剧名、题材、画风、角色与场景，一键把整部剧拆成可执行的分镜表，并直接产出即梦、可灵、Seedance、Midjourney 可用的中英文提示词。

> 单文件应用：`index.html` 双击即用，不需要安装、不需要后端、不需要 API Key。

## 在线演示

https://tom8090.github.io/storyboard-studio/

## 截图之外的真相

生成的是分镜脚本与可直接粘贴的提示词，不是成片。画面需拿去即梦 / 可灵 / Seedance 按提示词生成。

## 功能

- **整剧拆解**：1–12 集 × 4–40 镜，按「开场钩子 → 建置 → 铺垫 → 冲突 → 升级 → 高潮 → 收尾」七段式节拍自动分配镜头
- **按剧本生成**：直接粘贴剧本，自动识别「第X集」分集、「第X场 / 场景：」分场、引号内台词，按句序切成逐镜分镜（清空重排只需再点一次确认）
- **角色一致性**：左侧填 `名字-人设`，每个镜头的中文提示词都会带上完整人物设定与「各镜头外观保持一致」约束
- **镜头级操作**：单张卡片可上移 / 下移 / 复制 / 插入空镜 / 删除 / 换一条，改画面描述会自动重算该镜提示词
- **拖拽排序**：按住卡片头部拖动即可调整镜头顺序，落点有高亮提示
- **三视图**：分镜卡片 ↔ 总览墙（一屏看完节奏与台词密度，点缩略块跳回对应镜头）↔ 镜头表（镜号 / 节拍 / 景别 / 运镜 / 时长 / 画面 / 台词一张表看完）
- **镜头语言**：8 种景别、9 种运镜按节拍加权匹配，单镜头时长可调（高潮压缩、收尾延展）
- **提示词双轨**：中文（即梦 / 可灵）+ English（Seedance / MJ，含 negative prompt），逐条可编辑、可单独复制、可一键复制整集
- **剧集切换**：分集 Tab，统计总镜头数、总时长
- **全部可改**：画面描述、台词、提示词都能直接改，改完自动存本地
- **导出四种**：Markdown 分镜表、CSV（Excel 可直开）、JSON 工程（可再导入）、全部提示词一键复制
- **本地持久化**：`localStorage` 自动保存，关掉浏览器再打开工程还在
- **明暗主题**、响应式布局（手机可用）、`Ctrl/Cmd + Enter` 快速生成

## 快速开始

```bash
git clone https://github.com/TOM8090/storyboard-studio.git
cd storyboard-studio
```

直接双击 `index.html`，或起一个本地静态服务：

```bash
python -m http.server 8080
# 打开 http://localhost:8080
```

## 部署到 GitHub Pages

```bash
cd storyboard-studio
git init
git add .
git commit -m "feat: 分镜工坊 v1"
git branch -M main
git remote add origin https://github.com/TOM8090/storyboard-studio.git
git push -u origin main
```

然后打开仓库 **Settings → Pages**，Source 选择 `Deploy from a branch`，Branch 选 `main` / `/(root)`，保存。约 1 分钟后站点上线：

```
https://tom8090.github.io/storyboard-studio/
```

## 目录结构

```
storyboard-studio/
├── index.html    # 全部代码（UI + 生成算法 + 导出），单文件自包含
├── README.md
└── LICENSE
```

## 技术要点

- **零依赖**：原生 JS + CSS 变量主题，无框架、无构建、无 CDN 依赖，断网可用
- **确定性生成**：以 `剧名|题材|集|镜|版本` 做 FNV-1a 哈希取词，同一配置每次生成结果一致，可复现；「换一条」只递增该镜头的 salt
- **剧本解析**：逐行状态机——分集头 / 场次头（含 `夜 内`、`INT.` 等格式）切换上下文，正文行用正则抽引号内台词、其余作动作；台词镜的时长按字数估算
- **数据结构**：`{ settings, episodes: [{ shots: [{ beat, size, move, dur, desc, line, pzh, pen, v }] }] }`，导出 JSON 即完整工程
- **导出链路**：Markdown / CSV（带 BOM，Excel 中文不乱码）/ JSON，全部基于浏览器 Blob 下载，无服务端
- **提示词工程**：中文提示词走「画风 + 画幅 + 景别 + 运镜 + 画面 + 场景 + 光影 + 一致性约束」，英文提示词补齐风格、光影、情绪与 negative prompt

## 已知限制

- 生成的是**分镜脚本与提示词**，不直接出图；画面需在即梦 / 可灵 / Seedance 中按提示词生成
- 英文提示词使用角色级描述（the protagonist / two characters），不逐字翻译中文人名
- 按剧本生成时，英文提示词里的画面描述沿用中文原文（不再做机翻），以保证含义不被改坏
- 剧本解析是规则式的，依赖「第X集 / 第X场 / 场景：」这类行首标记与中文引号；格式太自由时会退化成「一行一镜」
- 数据存在浏览器本地，换设备 / 清缓存会丢，重要工程请导出 JSON 备份

## 可扩展方向

- 接入 Seedance / 即梦 API，分镜表直接批量出图、出视频
- 支持导出剪映草稿结构，直接进剪辑（草稿格式随版本变动，需要先做格式适配）
- 剧本解析支持更多格式（纯小说体、Fountain 剧本标记）
- 多工程库：左侧保存多个项目，一键切换

## License

MIT © 柯杰武

