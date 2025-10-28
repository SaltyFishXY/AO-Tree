# AO-Tree

AO-Tree 是一个围绕 [AO 去中心化计算平台](https://ao.arweave.dev/) 构建的实验性网页小游戏。玩家可以连接自己的 Arweave 钱包，在区块链上初始化并培育一棵属于自己的「自然树」，并使用自然代币触发雨滴与爱心等前端特效。项目主要演示如何在浏览器中调用 [`@permaweb/aoconnect`](https://github.com/permaweb/aoconnect) SDK 与 AO 进程互动。

## 功能亮点

- 🔐 **钱包连接**：通过浏览器内的 Arweave 钱包（例如 ArConnect）进行授权，获取当前地址。
- 🌱 **链上互动**：向指定的 AO 进程发送 `initTree`、`growTree`、`getTokenCount` 与 `Info` 等消息，展示链上返回的树形 ASCII 艺术与系统信息。
- 🌧️ **特效触发**：在本地消耗自然代币后生成雨滴、爱心等动画特效，并通过 WebSocket 将最新代币数量同步到后端服务。
- ♻️ **热更新开发体验**：借助 Webpack Dev Server 支持的热替换功能进行前端调试。

## 环境要求

在开始之前，请确保本地已经安装：

- [Node.js](https://nodejs.org/) 18 或更高版本（推荐使用带有 `npm` 的官方发行版）。
- Chrome、Firefox 等现代浏览器，并安装 Arweave 钱包扩展（如 [ArConnect](https://www.arconnect.io/)）。
- （可选）WebSocket 服务，监听 `ws://localhost:9000` 并处理 `updateTokenCount` 消息，用于持久化自然代币数量。

## 快速开始

```bash
# 安装依赖
npm install

# 启动开发服务器（默认 http://localhost:9000）
npm run start
```

首次运行时浏览器会自动打开 `dist/index.html`。点击页面中的「种一棵新的树」或「使用自然之力」按钮，会使用浏览器钱包对 AO 进程发送消息。请按照钱包扩展的提示完成授权。

> **提示**：`src/index.js` 中的 `processid` 默认指向示例 AO 进程。若要连接自己的进程，请替换为新的 Process ID，并根据合约逻辑调整消息参数。

## 目录结构

```
AO-Tree/
├── dist/              # 编译后的静态资源（HTML、bundle.js）
├── src/               # 前端源码，主要逻辑位于 index.js
├── tree.lua, tree2.lua, tree3.lua
│   └── 与树形 ASCII 艺术相关的 Lua 脚本示例
├── DbAdmin.lua        # 与代币或数据管理相关的 AO 脚本样例
├── webpack.config.js  # Webpack 打包与开发服务器配置
└── README.md
```

## 常见任务

- **更换 AO 进程**：修改 `src/index.js` 中的 `processid` 常量。
- **自定义动效**：在 `dist/index.html` 中的 CSS/JS 或 `src/index.js` 的 `triggerRainEffect`、`triggerLoveEffect` 函数内调整特效数量、颜色与动画。
- **生产构建**：项目未提供单独的 npm script，可使用 `npx webpack --mode production` 手动产出优化后的 `dist/bundle.js`。

## 故障排查

| 问题 | 可能原因 | 解决办法 |
| --- | --- | --- |
| 页面提示无法连接钱包 | 浏览器未安装 Arweave 钱包扩展，或未解锁钱包 | 安装/解锁 ArConnect，并在弹窗中授权访问 |
| AO 请求返回空数据 | Process ID 配置错误，或对应进程未部署相关操作 | 检查 `processid`、AO Explorer 上的进程状态 |
| 代币数量未同步 | 未运行本地 WebSocket 服务 | 若无需同步可忽略，或在本地实现对应的 WebSocket 处理逻辑 |

## 许可证

本项目遵循 [ISC License](./LICENSE) 许可协议。欢迎在遵守协议的前提下自由使用与修改。
