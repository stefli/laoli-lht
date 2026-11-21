# laoli-lht

> Laoli skills series · `laoli-lht`  
> Repo (intended): https://github.com/stefli/laoli-lht

**LHT 老李上手台实操视频** — 老李上手台真实实操圈粉专线（Lao Li Hands-on Tutorials）。

- 对外 bot 昵称：**LHT 老李上手台**
- 主版：**9:16**（1080×1920 或 1440×2560），双平台真录屏、结果先行、三步跟做、一个坑与复核
- **TVP 只用于科技播报**，不用作本专线的昵称、技能名或新工程前缀。旧 TVP 资产与引用保留，不重命名、不覆盖。
- 旧 16:9 教程资产可以保留，但新片不要把横屏整幅缩小或简单裁切后充主画面。
- 可复用**渲染模板**仍待工坊样片验收，本包给出的是文字规范与任务模板，**不代表视频源模板已经完成**。
- 本导出**未**在 WorkBuddy / Codex / Gemini / DeepSeek 等宿主上做四端实测；未跑过的客户端一律标「未验证」。

## 这是什么 / 不是什么

- 是：帮观众解决一个具体、可跟做的省钱省事问题；用收藏、分享和关注转化评估，不承诺涨粉或收益。
- 不是：科技快播（那是 [laoli-tvp](https://github.com/stefli/laoli-tvp)）；不是数字人出镜（[laoli-tvp-dh](https://github.com/stefli/laoli-tvp-dh)）；不是自动发布。
- 用户授权「把技能推到 Git」**不等于**授权代发视频或托管成片。

## Install

1. 把本目录放到智能体的 skills / workflows 文件夹（或解压便携 ZIP）。
2. 先读 `START.md`，再打开 `SKILL.md`（frontmatter 的 `name` / `description` 决定何时加载）。
3. 每个项目复制 `templates/TASK.json` 与 `templates/HANDOFF.md` 到该项目根目录（相对路径，不要改成某家客户端的专用链接）。
4. 换客户端时先填 `CAPABILITIES.md`。缺的能力不要标成已完成。
5. 换客户端验收时，先跑 `tests/lht-fictional-folder-datestamp/`（已标明虚构测试，不可当作新闻或真实产品评测）。

Local source id（本 box 的共享技能编号，便于对照，不是执行依赖）：`skill-1795272765506`

## Layout

```
SKILL.md
START.md
README.md
CAPABILITIES.md
SERIES-snippet.md
templates/TASK.json
templates/HANDOFF.md
tests/README.md
tests/lht-fictional-folder-datestamp/INPUT/
tests/lht-fictional-folder-datestamp/TASK.json
tests/lht-fictional-folder-datestamp/GOLDEN.md
```

尚无已验收的渲染工程模板目录。待样片验收通过后再补可复用源模板，并在 TASK 里把 `render_template_status` 从 `pending_sample_acceptance` 改掉。

## Series

Part of **[laoli-skills](https://github.com/stefli/laoli-skills)** — shared skill pack for Justin / 老李的AI江湖 agents.

相邻边界：

| 仓 | 职责 |
|----|------|
| **laoli-lht**（本仓） | 老李上手台 9:16 实操圈粉 |
| [laoli-tvp](https://github.com/stefli/laoli-tvp) | TVP 科技播报竖屏成片 |
| [laoli-review](https://github.com/stefli/laoli-review) | 成片评审，不代改不代发 |
| [laoli-completion-growth](https://github.com/stefli/laoli-completion-growth) | 完播/涨粉改稿清单（叠加，不替代本专线） |

## License

Private workflow for the owner unless noted otherwise. Do not publish secrets, login state, API keys, or private model/gateway paths. Use relative paths and environment-variable *names* only.
