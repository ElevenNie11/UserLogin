# FullStack Project 01: User Login (Using JavaScript Tech Stack🛠️)

> 用原生**HTML、CSS、JavaScript 和 Node.js**搭建的用户登录与注册学习项目
> 
> **适合已经接触过网页基础、希望理解浏览器、服务端与数据库如何协作的学习者**


## 📚项目内容

- 登录与注册页面
- 页面样式与浏览器端交互
- 服务端路由与 MongoDB 数据模型
- 仪表盘和失败提示页面

## 🛠️技术栈

| 层级 | 技术 | 学习内容 |
| --- | --- | --- |
| 前端 | HTML、CSS、JavaScript | 表单、样式、浏览器交互 |
| 后端 | Node.js、Express 5 | 运行服务、处理请求与路由 |
| 数据层 | MongoDB、Mongoose 9 | 文档数据库、数据模型 |
| 项目依赖 | npm、dotenv、express-session | 依赖管理、环境变量、会话相关依赖 |
| 部署 | Render | 云端部署学习记录 |

## 📒项目结构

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

## 💡建议学习顺序

1. 从 `public/` 阅读页面结构、样式和登录页的浏览器脚本
2. 阅读 `app.js`，观察页面与服务端路由之间的关系
3. 阅读 `db.js` 和 `models/user.js`，了解数据库连接与数据模型的分工
4. 本地启动项目，结合浏览器与服务端输出观察一次页面请求
5. 尝试修改页面样式或提示文字，记录改动与运行结果
### 建议先掌握JavaScript基础、HTML表单和npm的基本用法，再开始阅读服务端代码

## 🚀Render部署过程
[Render部署教程-官方地址](https://render.com/docs/deploy-node-express-app)
### ✅Step01：在 Render 中为你的项目创建一个 Project
<img width="1264" height="689" alt="cfd28fa244fd2e47c7472a546057c785" src="https://github.com/user-attachments/assets/8000629f-4694-4aad-9d19-ed6153607861" />

### ✅Step02：New Web Services
<img width="1260" height="681" alt="28246d17ecfc36fd04207ce89cbb2e09" src="https://github.com/user-attachments/assets/3b41aad5-d8bc-466f-80b2-fbea2a188522" />

### ✅Step03: 填写配置（以本项目为例）
<img width="1250" height="521" alt="image" src="https://github.com/user-attachments/assets/d21b4a3b-4150-457d-8c2d-649687f7a9f5" />
<img width="1222" height="559" alt="image" src="https://github.com/user-attachments/assets/251d8862-5949-4ca3-9ddd-85bf236b3bbb" />

### ✅Step04：配置环境变量
| KEY | VALUE |
|---|---|
| `MONGODB_URI` | 你的 MongoDB Atlas 连接字符串 |
<img width="1224" height="293" alt="image" src="https://github.com/user-attachments/assets/06bb94cc-de89-4c06-be85-2a236506f997" />


## 🗒️许可证

仓库采用 [MIT License](LICENSE)，使用前请阅读许可证内容
