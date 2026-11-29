# 当前安装内容 — 2026-11-29

说人话恢复11月9日主体，仅保留今天已批准的生信协作联用段。当前技能目录不包含后来的融合编辑底座、11月23日工作稿或后续拟改。

[当前说人话安装包](https://raw.githubusercontent.com/diediray/speak-plainly/main/downloads/useful-judgment-nov9-with-bioinformatics-link.zip) · [当前双技能安装包](https://raw.githubusercontent.com/diediray/bioinformatics-collaboration/main/downloads/bioinformatics-collaboration-with-speak-plainly-nov9.zip) · [中文安装说明](README.zh-CN.md)

生信协作的技能内容保持原样。旧标签和发行包按原版本保留；以下为历史发行说明。

---

# Speak Plainly v1.2.1 — 2026-11-29

在相关生物医学研究与生信任务中，接上已安装的生信协作，并沿用已经读过的内容。说人话原有触发描述和通用任务范围保持原样。

中英文介绍页增加[生信协作入口](https://github.com/diediray/bioinformatics-collaboration)，提供v1.2.1独立包与[双技能安装包](https://github.com/diediray/bioinformatics-collaboration/releases/latest)。原有编辑方法及上游署名继续保留。

---

# Speak Plainly · 说人话 — 2026-11-22

At that release, the main branch combined the shuorenhua editing foundation with Speak Plainly's judgment and collaboration methods.

- Reuse existing results and choose work for the question at hand.
- Remove empty caveats, repetition, and meaningless production notes.
- Check summaries against their facts, comparisons, and conditions.
- Keep useful relationships when rewriting and support selective undo.
- Use the repository's current `skills/useful-judgment` directory to install or update.

[Download the current repository](https://github.com/diediray/speak-plainly/archive/refs/heads/main.zip) · [中文说明](README.zh-CN.md)

The editing foundation is adapted from [MrGeDiao/shuorenhua](https://github.com/MrGeDiao/shuorenhua). Original copyright notices are retained under MIT.

## Earlier release notes

### Speak Plainly · 说人话 v1.2.0

Make a clear call. Explain what matters. Follow through.

First public release of Speak Plainly (说人话), a lightweight agent skill for useful judgments, clear answers, and continued work. The skill ID remains `useful-judgment`.

- Match requests such as “说人话”, “不要防御”, and similar requests to improve an answer, including short replies.
- Continue from existing drafts and results, and let evidence change the answer or plan.
- Cut empty caveats and repeated explanations while keeping useful facts, conditions, and relationships.
- Keep five core paragraphs, with references loaded as needed.

### Install

[Download the skill ZIP](https://raw.githubusercontent.com/diediray/speak-plainly/v1.2.0/downloads/useful-judgment-v1.2.0.zip) and place the extracted `useful-judgment` folder in your skills directory. Or ask Codex to use `$skill-installer` to install `skills/useful-judgment` from this repository.

[Download the source archive](https://github.com/diediray/speak-plainly/archive/refs/tags/v1.2.0.zip).

[English guide](https://github.com/diediray/speak-plainly#readme) · [中文说明](https://github.com/diediray/speak-plainly/blob/main/README.zh-CN.md)

### Validation

Three independent agents loaded the skill without the task naming it. Two regression answers passed directly; one new combination of existing material received a local correction by its author after independent review. See EVALUATION.md in the repository.

MIT license.
