# 本 fork 的修改说明


本仓库 fork 自 [Lemo-Opuscar by Lemomo (LemoLab)](https://github.com/lemomo-ai/lemo-opuscar)。文档适用 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)，代码适用 MIT（详见 `LICENSE`）。以下文件已被修改：

- `plugin/skills/lemo-opuscar/SKILL.md`：改为中文说明，扩充中文触发词（B站/抖音/小红书、MV、口播配画面等），增加"按需读指南"的省 token 规则，设定个人默认值（默认中文、横竖屏画幅、edge-tts 中文配音、以口播时间轴为准）。
- `plugin/skills/lemo-opuscar/scripts/setup.sh`、`plugin/.claude-plugin/plugin.json`：风格库默认从本 fork 拉取。
- `AGENTS.md`、`DIRECTOR.md`、`TECHNIQUE.md`：压缩表述，规则、章节编号不变（约 41KB → 31KB）；中文用户空启动时默认中文，不再先问语言。
- `STYLE-LIST.md`（新增）：99 种风格的完整列表从 `AGENTS.md` 挪出，只在用户还没选风格时读取；`styleboard/build.py` 相应改为写入这个文件。
- `styles/picker/`（新增，由新增的 `styleboard/picker.py` 生成）：带编号的风格选择图，包括总览图、15 张分类图、99 张单风格卡片和编号对照表。图片用各风格的 `poster.jpg` 拼成，海报原本的许可证不变（CC BY 4.0，其中第三方素材按各 demo 的 CREDITS）。`AGENTS.md`、`SKILL.md` 改为：选风格时发图给用户挑，用户回复编号即可。

注意：`tools/directory.py` 生成"目录版"时会按原文做精确替换，指南压缩后它将无法使用（只影响原作者的发布流程）。
