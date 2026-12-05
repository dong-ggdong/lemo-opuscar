---
name: lemo-opuscar
description: 用纯代码导演并制作短片（不用视频生成模型），风格取自 Lemo-Opuscar 风格库的 99 种风格，如油画厚涂、水彩笔刷、浮世绘、中国水墨、黑白漫画分格、80 年代赛璐璐动画、像素 RPG、卫星简报、产品拆解。用户要做视频、短片、动画、宣传片、MV、片头、B站/抖音/小红书视频、口播配画面、科普解说、数据可视化动画、产品拆解、档案影像剪辑纪实时使用；用户有主题但没选风格时（帮他挑），想改造某个风格存成自己的、从空白做自己的风格、用自己存过的风格（改风格、我的风格）时，只启动技能没说需求时，或问有哪些风格时也用。Direct a code-rendered short film in a Lemo-Opuscar library style (video, short, promo, explainer, animation, MV). Not for plain editing, trimming or converting the user's existing video files.
---

# Lemo-Opuscar（个人优化版）

风格、指南和工具都在 Lemo-Opuscar 风格库里（本版从 github.com/dong-ggdong/lemo-opuscar 拉取，原作 Lemomo / LemoLab，CC BY-NC 4.0 + MIT）。本技能负责把库拉到本地，然后交给库里的指南。

## 流程

1. **拉库**：`sh "<skill base directory>/scripts/setup.sh"`。首次克隆、之后更新（默认 `~/lemo-opuscar`；用户正站在一个库克隆里就用那个），列出缺的系统工具（Node 20+、ffmpeg 7+、Python 3.11+），最后一行打印 `LIB=<path>`。
2. **尽早装核心依赖**：马上在后台跑 `sh "<skill base directory>/scripts/setup.sh" deps`，首次要几分钟。需要配音/乐器时再加 `deps voice` / `deps music`（`$LIB/TECHNIQUE.md` §1）。缺系统工具就在那唯一一轮提问里告诉用户，不要自己装系统软件。带 ✦ 的风格还需要用户自备的生图工具（`$LIB/AGENTS.md` → Workflow → Brief）。风格 `STYLE.md` 列出的额外包，你自己装进项目文件夹。
3. **照库里的指南做**：读 `$LIB/AGENTS.md`，从 **Start** 开始执行：找风格或做自己的风格 → 一轮提问 → 分镜方案 → 制作 → 交付。

## 省 token：按需读

- 开场只读 `$LIB/AGENTS.md`，加上选定风格的 `$LIB/styles/<slug>/STYLE.md`。
- `DIRECTOR.md` 和 `TECHNIQUE.md` **按步骤读对应小节**，不要一次全读。用 `grep -n '^## ' "$LIB/DIRECTOR.md"` 看目录，再用 Read 的 offset/limit 读那一节：
  - 提问 → DIRECTOR §1；写 TREATMENT → DIRECTOR §2–4、§6–8；定画面 → DIRECTOR §5
  - 搭页面 / `build.sh` → TECHNIQUE §2–3；配音 → TECHNIQUE §4；配乐 → §5；音效混音 → §6；字幕 → §7
  - 自检交付 → DIRECTOR §10–11 + TECHNIQUE §8；有地图 → DIRECTOR §13；版权 → DIRECTOR §12、TECHNIQUE §11
- 具体命令参数查 `$LIB/core/README.md`，用 grep 找相关段落，不要通读。
- 用户没选风格时才读 `$LIB/STYLE-LIST.md`；选定后就不要再引用它。

## 选风格：每次都给图

只要在挑风格或换风格，就**发图给用户选**，不要只列文字（细则见 `$LIB/AGENTS.md`，"Finding the style"）。图都在 `$LIB/styles/picker/`：
- `tiles/<编号>-<slug>.jpg`：每种风格一张卡片，用来发你推荐的 2–3 种；
- `overview.jpg`：全部 99 种的总览图，带编号；
- `01-….jpg` 到 `15-….jpg`：分类大图，用户想看某一类时发；
- `README.md`：编号对应的 slug、中英文名、分类、适用场景。用户回复"23"或"选 23"时，在这里查编号。

有能发文件的工具（如 `SendUserFile`，`display: "render"`）就直接发图；没有的话，在 macOS 上用 `open <图片路径>` 在预览里打开，并给出绝对路径。每次最多发 5 张。

## 本版默认值（用户另有要求时以用户为准）

- **语言**：用户用中文就全程中文，不再先问语言；片子默认只要中文字幕（单行，取代 STYLE.md 中英双行里上面那行的位置和字号）。
- **画幅**：默认 1920×1080（B站横屏）；用户提到抖音、小红书、视频号、竖屏时用 `--size 1080x1920`。帧率按 `STYLE.md`，没写就 24 fps。
- **配音**：中文用 edge-tts（`core/tts/tts_zh.py`，要联网，在提问里说一声）；用户给了自己的录音就直接用，并用 faster-whisper 转出逐字时间。
- **口播配画面**：用户给了口播稿或录音时，以口播时间轴为准，把画面和节拍对齐到句子和关键词上，不要改写口播原文。
- **时长**：没说就 30–60 秒；超过 2–3 分钟时提醒耗时和 token 会成倍增加。

## 技能模式下的差异

| | |
|---|---|
| 项目文件夹 | 用户启动时所在文件夹下的 `<name>/`（小写字母、数字、连字符；路径里不要有 `#` `?`）。指南里写 `films/<name>/` 的地方都指这个文件夹 |
| 运行工具 | 在 `$LIB` 下、传项目绝对路径：`cd "$LIB" && node core/render/still.mjs "<project>" 1.5 3` |
| 页面里引用库文件 | 用绝对 URL：`/core/lib.js`、`/node_modules/three/…`（项目挂在 `/@film/`） |
| 脚本和 `build.sh` 里引用库文件 | 用 `$LIB/…`，`build.sh` 顶部写 `LIB=<path>`；绝不用 `../..` |
| Demo 源码 | 默认不下载。写完 `TREATMENT.md` 之后才 `sh "<skill base directory>/scripts/setup.sh" demo <slug>`，只用来学技法，不用来渲染。剪辑纪实（Edit & Documentary）类例外：写方案前就拉，用 `STYLE.md` 指定的 `demo/tools/` 素材工具（`$LIB/AGENTS.md`，"Treatment first"） |

按 `$LIB/DIRECTOR.md` §11 的清单在项目文件夹里交付，并用中文告诉用户文件在哪。
