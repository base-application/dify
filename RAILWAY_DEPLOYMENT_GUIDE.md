# Dify Railway 部署指南

本指南说明如何将 Dify 的 Docker Compose 配置转换为 Railway 平台支持的部署配置。

## 概述

Railway 平台支持多种部署方式，包括：
- 使用 `railway.toml` 配置文件进行服务配置
- 直接从 GitHub 仓库部署
- 使用模板部署数据库服务（PostgreSQL、Redis 等）

## 服务架构转换

### 原 Docker Compose 服务结构
- `api`: Dify API 服务
- `worker`: Celery 后台任务处理
- `web`: Next.js 前端应用
- `db`: PostgreSQL 数据库
- `redis`: Redis 缓存
- `nginx`: 反向代理
- `sandbox`: 代码执行沙箱

### Railway 部署结构
每个服务需要单独部署为独立的 Railway 服务：

1. **API 服务** (`railway.toml`)
2. **Worker 服务** (`worker/railway.toml`)
3. **Web 服务** (`web/railway.toml`)
4. **Nginx 服务** (`nginx/railway.toml`)
5. **PostgreSQL 数据库** (使用 Railway 模板)
6. **Redis 缓存** (使用 Railway 模板)

## 部署步骤

### 1. 数据库服务部署

#### PostgreSQL 数据库
1. 在 Railway 项目中点击 "New" → "Database" → "Add PostgreSQL"
2. Railway 会自动提供以下环境变量：
   - `PGHOST`
   - `PGPORT`
   - `PGUSER`
   - `PGPASSWORD`
   - `PGDATABASE`
   - `DATABASE_URL`

#### Redis 缓存
1. 在 Railway 项目中点击 "New" → "Database" → "Add Redis"
2. Railway 会自动提供以下环境变量：
   - `REDISHOST`
   - `REDISPORT`
   - `REDISPASSWORD`
   - `REDIS_URL`

### 2. 应用服务部署

#### API 服务
1. 创建新服务，选择 "Deploy from GitHub repo"
2. 选择项目仓库
3. 设置根目录为 `/` (项目根目录)
4. Railway 会自动检测根目录的 `railway.toml` 配置

#### Worker 服务
1. 创建新服务，选择 "Deploy from GitHub repo"
2. 选择项目仓库
3. 设置根目录为 `/worker`
4. Railway 会自动检测 `worker/railway.toml` 配置

#### Web 服务
1. 创建新服务，选择 "Deploy from GitHub repo"
2. 选择项目仓库
3. 设置根目录为 `/web`
4. Railway 会自动检测 `web/railway.toml` 配置

#### Nginx 服务
1. 创建新服务，选择 "Deploy from GitHub repo"
2. 选择项目仓库
3. 设置根目录为 `/nginx`
4. Railway 会自动检测 `nginx/railway.toml` 配置

### 3. 环境变量配置

需要为每个服务配置相应的环境变量。主要环境变量包括：

#### API 和 Worker 服务共享变量
```
# 数据库配置
DB_USERNAME=${{Postgres.PGUSER}}
DB_PASSWORD=${{Postgres.PGPASSWORD}}
DB_HOST=${{Postgres.PGHOST}}
DB_PORT=${{Postgres.PGPORT}}
DB_DATABASE=${{Postgres.PGDATABASE}}

# Redis 配置
REDIS_HOST=${{Redis.REDISHOST}}
REDIS_PORT=${{Redis.REDISPORT}}
REDIS_PASSWORD=${{Redis.REDISPASSWORD}}

# 应用配置
SECRET_KEY=your-secret-key
CONSOLE_WEB_URL=https://your-web-service.railway.app
CONSOLE_API_URL=https://your-api-service.railway.app
APP_WEB_URL=https://your-web-service.railway.app
APP_API_URL=https://your-api-service.railway.app
```

#### Web 服务变量
```
CONSOLE_API_URL=https://your-api-service.railway.app
APP_API_URL=https://your-api-service.railway.app
```

### 4. 服务间通信

Railway 提供私有网络，服务可以通过以下方式相互通信：
- 使用服务名称作为主机名
- 使用 Railway 提供的内部 URL
- 通过环境变量引用其他服务的连接信息

## 配置文件说明

### railway.toml 配置选项

```toml
[build]
builder = "DOCKERFILE"          # 使用 Dockerfile 构建
dockerfilePath = "Dockerfile"   # Dockerfile 路径
watchPatterns = ["**"]          # 监控文件变化模式

[deploy]
startCommand = "command"        # 启动命令
healthcheckPath = "/"          # 健康检查路径
healthcheckTimeout = 300       # 健康检查超时时间
restartPolicyType = "ON_FAILURE" # 重启策略
```

## 注意事项

1. **文件路径**: Railway 配置文件必须使用绝对路径
2. **环境变量**: 使用 `${{ServiceName.VARIABLE}}` 语法引用其他服务的环境变量
3. **网络**: Railway 自动处理服务间的网络连接
4. **存储**: 需要持久化存储的数据应使用 Railway 的 Volume 功能
5. **域名**: 每个服务会自动获得一个 Railway 域名，也可以配置自定义域名

## 迁移检查清单

- [ ] PostgreSQL 数据库服务已部署
- [ ] Redis 缓存服务已部署
- [ ] API 服务已部署并配置环境变量
- [ ] Worker 服务已部署并配置环境变量
- [ ] Web 服务已部署并配置环境变量
- [ ] Nginx 服务已部署（可选）
- [ ] 服务间网络连接正常
- [ ] 健康检查配置正确
- [ ] 域名和 SSL 证书配置完成

## 成本优化建议

1. **合并服务**: 考虑将 API 和 Worker 合并为单个服务
2. **按需扩展**: 根据实际负载调整服务实例数量
3. **监控使用**: 定期检查资源使用情况和成本
4. **缓存策略**: 合理配置 Redis 缓存以减少数据库负载

## 故障排除

1. **构建失败**: 检查 Dockerfile 路径和构建上下文
2. **启动失败**: 检查启动命令和环境变量配置
3. **服务连接**: 确认服务间的网络配置和环境变量引用
4. **健康检查**: 调整健康检查路径和超时时间

更多详细信息请参考 [Railway 官方文档](https://docs.railway.com/)。