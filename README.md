# Bindery for TerraMaster TOS

Bindery  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

Bindery 是一个自托管电子书和漫画转换服务，提供 5000 端口 WebUI、设备配置、监控目录和格式转换输出。

- 上游项目：https://github.com/jarynclouatre/bindery
- Docker 镜像：vavallee/bindery:sha-f26c50f
- 项目仓库：https://github.com/waskevin/tnas-app-bindery

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 `sha-f26c50f`，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker compose up -d
```

如应用提供 Web UI，请根据上游文档和镜像暴露端口配置 TOS 应用端口映射；不要直接复用系统保留端口。数据目录应映射到 NAS 应用数据目录，以便升级和备份。

## 配置与数据

- WebUI 由容器 8787 提供，TOS 入口映射为宿主 10576→8787。
- NAS 挂载目录默认由 TOS 以 root 创建，Compose 使用 `user: 0:0` 以确保首次启动可以初始化数据库；未使用 privileged 或 host network。`config`、`books`、`downloads` 为持久化目录；库和下载目录通过 `BINDERY_LIBRARY_DIR`、`BINDERY_DOWNLOAD_DIR` 指定。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 Bindery 上游项目许可证为准。

## 相关链接

- 上游：https://github.com/jarynclouatre/bindery
- 镜像：https://hub.docker.com/r/vavallee/bindery
- 官方 Docker 示例：https://github.com/jarynclouatre/bindery


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
