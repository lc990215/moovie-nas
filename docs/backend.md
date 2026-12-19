# 后端部署

## 准备镜像和数据库

1. 从 [上游发行页](https://github.com/TwoThreeWang/Moovie-Next/releases/tag/tv-v0.3.5) 自行取得有权使用的源码。核对该版本文档和需要的配置项；基线需要 Go 1.25.x。以下命令在上游源码目录执行，构建适用于当前 Docker 主机的平台：

   ```sh
   docker build -t moovie-local:tv-v0.3.5 .
   ```

   如果 PC 与 NAS 架构不同，在 NAS 本机或适配的平台构建器上构建。此仓库不提供预装镜像，不要求旧环境的专用网络或自定义代理。
2. 使用支持目标架构的 PostgreSQL 17 + pgvector 镜像（模板默认 `pgvector/pgvector:pg17`）。数据库初始化需要 `vector` 和 `pg_trgm`，由模板的初始化 SQL 创建。该 SQL **仅在空数据卷首次初始化时执行**；复用现有库，请在备份后确认扩展已安装。
3. 从本仓库根目录执行：

   ```sh
   cp deploy/.env.example deploy/.env
   cd deploy
   # 设置 DB_PASSWORD 和 APP_SECRET；两个值都要独立、随机，不可留空
   docker compose config --quiet
   docker compose up -d
   docker compose ps
   curl -fsS http://127.0.0.1:5200/healthz
   ```

   环境文件不要提交。数据库仅在容器网络内可访问，Web 会运行数据库迁移。初次启动先用回环或私有管理网络创建首个管理员（核对上游版本的首账号及注册规则），不要把未初始化的入口暴露给公网。开发配置仅限受控验证，可能将邮件内容写入日志。

## 正式使用与维护

- 正式对外服务时，将 `APP_ENV` 改为 `production`，`SITE_URL` 改成最终的 HTTPS 站点，按上游配置 SMTP（注册、找回密码）、可信反代与应用密钥。只信任执行转发的代理，不信任任意访客送来的转发头。通过应用日志核对实际生效的配置，分享日志前去除账户及凭据。
- 模板默认令 Web 运行任务；需要独立 Worker 时，将 `JOBS_IN_WEB=false`，用 `docker compose --profile worker up -d` 同时启动 Web、数据库和 Worker。同一数据库不要无意中开启多套相同定时任务。
- 豆瓣／TMDB／Wikidata 等元数据、AI、弹幕、邮件按需要添加。先核对上游变量名，再在本地配置，不把第三方密钥写进镜像或模板。
- 更新前备份 PostgreSQL、应用配置与密钥，验证恢复后再执行变更。监控 `/healthz`、Web 日志和任务状态；不要用 `docker compose down -v` 作为常规停止方式。
