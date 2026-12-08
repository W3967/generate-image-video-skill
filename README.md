# generate-image-video

这是图片/视频生成 skill，把生成图片和视频做成一套可验收的流程：先定画幅、钩子和光线方向，再按九层写提示词、锁住角色形象，生成后读回按 0–5 分评分卡验收。规则按必须、应该、可以分级，大白话可以通过提问翻成专业提示词。

适合：图片、插画、立绘、头像、分镜，以及几秒到十几秒的短视频、镜头和动态展示。数据动画、动态文字、界面演示和扁平品牌短片不要用本 skill，改走 [vibe-motion](https://github.com/W3967/vibe-motion-skill)。

## 安装

本 skill 遵循 Agent Skills 格式（`SKILL.md` 前置的 `name` / `description`），不只适用于某一个工具。只把仓库里的 `generate-image-video/` 文件夹复制到所用工具的技能目录，最终路径里 `SKILL.md` 必须直接在 `generate-image-video/` 这一层，不要再多套一层，也不要把整个 git 仓库原样放进 skills。

| 工具 | 技能目录（用户级） |
| --- | --- |
| Muse | `~/workspace/custom-skills/generate-image-video/` |
| Claude Code | `~/.claude/skills/generate-image-video/` |
| Codex | `~/.codex/skills/generate-image-video/` |
| Gemini CLI | `~/.gemini/skills/generate-image-video/` |
| 通用（Agent Skills） | `~/.agents/skills/generate-image-video/` |

只在某个项目里使用，就放到该项目对应的 skills 目录。其他工具同样只复制 `generate-image-video/` 到它的 skills 目录。

示例（macOS / Linux）：

```bash
git clone https://github.com/W3967/generate-image-video-skill.git
mkdir -p ~/.claude/skills
cp -R generate-image-video-skill/generate-image-video ~/.claude/skills/
```

其他工具把上面最后一行换成上表对应的目录即可。

## 用法

当用户要生成图片、插画、立绘、头像、分镜，或几秒到十几秒的短视频、镜头和动态展示时使用。

- 头像、梗图、快速草图走最小流程：定画幅，写主体、风格和排除，出完整提示词，等用户点头或改了再生成，然后按图片质检验收、交付。
- 立绘、分镜、单镜或多镜视频走完整流程：先定画幅、钩子和光线方向，再按九层写提示词并做角色锁定，出完整提示词，等用户点头或改了再生成，然后读回，按评分卡验收、交付。
- 用户只说大白话时不要直接生成。能确定的直接写成完整提示词给用户看；还缺的画幅、钩子和光线方向，能用一张选项卡一起问；其余缺项一次只补一项。翻好后把完整提示词给用户看一遍，等点头或改了再生成。
- 验收用 0–5 分评分卡，单项低于 4 分只返工那一项；常见失败（会动的海报、二维滑脸、竖图裁进横框、冒出对白或配乐）出现即不达标。
- 图片默认交付无损 PNG，不要只给 JPG 或 WebP 压缩版。
- 用户验收通过后再记为定稿，验收前不要把版本写进记忆或画廊。

## 版本

- v1：把图片/视频生成做成可验收的流程——先定画幅、钩子和光线方向，再按九层写提示词、锁住角色形象，生成后读回按 0–5 分评分卡验收；规则按必须/应该/可以分级，大白话可通过提问翻成专业提示词；图片走最小流程，立绘/分镜/视频走完整流程。
