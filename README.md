# OpenJenny

OpenJenny 是一个全栈应用程序，旨在提供Skill分享和管理平台。本项目包含前端（React + Vite）、后端（FastAPI）和数据库（MySQL）服务。

## 🚀 快速开始 (Quick Start)

本项目已完全容器化，可以通过 Docker Compose 一键启动。

### 前置要求 (Prerequisites)

- [Docker](https://www.docker.com/get-started)
- [Docker Compose](https://docs.docker.com/compose/install/)

### 启动项目 (Start Project)

在项目根目录下运行以下命令：

```bash
docker-compose up --build -d
```

该命令将构建并启动所有服务（db, backend, frontend）。

### 验证服务 (Verify Services)

启动完成后，您可以访问以下地址：

- **Web 前端**: [http://localhost:80](http://localhost:80)
- **Backend API**: [http://localhost:8669/docs](http://localhost:8669/docs) (API 文档)
- **Database**: 端口 `3307` (映射到容器内的 3306)

---

## 🤖 AI Agent 运行指南 (AI Agent Run Guide)

本节专为 AI Agent 设计，以便自动化工具能够理解和执行项目的部署与验证。

### 1. 环境检查 (Environment Check)
AI 应首先检查 Docker 环境是否就绪：
```bash
docker --version
docker-compose --version
```

### 2. 启动命令 (Launch Command)
执行以下命令启动整个应用栈：
```bash
docker-compose up --build -d
```
*注意：如果遇到权限问题，请尝试 `sudo docker-compose up --build -d`*

### 3. 健康检查 (Health Check)
AI 可以通过以下命令检查容器状态：
```bash
docker-compose ps
```
确保以下服务状态为 `Up` (或 `healthy`):
- `openjenny-db`
- `openjenny-backend`
- `openjenny-web`

### 4. 端口验证 (Port Verification)
- 前端入口: 端口 `80`
- 后端 API: 端口 `8669`
- 数据库: 端口 `3307`

### 5. 常见问题处理 (Troubleshooting)
- **端口冲突**: 如果 3307 或 8669 被占用，请修改 `docker-compose.yml` 中的 `ports` 映射。
- **数据库连接失败**: 确保 `server/.env` (或 Docker 环境变量) 中的 `DATABASE_URL` 指向 `db` 容器而不是 `localhost`。
  - 正确格式: `mysql+pymysql://root:123456@db:3306/openjenny`

---

## 项目结构 (Project Structure)

- `web/`: 前端代码 (React, Vite, Nginx)
- `server/`: 后端代码 (FastAPI, Python)
- `docker-compose.yml`: 容器编排文件
- `init.sql`: 数据库初始化脚本
