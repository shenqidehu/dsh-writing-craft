# dsh-writing-craft

面向 DeepSeek Harness（DSH）的**一般向写作技能**：把「去鱼味」和经典文学的笔法，做成另一个会话可以直接加载的工作流。

它不教华丽辞藻。它只管几件容易坏的事：故事里有没有活人，对白像不像人话，比喻有没有来源，留白够不够，同人会不会写成换皮恋爱，以及改稿究竟从哪儿下手。

## 包含

- [`skills/writing-general/SKILL.md`](skills/writing-general/SKILL.md) —— 一般向写作与改稿技能，约四千一百字。

技能正文覆盖：

- **去鱼味**：配方化、代糖化、过载化三种毛病，病征与反制；先写人，不逐条配平。
- **经典文学的精髓**：人物矛盾、限知视角、白描、有来源的比喻、对白作为行动、留白与潜台词、有用的互文、细节的手感、张弛与节制。
- **网文节奏**：第一屏给事件、主角有欲望和阻力、节末留钩、情绪由人物性格兑现。
- **同人保真**：遮名、世界、欲望三问；人物功课；原创角色的边界。
- **大型作品群像彩蛋**：三五个为宜，从原作关系与属性里长出来，放在生活接缝，点到为止，不抢主角的戏。
- **改稿顺序**：结构、删解释、砍比喻、对白过耳、查细节、查套路、最后才排格式；附交稿前十二问。
- **交付格式**：半角直双引号、六点省略号、──、段间空行、CRLF、UTF-8 无 BOM。

## 安装

DSH 从用户目录下的技能文件夹读取：`~/.dsh/skills/<技能名>/SKILL.md`。

Windows PowerShell：

```powershell
git clone https://github.com/shenqidehu/dsh-writing-craft.git
Copy-Item ".\dsh-writing-craft\skills\writing-general" "$env:USERPROFILE\.dsh\skills\writing-general" -Recurse -Force
```

macOS / Linux：

```bash
git clone https://github.com/shenqidehu/dsh-writing-craft.git
mkdir -p ~/.dsh/skills/writing-general
cp dsh-writing-craft/skills/writing-general/SKILL.md ~/.dsh/skills/writing-general/SKILL.md
```

装好后新开一个会话，技能列表里会出现 `writing-general`。任务匹配时会自动加载；也可以直接点名：

- 「用 writing-general 写一篇短篇……」
- 「按 writing-general 改这篇，只动对白，其他别改。」
- 「用写作技能看一遍，先别重写，告诉我鱼味重在哪里。」
- 「写……同人，先按同人三问对一下设定。」

## 怎么用

**写新稿。** 点明文体（原创 / 同人）、篇幅、人物或原作、想要的语气。有原作文本或人设卡就一并给出；没有也能写，技能会说明依据了哪些设定。

**改稿。** 说清范围：只改对白、只收结尾、删讲道理、去模板味、整篇回炉。技能先看结构，再动句子，不会悄悄把情节和人物关系换掉。

**写同人。** 提供原作名与角色、时间线和想要的关系阶段。技能会先做遮名、世界、欲望三问；需要其他原作角色当彩蛋时会克制地放，不让他们抢主线。

**写大纲。** 同样能用。技能会把「主角要什么、什么拦着她、每节末留下什么没兑现」按顺序列出来，而不是把大纲写成一串事件摘要。

## 目录结构

```
dsh-writing-craft/
├── README.md
└── skills/
    └── writing-general/
        └── SKILL.md
```

## 说明

- 本仓库只包含一般向写作方法，不包含任何私人文稿或样稿。
- `SKILL.md` 开头的 YAML（`name`、`description`）供宿主发现技能；正文为 Markdown，供会话加载。
- 版本：v1，2026-12-18。
