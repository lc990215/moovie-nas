# 影牛（Moovie）NAS 部署指南

在 NAS 上部署 [影牛 Moovie-Next](https://github.com/TwoThreeWang/Moovie-Next) 的非官方参考方案。以 [tv-v0.3.5](https://github.com/TwoThreeWang/Moovie-Next/releases/tag/tv-v0.3.5) 为核对基线，**不是**当前上游最新版。此仓库仅提供原创指南和配置模板，不含上游源码、私有改版、镜像归档或 APK。

| 部分 | 上游功能与部署方式 |
| --- | --- |
| 后端 | Go Web 与可独立运行的任务进程；PostgreSQL 保存作品库、账号、片单和观影记录。见 [后端部署](docs/backend.md)。 |
| Web 前端 | 浏览发现、搜索、片单、短评、观看进度、播放器。HTML 模板和静态资源由 Go 一起打包，无须额外启动 Node 服务。见 [前端部署](docs/frontend.md)。 |
| Android TV | 与 Web 分开安装，接入自建站点需使用明确指向该站点的兼容构建。见 [电视端部署](docs/frontend.md#android-tv)。 |

```text
浏览器 / Android TV → Web HTTP(S) 入口 → Go Web → PostgreSQL
                                                    ↑
                                           可选独立 Go Worker
```

不提供影视播放源、订阅凭据或数据快照。资料发现与视频播放是不同功能：部分目录数据依赖外部元数据服务；播放需要用户配置自己有权使用的订阅或媒体。启用可选服务前请核对当前版本支持情况和相应使用条款。

本仓库不为上游代码授予任何许可；自行取得与运行上游软件时，请遵循上游及相关权利人的条款。不要在提交、Issue 或 CI 输出中公开 NAS 地址、账户、数据库、订阅、应用密钥或私有电视包。
