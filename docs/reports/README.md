# Performance reports

[中文](./README_zh.md) · English

[Documentation](../README.md)

## Writing a report

Use `YYYY-MM-DD-TYPE-short-topic.md`. Choose `TEST` for experiments, `OPT` for optimization, `INVEST` for investigation, or `VERIFY` for validation. Put the conclusion first, followed by scope, test environment, revision, method, results, and limitations.

For scripted runs, link the repository-relative script, record the exact command and the location of sanitized results. For benchmarks, record the fixture or real page, browser mode, throttling, sample counts, failures and exclusions. Label different environments and code revisions before comparing results. Distinguish missing measurements from zero. See the [benchmark runner](../../scripts/run-benchmark.mjs).

## Redaction

Keep only environment details needed to reproduce the result. Use aliases such as `devserver` and repository-relative paths. Remove credentials, private addresses, SSH targets, absolute workspace paths, and user data. Keep unredacted traces in controlled storage.

Benchmarks and optimization notes. The reports are in Chinese.

- [Benchmark report](./benchmark-report.md)
- [Optimization report](./performance-optimization-2026-10-20.md)
- [Follow-up](./performance-optimization-followup-2026-10-20.md)
- [i7-6700 grouped benchmark fix](./i7-6700-o1n2/README_zh.md)
