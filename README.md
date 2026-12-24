# NullBot QQ 机器人前端

NullBot 的网页管理控制台，基于 **Vue 3、Vite 和 Element Plus**。通过控制台可以查看运行状态，管理用户、群组、文件和语录，并调整机器人配置。

[后端仓库](https://github.com/Zincoid/nullbot-backend) · [NullBot Monitor](https://github.com/Zincoid/nullbot-monitor)

## 本地启动

准备 Node.js 20.19+（20.x）或 22.12+。先启动 NullBot 后端，再在前端仓库根目录执行以下命令。

```sh
npm ci --legacy-peer-deps
npm run dev
```

Vite DevTools 的间接依赖仍声明了旧版 Vite 的 peer 范围，安装时使用上述参数，以现有锁文件为准。

打开 Vite 在终端显示的地址，默认使用 `http://localhost:5173`。登录使用后端已有的控制台账号。

## 接口代理

前端统一访问 `/api/`。开发服务器会把请求转发到 `http://localhost:8080`，并将路径中的 `/api` 前缀改为 `/nullbot`。如果本机后端监听其他地址，可在 [vite.config.js](vite.config.js) 中调整代理目标。

## 构建与部署

```sh
npm run build
```

构建产物位于 `dist/`。用 Nginx 提供静态文件时，让前端路由回退到 `index.html`，并转发 `/api/` 和 `/ws`。独立部署可参考 [nginx.conf](nginx.conf)，Docker Compose 部署可参考 [nginx-docker.conf](nginx-docker.conf)。
