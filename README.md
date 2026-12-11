# PHC Baseline 学生安装

## 复制到 Codex 或 Claude Code

```text
请帮我自动下载并安装 PHC Baseline 1.0.0，装好后直接开始自测。

公开下载地址：
https://github.com/kulakeepor/phc-baseline-student-downloads/releases/download/v1.0.0/phc-baseline-practice-all-in-one.zip

请下载并解压 ZIP，把整个 phc-baseline-practice 文件夹放到当前客户端的用户技能目录：Codex 用 ~/.agents/skills/，Claude Code 用 ~/.claude/skills/。Windows 请使用我的用户目录下对应的位置。如已有同名旧版本，请先备份再替换。

安装后，请直接读取技能里的 SKILL.md，在当前对话开始「Baseline 自测」。每次只问我一个问题，依次让我用数字选择物理或化学、该学科的 Track，以及 Cycle。选完后请生成试卷 PDF，并把 PDF 和卷号发给我。我说「我做完了」后，再给我这张卷的解析。
```

[下载 1.0.0 统一安装包](https://github.com/kulakeepor/phc-baseline-student-downloads/releases/download/v1.0.0/phc-baseline-practice-all-in-one.zip)（约 1 MB，无需登录 GitHub）。包内含五轨 Cycle 1–3 的 15 个题包。

如需手动安装，解压 ZIP，把整个 `phc-baseline-practice` 文件夹放入相应目录。需要 Python 3.8 或更新版本。

| 客户端 | 用户技能目录 |
|---|---|
| Codex | `~/.agents/skills/` |
| Claude Code | `~/.claude/skills/` |

装好后输入「开始 Baseline 自测」，选学科、Track 和 Cycle，拿到试卷 PDF 与卷号。做完后可以按卷号取得解析。

资料用于非商业教育自测。题目及配图的原出处见卷面。MIT OpenCourseWare 改编内容沿用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)；New York State Education Department 材料遵循其[使用条款](https://www.nysed.gov/terms-of-use)。
