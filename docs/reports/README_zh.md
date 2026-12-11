# 性能报告

中文 · [English](./README.md)

[文档目录](../README_zh.md)

## 编写规范

文件名用 `YYYY-MM-DD-TYPE-简短主题.md`。类型可用 `TEST`（实验）、`OPT`（优化）、`INVEST`（排查）、`VERIFY`（验证）。结论放在开头，随后交代范围、环境、代码版本、方法、结果和限制。

脚本生成的报告要链接仓库内脚本，记录实际命令和脱敏结果位置。基准报告应注明合成夹具或真实页面、浏览器模式、节流倍率、样本数、失败和剔除规则。跨环境或版本比较前先标注来源，区分缺测与零。参见[基准脚本](../../scripts/run-benchmark.mjs)。

## 脱敏

只保留复现所需的环境信息。用 `devserver` 等代称和仓库相对路径，去除凭证、内网地址、SSH 登录目标、绝对工作区路径和用户数据。未脱敏 trace 放在受控存储中。

基准结果与优化记录。

- [基准总报告](./benchmark-report.md)
- [优化记录](./performance-optimization-2026-10-20.md)
- [后续验证](./performance-optimization-followup-2026-10-20.md)
- [i7-6700 分组复杂度修正](./i7-6700-o1n2/README_zh.md)
