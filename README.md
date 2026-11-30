# OpenCloud for TerraMaster TOS

OpenCloud  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

OpenCloud 是自托管文件协作与 WebDAV 平台，提供文件存储、共享、Web UI 和 OIDC 登录能力。

- 上游项目：https://docs.opencloud.eu/
- Docker 镜像：opencloudeu/opencloud:4.0.10
- 项目仓库：https://github.com/waskevin/tnas-app-opencloud

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 4.0.10，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker run -d --name opencloud --restart unless-stopped -e TZ=Asia/Shanghai opencloudeu/opencloud:4.0.10
```

官方 Docker 流程必须先运行 `opencloud init` 生成 `/etc/opencloud/opencloud.yaml`，再启动 `server`；本仓库 Compose 首次启动自动完成初始化，映射 HTTPS 容器端口 9200 到宿主 10084，并持久化 `./config` 和 `./data`。部署前请设置 `OC_URL`（HTTPS 地址）、管理员密码和三个 secret 环境变量。

## 配置与数据

- 配置项以官方镜像文档为准。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 OpenCloud 上游项目许可证为准。

## 相关链接

- 上游：https://docs.opencloud.eu/
- 镜像：https://hub.docker.com/r/opencloudeu/opencloud


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
