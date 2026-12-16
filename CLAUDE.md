# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 仓库性质

Sphinx 中文个人学习笔记库：源文件在 `source/`，构建产物在 `build/`（不进 git）。无测试、无 CI，`make html` 构建成功即验证。

## 常用命令

```bash
make html    # 本地构建（sphinx-build 7.x）；也可按 build.sh 用 docker 镜像 docs_build:v2 构建
```

构建后验证行内标记渲染（结果必须为 0，裸反引号说明标记没被 docutils 识别）：

```bash
grep -c '``' build/html/<对应页面>.html
```

## 目录结构

- `source/index.rst` 是根 toctree，按主题分目录：`ai/`、`robotics/`、`programming/`、`systems/`（docker/linux/unix/windows/vagrant…）、`infra/`（git/database）、`docs/`、`embedded/`、`personal/`、`legacy/`
- 每个分类目录有自己的 `index.rst`，子页面通过其中的 `.. toctree::` 挂载；引用写相对路径**不带后缀**（如 `claude_settings` 对应同目录 `claude_settings.rst`）
- 新增笔记必须挂进对应目录的 toctree，否则不会出现在导航里

## 笔记写作规范（重要）

- **统一写 `.rst`，不要写 `.md`**：`conf.py` 只启用了 recommonmark，未启用 `sphinx_markdown_tables`，markdown 表格会退化成纯文本；表格用 RST 的 `list-table`
- 行内标记（`..`、`**粗体**`）与中文之间留空格；尤其 `` `..` `` 结束后**不要紧跟全角左括号「（」**——docutils 会把两对反引号吞成一个坏 code 块且无任何告警，只能靠上面的 grep 验证
- `conf.py` 启用的扩展：recommonmark、sphinx_math_dollar、mathjax、graphviz、inkscapeconverter

## Git 约定

- **不使用 worktree**：项目 `.claude/settings.json` 已设 `"worktree": {"bgIsolation": "none"}`，后台会话直接在主检出原地编辑、直接提交 master
- **不要代推 master**：push 由用户自己执行
- 提交信息用中文，`docs(分类):` / `chore(claude):` 风格
