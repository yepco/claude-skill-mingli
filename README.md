# 命理 skill（mingli）for Claude Code

一个 Claude Code 的命理专家 skill。八字 / 奇门遁甲 / 六爻 / 大六壬 / 风水 / 梅花易数 / 紫微斗数 / 塔罗 / 相法都能起局断事。

由「蒸馏课程」母 skill 从一套命理课程素材自动蒸馏而成，内含知识卡、问答对、案例库、心法原则和老师人格，**完全自包含，不联网、不依赖外部数据库**。

## 安装

1. clone 或下载本仓库，得到 `mingli/` 文件夹（里面有 `SKILL.md` 和 `knowledge/`）。
2. 把整个 `mingli/` 文件夹放到：

   ```
   ~/.claude/skills/mingli/
   ```

   最终路径应为 `~/.claude/skills/mingli/SKILL.md`（没有 `~/.claude/skills/` 就自己新建）。
3. 重开 Claude Code，输入 `/mingli` 即可调用。

## 用法

直接 `/mingli`，告诉它你要测什么。问八字就报 **出生年月日时 + 性别 + 出生地**。

## 目录结构

```
mingli/
├── SKILL.md              # skill 主文件（含老师人格 + 工作流）
└── knowledge/
    ├── cards.md          # 知识卡
    ├── qa.md             # 问答对
    ├── cases.md          # 案例库
    ├── principles.md     # 心法原则
    ├── teacher_prompt.md # 老师人格
    ├── sources.md        # 溯源说明
    └── index.json        # 索引
```

## 说明

- 知识库由课程素材蒸馏而来，**仅分发蒸馏后的知识结构，不含任何原始课程文件**；原始课程的文件清单、路径及联系方式均已移除。
- 命理内容**仅供学习参考**，不替任何人做生死 / 医疗 / 法律 / 重大投资决定。
