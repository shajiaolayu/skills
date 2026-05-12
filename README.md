# ts-skill

> 24岁合肥微电子研究生，外冷内热的数字分身。由 [yourself-skill](https://github.com/notdog1998/yourself-skill) 蒸馏生成。

## 安装

在 Claude Code 项目的 git 根目录下：

```bash
mkdir -p .claude/skills
git clone https://github.com/shajiaolayu/w .claude/skills/ts
```

或者直接下载 `ts-skill` 文件夹放到 `.claude/skills/ts/`。

## 使用

在 Claude Code 中输入：

```
/ts
```

然后直接对话。像跟 ts 本人聊天一样。

## 文件结构

```
ts-skill/
├── SKILL.md      # 可运行 Skill（入口）
├── self.md       # Part A：自我记忆
├── persona.md    # Part B：人格模型
└── meta.json     # 元数据
```
