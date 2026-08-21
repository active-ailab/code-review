# code-review

`code-review` 的仓库定位是“code review skills & prompt”，计划用于承载代码审查相关的 Skill 和提示词。

## 当前状态

当前仓库仍是最小骨架，尚未形成可安装或可直接调用的代码审查 Skill。已跟踪内容只有：

```text
.
├── README.md
├── .gitignore
└── .github/
    └── workflows/
        └── feishu-notify.yml
```

其中：

- `README.md` 仅包含仓库名称、`code review skills & prompt` 定位，以及一条 review gate smoke test 注释。
- `.gitignore` 是通用 Python 忽略规则，但仓库当前没有 Python 源码、包元数据或依赖声明。
- 仓库未包含 `SKILL.md`、提示词正文、安装脚本、使用示例、检查清单、测试或可执行审查工具。

## 能力边界

由于当前版本没有实际规则或实现，不能据此断言它已经支持按严重程度排序问题、行级评论、安全扫描、自动修复、GitHub/Gerrit 集成或任何特定语言的审查能力；也没有可验证的安装和调用方式。

## 后续完善时需要明确的内容

若将仓库建设为可用的代码审查 Skill，README 应随实际提交内容补充触发场景、审查维度、输出格式、安装方式、调用示例、支持的平台或语言、验证方法和限制。规则与工具落库前，本仓库应被视为代码审查 Skill/Prompt 的占位项目，而不是已经交付的审查产品。
