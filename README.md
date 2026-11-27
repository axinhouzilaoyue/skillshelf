# Skillshelf

我的手写与精选 Agent Skills。把零散的 prompt、工作流和领域经验收进一个可复用的技能书架，给自己的 Codex 和其他兼容 Agent 使用。

## 当前收录

### clean-ui-baseline

用具体布局、颜色、字体、间距、交互和渲染验收规则，避免 AI 第一版界面过于臃肿。核心参数整理自 [@ZacharyZhang 的公开文章](https://x.com/ZacharyZhang/article/2125643199158817074)。

整个 Skill 只有一个文件：[`SKILL.md`](skills/clean-ui-baseline/SKILL.md)。

## 目录

```text
skillshelf/
├── README.md
└── skills/
    └── clean-ui-baseline/
        └── SKILL.md
```

## 安装

Magpie 会把“包含 `SKILL.md` 的文件夹”识别为一个 skill。把本仓库添加到 Magpie 的 Library 后，在安装面板中勾选 `clean-ui-baseline` 即可。

- GitHub 仓库：`axinhouzilaoyue/skillshelf`
- Skill 路径：`skills/clean-ui-baseline`
- Skill 名称：`clean-ui-baseline`

不要把仓库根目录直接当成一个 skill 文件夹。每个 skill 都在 `skills/` 下有独立目录，目录内必须直接包含 `SKILL.md`。

将需要的 skill 文件夹复制到目标 Agent 的 skills 目录。Codex 默认目录是 `$CODEX_HOME/skills`；未设置 `CODEX_HOME` 时通常为 `~/.codex/skills`。

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R skills/clean-ui-baseline "${CODEX_HOME:-$HOME/.codex}/skills/"
```

安装后可用显式名称调用：

```text
使用 $clean-ui-baseline 帮我做一个干净的 SaaS 后台首版界面。
```

也可以自然触发：

```text
这个 AI 生成的页面全是嵌套卡片和渐变，帮我按干净的首版基线重做。
```

## Skill 设计约定

- 每个 skill 使用独立目录：`skills/<skill-name>/SKILL.md`。
- `SKILL.md` frontmatter 必须包含 `name` 和 `description`。
- `name` 使用小写字母、数字和连字符，并与 skill 目录名一致。
- `description` 同时说明“做什么”和“什么时候使用”，因为 Magpie 和 Agent 都靠它发现 skill。
- 默认先写单个 `SKILL.md`。内容确实过大或存在明显不同的使用模式时，才拆 `references/`、`assets/` 等目录。
- 不提交 Magpie 安装后生成的 `skill.manifest`、`skill.sig` 或缓存文件。
- 收集来的 skill 标明来源和改动，不冒充原创。

## 来源与整理说明

`clean-ui-baseline` 的核心视觉参数整理自 [@ZacharyZhang](https://x.com/ZacharyZhang) 的公开文章《在做精细化UI前，最基础的让AI写出干净界面的前端规范》，原文链接：

- X Article: <https://x.com/ZacharyZhang/article/2125643199158817074>
- 作者博客: <https://zacharyzhang.com/blog/ai-frontend-design-rules>

本次整理将原文中的设计准则改写为可触发的单文件 Agent Skill，补充了适用边界、实现检查、无障碍注意事项和真实浏览器验收流程。原作者将其定位为首版参考规则，不是成品 UI 生成器；本仓库沿用这一边界。

## 许可证

本仓库暂未声明许可证。若准备公开分发，请根据是否允许他人复用、修改和再分发自行选择 License；尤其需要单独确认第三方整理内容的使用范围。
