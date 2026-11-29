# Speak Plainly · 说人话

[中文说明](README.zh-CN.md)

Make a clear call. Explain what matters. Follow through.

A lightweight agent skill for answering the actual question, making reasoned judgments, and continuing work from what already exists. It cuts empty caveats and repeated explanations while keeping the facts, conditions, and connections that make an answer useful.

**Speak Plainly** is the English name of **说人话**. The skill ID remains **`useful-judgment`**. Its instructions and examples are currently written in Chinese.

## Use

In a tool that supports skills, ask naturally:

> 说人话，告诉我你怎么判断。

> 不要防御，把这段改清楚，有用的条件留下。

The description also covers similar requests to improve an answer or the way the assistant works with you. To select it explicitly:

> Use $useful-judgment for this conversation.

The host selects skills from their descriptions. Installation makes the skill available; requests determine when it is loaded.

## Install

**Current package: the 2026-11-09 core instructions, plus the approved Bioinformatics Collaboration connection.** The later fusion and local development drafts are not included.

**With Codex:** give Codex this repository's address and ask it to use `$skill-installer` to install `skills/useful-judgment`.

**Manually:** [download the current skill package](https://raw.githubusercontent.com/diediray/speak-plainly/main/downloads/useful-judgment-nov9-with-bioinformatics-link.zip) and copy the extracted `useful-judgment` folder into your skills directory. Or [download the current repository ZIP](https://github.com/diediray/speak-plainly/archive/refs/heads/main.zip) and use `skills/useful-judgment`. Keep the existing installation location when updating.

Tagged releases retain their original contents. Use the current installation links above for the restored version.

## How it works

- Choose steps for the current task, reuse existing results, and skip work that adds no useful result.
- Recover the current draft, existing results, and agreed decisions before continuing the task.
- Put the requested scope in the judgment and keep deciding evidence and useful conditions beside it.
- Compare choices by the effect the user wants, addressing differences that change the direction before local details.
- Connect the relationships supported by the material before summarizing; let new evidence change the answer or plan.
- Review answers, notes, captions, and text inside figures for added information. Remove self-commentary and production notes that add no facts, explanation, judgment, or practical use; retain useful methods and conditions.
- Merge repeated wording by its function, keeping useful conditions, transitions, and relationships.

The core instructions cover everyday answers and collaboration. Evidence, reply-editing methods, and examples are loaded when relevant.

## Research with Bioinformatics Collaboration

For biomedical and bioinformatics work, pair Speak Plainly with **[Bioinformatics Collaboration](https://github.com/diediray/bioinformatics-collaboration)**. Speak Plainly helps understand the question, reason from evidence, and communicate clearly; the companion skill adds research-specific collaboration, scientific review, and analysis execution.

When both are installed, either skill can bring in the other for the current research task. Already-read instructions are reused. Speak Plainly keeps its existing scope for other work.

**[Download both together](https://raw.githubusercontent.com/diediray/bioinformatics-collaboration/main/downloads/bioinformatics-collaboration-with-speak-plainly-nov9.zip)**, or follow the [installation instructions](https://github.com/diediray/bioinformatics-collaboration#get-started).

## Contents

- [Core instructions](skills/useful-judgment/SKILL.md)
- [Let evidence change the decision](skills/useful-judgment/references/evidence-to-decision.md)
- [Editing method](skills/useful-judgment/references/reply-editing.md)
- [Examples](skills/useful-judgment/references/accepted-examples.md)
- [Evaluation notes](EVALUATION.md)
- [Changelog](CHANGELOG.md)

## Contribute

Bring a concrete example: the request, the actual answer, and what it missed or added. Prefer a useful change to the existing method, demonstrated in the resulting answer.

## Source and adaptation

The current skill restores Speak Plainly's 2026-11-09 judgment and reply-editing methods. Earlier fusion versions adapted [MrGeDiao/shuorenhua](https://github.com/MrGeDiao/shuorenhua); their history and copyright notices are retained under the [MIT license](LICENSE).

## License

[MIT](LICENSE).
