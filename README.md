# GitLab CI/CD + Ansible 自动化部署

## 概述

一个通过 GitLab CI/CD 驱动的自动化部署流水线：自动构建 Docker 镜像、推送到私有镜像仓库，并通过 Ansible 部署到生产节点。该项目面向**传统虚拟机/裸机 Linux 环境**（而非 Kubernetes），适用于尚未（或不需要）迁移到容器编排平台的团队。

## 架构

![架构示意图](docs/architecture.png)

1. **GitLab CI/CD**（自建 Runner）在代码推送时触发
2. **Build 阶段** — 构建 Docker 镜像并推送到私有 Docker Registry
3. **Deploy 阶段** — Ansible playbook 将 `docker-compose` 配置文件分发到目标节点，并通过 `docker-compose` 模块启动服务
4. **节点初始化**（独立 playbook，新节点接入时执行一次）— 为全新的 Ubuntu 主机做好接入流水线的准备：
   - 创建 LVM 逻辑卷并格式化为 XFS
   - 将逻辑卷挂载到 `/data`
   - 配置 Docker 的 APT 源与 Keyring
   - 安装 Docker 与 Docker Compose

## 技术栈

- GitLab CI/CD（自建 Runner）
- Ansible（基于 Inventory 的多节点自动化）
- Docker / Docker Compose
- Linux（Ubuntu）、LVM、XFS

## 项目亮点

- 从零设计完整的 构建 → 镜像仓库 → 部署 流水线
- 自动化新节点的环境准备（磁盘、文件系统、容器运行时），新服务器接入无需任何手动配置
- 基于 Ansible Inventory 管理多节点部署——不依赖 Kubernetes，适合仍在虚拟机上运行服务的团队

## 说明

本仓库中的主机名、用户名和 IP 地址均为示例占位符，已针对公开分享进行匿名化处理。
