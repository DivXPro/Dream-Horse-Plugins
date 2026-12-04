# DreamHorse 官方交互插件

DreamHorse 交互工坊从本仓库的 [`catalog.json`](catalog.json) 发现插件。插件及共享运行时按独立版本发布，下载文件见 [Releases](../../releases)。

- 插件 Release 使用 `<id>-v<version>` 标签，附件 `plugin.json.gz` 包含交互模块和预演资源。
- 共享运行时使用 `runtime-<id>-v<version>` 标签，附件为 `runtime.mjs`。插件目录记录依赖的确切版本。
- 维护者发布并校验附件后再更新目录。已发布版本保留，供已有剧目按原版本加载。

This repository distributes DreamHorse interaction plugins and their shared runtimes. DreamHorse uses the catalog to find compatible releases and validates downloaded assets against the published SHA-256 checksums.
