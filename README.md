# FullStack Project 01: User Login (Using JavaScript Tech Stack🛠️)
> version 1.0
> 
> 用原生**HTML、CSS、JavaScript 和 Node.js**搭建的用户登录与注册学习项目
> 
> **适合已经接触过网页基础、希望理解浏览器、服务端与数据库如何协作的学习者**


## 📚项目内容
- 登录与注册页面
- 页面样式与浏览器端交互
- 服务端路由与 MongoDB 数据模型
- 仪表盘和失败提示页面

<img width="1280" height="763" alt="image" src="https://github.com/user-attachments/assets/438e7121-a1b5-4e1a-b29b-1dcb19645a87" />
<img width="1280" height="763" alt="image" src="https://github.com/user-attachments/assets/34677aa3-ac7d-4dd6-a7d4-0285bb64aad7" />
<img width="379" height="159" alt="image" src="https://github.com/user-attachments/assets/1fdba6c0-2752-4156-a5b3-bcaff36487ec" />
<img width="327" height="158" alt="image" src="https://github.com/user-attachments/assets/55777801-b67e-4693-b3ef-79c845c1dab0" />

## 🛠️技术栈
| 层级 | 技术 | 学习内容 |
| --- | --- | --- |
| 前端 | HTML、CSS、JavaScript | 表单、样式、浏览器交互 |
| 后端 | Node.js、Express 5 | 运行服务、处理请求与路由 |
| 数据层 | MongoDB、Mongoose 9 | 文档数据库、数据模型 |
| 项目依赖 | npm、dotenv、express-session | 依赖管理、环境变量、会话相关依赖 |
| 部署 | Render | 云端部署学习记录 |

| 技术 | 作用 |
|---|---|
| JavaScript | 编程语言 |
| Node.js | 让JavaScript在服务器端运行的运行环境 |
| Express | 简化Web服务器开发的框架 |
| MongoDB | 存储数据的数据库 |
| Mongoose | 在Node.js中操作MongoDB的对象数据建模工具 |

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

---

## 🚀创建MongoDB集群（MongoDB Atlas）
[MongoDB集群创建-官方地址](https://cloud.mongodb.com/v2/6b34c1a482fa40c9340c9e1e#/clusters)
### ✅Step01：创建Project和Cluster
<img width="1279" height="734" alt="image" src="https://github.com/user-attachments/assets/f62e5d3d-03bc-4077-a6bf-6db4524b2ce8" />
<img width="1279" height="701" alt="image" src="https://github.com/user-attachments/assets/f1be636b-2960-4287-9833-83ede11b7d32" />

### ✅Step02：选择套餐 + 填写Cluster name + 选择云服务商 + 地区
Region尽量选与Render服务相同或接近的地区
<img width="1680" height="1291" alt="image" src="https://github.com/user-attachments/assets/2bfd9c92-c4db-4fb4-bb4b-7e17edede288" />

### ✅Step03：数据库用户凭据
<img width="2554" height="1462" alt="b14d287b92404e9e47f5b52c84e799ca" src="https://github.com/user-attachments/assets/545860e7-4a7f-4e97-bb62-6f1084dddb3c" />


### <a name="connect-mongodb"></a>✅Step04：连接数据库并拿到连接字符串
<img width="2339" height="1279" alt="d504d268c829bcac5cd1e7566689d8e9" src="https://github.com/user-attachments/assets/fd5c2911-0d76-45f8-bd06-3e301acffcd1" />

（**之后把复制的连接字符串粘贴到Render配置环境变量的VALUE里**）

### 🚨Step05：开放网络访问权限！
**SECURITY → Database&Network Access → Add IP Address → 手动输入：`0.0.0.0/0`**
<img width="1275" height="701" alt="image" src="https://github.com/user-attachments/assets/be06927d-ae69-4544-9247-8e21a8b7356f" />

---

## 🚀Render部署过程
[Render部署教程-官方地址](https://render.com/docs/deploy-node-express-app)
### ✅Step01：在Render中为你的项目创建一个Project然后：Create new service
<img width="1264" height="689" alt="cfd28fa244fd2e47c7472a546057c785" src="https://github.com/user-attachments/assets/8000629f-4694-4aad-9d19-ed6153607861" />

### ✅Step02：New Web Services
<img width="1260" height="681" alt="28246d17ecfc36fd04207ce89cbb2e09" src="https://github.com/user-attachments/assets/3b41aad5-d8bc-466f-80b2-fbea2a188522" />

### ✅Step03: 填写配置（以本项目为例）
<img width="1257" height="576" alt="image" src="https://github.com/user-attachments/assets/f7466849-907d-4288-9f16-eb72e8c5dded" />
<img width="1222" height="559" alt="image" src="https://github.com/user-attachments/assets/251d8862-5949-4ca3-9ddd-85bf236b3bbb" />

### ✅Step04：配置环境变量
| KEY | VALUE |
|---|---|
| **MONGODB_URI** | 你的 [MongoDB Atlas连接字符串](#connect-mongodb) |
<img width="1223" height="420" alt="image" src="https://github.com/user-attachments/assets/ec3271cd-158f-44d2-bbcc-a2b8c636fbc7" />

### ✅Step05：Deploy web service 等待部署完成
<img width="1280" height="686" alt="image" src="https://github.com/user-attachments/assets/72afdc5e-79ec-4d54-a910-a525bfc4cba7" />

### 🎉Step06：复制地址 发送给你的好友测试一下😉
点击左侧**UserLogin**，找到服务的**onrender.com**地址
<img width="1270" height="505" alt="image" src="https://github.com/user-attachments/assets/f0fda24c-2541-4cb7-bb8a-31b2cc894d53" />

### 💡Tips：刷新Render部署
**Deploy latest commit**
<img width="1042" height="232" alt="image" src="https://github.com/user-attachments/assets/f1778797-e277-4b0b-b387-a2bee3fa7136" />

### 💻免费版Render的启动
如果过了相当长一段时间都没人访问网址，Render服务就会冷却，当再次打开网址时，会出现以下界面，不用担心，这是由于免费版的Render启动并没有那么快，需要**3min左右**的启动时间，静候就行☁
<img width="1280" height="761" alt="image" src="https://github.com/user-attachments/assets/09c27b16-fd89-4f19-a8fa-771eb100fe90" />

---

## 🗒️许可证
仓库采用 [MIT License](LICENSE)，使用前请阅读许可证内容
