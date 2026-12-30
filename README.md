# UserLogin · 全栈学习项目 01

用原生 HTML、CSS、JavaScript 和 Node.js 搭建的用户登录与注册学习项目。适合已经接触过网页基础、希望理解浏览器、服务端与数据库如何协作的学习者。

**项目地址**：[GitHub · UserLogin](https://github.com/ElevenNie11/UserLogin)  
**学习笔记**：[飞书笔记](https://wonderfulworld.feishu.cn/docx/RqZvdL3eRobcbux69Edc7EvBnYg)

如果这份学习记录对你有帮助，欢迎点个 ⭐，也欢迎在 Issues 分享学习问题和改进建议。

## 项目内容

- 登录与注册页面
- 页面样式与浏览器端交互示例
- 服务端路由与 MongoDB 数据模型
- 仪表盘和失败提示页面

## 技术栈

| 层级 | 技术 | 学习内容 |
| --- | --- | --- |
| 前端 | HTML、CSS、JavaScript | 表单、样式、浏览器交互 |
| 后端 | Node.js、Express 5 | 运行服务、处理请求与路由 |
| 数据层 | MongoDB、Mongoose 9 | 文档数据库、数据模型 |
| 项目依赖 | npm、dotenv、express-session | 依赖管理、环境变量、会话相关依赖 |
| 部署 | Render | 云端部署学习记录 |

## 本地运行

准备 Node.js 20.19.0 或更高版本、npm 和可连接的 MongoDB 实例。版本下限来自锁文件中 Mongoose 的要求。

```bash
git clone https://github.com/ElevenNie11/UserLogin.git
cd UserLogin
npm ci
```

在项目根目录创建 `.env`，将连接地址替换为自己的 MongoDB 地址。下面以本地实例为例。

```dotenv
MONGODB_URI=mongodb://127.0.0.1:27017/userlogin
PORT=3000
```

启动项目。

```bash
npm start
```

打开 [http://localhost:3000](http://localhost:3000)。如果修改了 `PORT`，请使用对应端口。数据库连接失败时，先确认 MongoDB 实例已启动且连接地址正确。`.env` 中的实际连接信息应保留在本地。

## 项目结构

```text
UserLogin/
├── app.js                 # Express 服务入口
├── db.js                  # 数据库连接
├── models/
│   └── user.js            # 用户数据模型
├── public/
│   ├── login.html         # 登录页面
│   ├── register.html      # 注册页面
│   ├── fail.html          # 失败提示页面
│   └── loginStyle.css     # 页面样式
├── protected/
│   └── dashboard.html     # 仪表盘页面
├── package.json           # 依赖与命令
└── package-lock.json      # 依赖锁定文件
```

## 建议学习顺序

1. 从 `public/` 阅读页面结构、样式和登录页的浏览器脚本。
2. 阅读 `app.js`，观察页面与服务端路由之间的关系。
3. 阅读 `db.js` 和 `models/user.js`，了解数据库连接与数据模型的分工。
4. 本地启动项目，结合浏览器与服务端输出观察一次页面请求。
5. 尝试修改页面样式或提示文字，记录改动与运行结果。

这是一份学习项目。建议先掌握 JavaScript 基础、HTML 表单和 npm 的基本用法，再开始阅读服务端代码。

## 后续学习计划

- [ ] 添加页面运行截图或演示视频
- [ ] 为本地运行补充常见问题记录
- [ ] 增加自动化测试与可运行的测试命令
- [ ] 整理 Render 部署过程和遇到的问题

## 许可证

仓库采用 [MIT License](LICENSE)，使用前请阅读许可证内容。
