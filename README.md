# review-for-alignment

**Agent 把讨论写成 Spec 时，字段一个没少，为什么还能把最重要的要求丢了？**

A two-pass Codex skill for catching requirements lost between a long conversation and the final spec. Read the deliverable first, then compare it with the original discussion.

我在给一次旧代码审计写 Spec 时遇到过这个问题。和 Agent 讨论出来的九个问题，写进 Spec 后变成了一行字段名。几位 reviewer 都通过了，直到我把两份内容摆在一起看。

## 试填一次就能看出区别

下面是一个改写的例子。

| 原讨论想弄清楚什么 | Spec 让人填什么 | 看起来合理的回答 |
| --- | --- | --- |
| 当初为什么要这样设计？后来踩了什么坑才改？现在准备怎么处理？ | 处置和理由 | 旧实现耦合太高，建议重写。 |

最后一栏回答了今天为什么要重写。接手人依然不知道，下次重写时要避开哪个坑。

**如果有人这样交差，你能拿出 Spec 里的哪一条打回去？**

一个可验收的改法是要求关键变更分别说明原约束、触发修改的反例、当前取舍和依据。找不到当年的动机时，注明查过哪些材料、还缺什么证据。别让后人替当事人编理由。

## 安装

这是一个纯 Markdown Skill，无需运行安装脚本。任选一个位置。已有同名目录时先核对版本。

**个人使用**（macOS / Linux / Git Bash）

```bash
git clone https://github.com/David-JA/review-for-alignment.git "$HOME/.agents/skills/review-for-alignment"
```

**个人使用**（PowerShell）

```powershell
git clone https://github.com/David-JA/review-for-alignment.git (Join-Path $HOME '.agents/skills/review-for-alignment')
```

**仅当前项目使用**

把 [SKILL.md](./SKILL.md)、[references/](./references/) 和 [LICENSE](./LICENSE) 一起复制到项目的 `.agents/skills/review-for-alignment/`。找不到新 Skill 时，检查目录层级并重启 Codex。详见 [OpenAI 的 Skill 说明](https://developers.openai.com/codex/skills/)。

## 怎么用

在**原讨论所在的会话**里交给主 Agent。把文件名换成你的交付物。

```text
请用 $review-for-alignment 只读评审 spec.md。
让一位不继承本次对话的 reviewer 先独立阅读，
说清接手后怎么做、什么结果会被拒收。
收到判断后，再让同一位 reviewer 回查我们最近几轮的原讨论。
按原问题组试填最弱答案，指出什么会被漏掉、哪条能拦住。
把恢复原意和新增建议分开。先别改文件。
```

1. **先看成稿。** 只给 reviewer 目标读者、用途、成稿和必要技术依据。保留第一次判断，别提前把你怀疑的问题告诉它。
2. **再看原讨论。** 对同一版逐组核对。原来有三张表，分别检查每张表要回答的问题。表头都在，并不能说明回答标准还在。
3. **修订后看差异。** 原 reviewer 可以接着跟进。要验证陌生人能否从零接手，再找没读过讨论的人。

有权限和工具时，reviewer 可按会话链接、关键词或起始句自行找原文。工具不可用时，第一阶段结束后再提供[获准的原文摘录](./references/external-review.md)。只有一个会话时也能自查，已知讨论背景的自查无法验证陌生读者的第一印象。

## 我试过什么

开发这个 Skill 时，我用本机版本对同一份旧 Spec 做了 8 次回放，截掉了后来我指出问题的对话。早期版本读完原讨论仍会漏检。最终版要求按原表分别试填并说明拒收依据。最后两位 reviewer 都在读到原讨论后才指出九问的回答标准被弱化。这是一个已知案例上的迭代结果，不能据此估计其他项目的检出率。

公开版去掉了本机特有的配套工具和配置，保留了两阶段评审和按原问题组试填的做法。适合多轮讨论形成的设计、需求、交接和验收材料。改错字或排版通常用不到。Skill 本身不授予读取私有会话、外发材料或修改项目的权限。

[MIT License](./LICENSE)
