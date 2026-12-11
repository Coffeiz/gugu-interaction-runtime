# 发版规范

中文 · [English](./RELEASE.md)

## 发版准备

1. 按公开 API 的兼容性选版本号。兼容修复升补丁版本，兼容新增功能升次版本，破坏性变更升主版本。
2. 同步更新 `package.json`、`package-lock.json`、两个根 README 的版本徽章，并补写 [CHANGELOG.md](../CHANGELOG.md)。
3. 用上一个发布 tag 到候选提交的差异核对变更范围。涉及打包时，检查 `npm pack --dry-run`，确认库入口和类型声明齐全，且排除 Demo、基准和测试文件。
4. 发布提交推上 `main` 后，确认该提交 SHA 对应的 [CI](../.github/workflows/ci.yml) 单测、E2E 和构建全部通过，再打 tag。

## Changelog 与 Release 说明

最新版本放在最前，标题用 `## vX.Y.Z — YYYY-MM-DD`。按「新功能」「改进」「修复」「破坏性变更」整理用户可感知的变化。破坏性变更附迁移办法，贡献者和问题报告者经核实后署名。排查过程和基准证据链接到开发日志或报告。

GitHub Release 正文以 changelog 为准。双语说明英文在前、中文在后，两版分类和内容对应，省略空节。

## 打 tag 与发布

1. 在通过 CI 的提交上创建并推送 annotated tag。tag 和 GitHub Release 标题统一使用纯 `vX.Y.Z`。
2. 跟进 tag 触发的 [npm 发布流程](../.github/workflows/publish.yml)。流程核对版本、运行检查、构建库，并使用 npm Trusted Publishing 发布。
3. 核实 npm registry 能查到精确版本，普通稳定版的 `latest` 指向新版本，同时确认 GitHub Release 对应同一 tag。
4. 发布前失败时先定位失败步骤，提交仍然有效就重跑原 tag 的发布任务。发布成功但 registry 仍在处理时，先复查版本可见性再决定是否重试。已发布版本需要修正代码时，使用新版本发版。
