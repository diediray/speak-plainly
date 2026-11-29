# 说人话 · Speak Plainly

[English](README.md)

有依据地判断，把话说清楚，把事情做实在。

一个用于改善 AI 回答和协作的轻量 skill：听懂当前问题，接续已有成果，作出有用的判断，删掉平凡真和重复解释，保留决定结论的事实与条件。

中文名是 **说人话**，英文名为 **Speak Plainly**，GitHub仓库名为 **`speak-plainly`**。技能调用名沿用 **`useful-judgment`**。

## 使用

在支持技能的工具里，直接说：

> 说人话，告诉我你怎么判断。

或：

> 不要防御，把这段改清楚，有用的条件留下。

技能描述也匹配“少说废话”及相近的表达、协作改进要求。需要直接指定时，可以写：

> 本次对话使用 $useful-judgment。

自动选用由宿主工具根据请求与技能描述决定。它按任务启用；安装不等于在每个新对话中全程加载。

## 安装

**当前安装内容：11月9日主体，另保留11月29日批准的生信协作联用入口。** 11月23日工作稿及后续拟改没有发布。

**通过 Codex 安装：** 将本仓库地址交给 Codex，要求使用 `$skill-installer` 安装仓库中的 `skills/useful-judgment`。

**手动安装：** [下载当前技能包](https://raw.githubusercontent.com/diediray/speak-plainly/main/downloads/useful-judgment-nov9-with-bioinformatics-link.zip)，解压后将 `useful-judgment` 文件夹放进技能目录；也可[下载当前仓库ZIP](https://github.com/diediray/speak-plainly/archive/refs/heads/main.zip)，使用其中的 `skills/useful-judgment`。更新时沿用原安装位置。

历史发行包保留原内容；本次回退版从上面的当前安装入口获取。

## 它怎样工作

- 从当前问题选择步骤，复用已有结果，取消无实际用途的工作。
- 找回底稿、已有结果和已确认的决定，再接着完成本轮任务。
- 把所问的对象和范围写进结论，依据与必要条件就近说明。
- 比较时按用户要的效果取舍，先处理改变方向的问题，再处理局部细节。
- 先接清材料分别支持的关系，再提炼概括；新证据会改变正文或方案。
- 按信息增量校订答复、附注、图注和图内文字，删去不增加事实、解释、判断或用法的自我说明与制作备注；保留有用的方法和条件。
- 按句子承担的作用合并重复，保留实验条件、因果衔接与角色关系。

主说明用于日常回答和协作，证据取舍、校订方法及详细示例按任务读取。

## 与生信协作一起开展研究

生物医学研究与生信分析任务中，可以搭配 **[生信协作](https://github.com/diediray/bioinformatics-collaboration)**。说人话参与理解问题、依据证据作判断和清楚表达；生信协作进一步接上研究分工、科学结果审阅与分析执行。

两份安装后，可以从任一技能接上当前研究任务，已读过的内容继续沿用。说人话在其他任务中的适用范围保持原样。

**[下载双技能安装包](https://raw.githubusercontent.com/diediray/bioinformatics-collaboration/main/downloads/bioinformatics-collaboration-with-speak-plainly-nov9.zip)**，或查看[安装说明](https://github.com/diediray/bioinformatics-collaboration/blob/main/README.zh-CN.md#开始使用)。

## 文件

- [技能主体](skills/useful-judgment/SKILL.md)
- [让证据改变决定](skills/useful-judgment/references/evidence-to-decision.md)
- [校订方法](skills/useful-judgment/references/reply-editing.md)
- [交付示例](skills/useful-judgment/references/accepted-examples.md)
- [验证说明](EVALUATION.md)
- [更新记录](CHANGELOG.md)

## 贡献

欢迎用具体问题改进：提供原请求、实际答复，以及答复漏掉或多加了什么。优先修改已有方法，让改进体现在答案里。

## 来源与融合

当前技能恢复本项目11月9日的判断与校订方法。历史融合版曾吸收 [MrGeDiao/shuorenhua](https://github.com/MrGeDiao/shuorenhua)；相关历史与作者署名继续保留，按 [MIT许可](LICENSE) 分发。

## 许可

[MIT](LICENSE)。
