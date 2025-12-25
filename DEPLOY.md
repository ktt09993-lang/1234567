# 部署指南 (Deployment Guide)

这个应用包含前端 (React) 和后端 (Node.js/Express)。
因为GitHub Pages 只能托管静态网页，无法运行后端代码（无法连接数据库或调用API），所以推荐使用 **Vercel** 进行一键部署。Vercel 既免费又支持前后端同时运行。

## 1. 准备工作

### 1.1 注册 MongoDB (数据库)
为了让大家都能访问并保存数据，你需要一个云端数据库。
1. 访问 [MongoDB Atlas](https://www.mongodb.com/cloud/atlas/register) 并注册账号。
2. 创建一个免费集群 (Shared Cluster, FREE)。
3. 在 `Database Access` 中创建一个数据库用户（记住用户名和密码）。
4. 在 `Network Access` 中允许所有IP访问 (`0.0.0.0/0`)。
5. 点击 `Connect` -> `Drivers`，复制连接字符串 (Connection String)。
   - 格式类似：`mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority`
   - **重要**：把 `<password>` 替换为你刚才设置的密码。

## 2. 部署到 Vercel

1. **上传代码到 GitHub**
   - 将当前项目推送到你的 GitHub 仓库。

2. **在 Vercel 导入项目**
   - 访问 [Vercel](https://vercel.com/) 并使用 GitHub 登录。
   - 点击 "Add New..." -> "Project"。
   - 选择你的 `my-pixel-app` 仓库并点击 "Import"。

3. **配置环境变量 (Environment Variables)**
   在 Vercel 的导入页面（"Configure Project"），展开 **Environment Variables** 部分，添加以下变量：

   | 变量名 (Key) | 值 (Value) | 说明 |
   |Data|---|---|
   | `MONGODB_URI` | `mongodb+srv://...` | 刚才获取的 MongoDB 连接字符串 |
   | `JWT_SECRET` | `任何复杂的随机字符串` | 用于加密用户登录凭证 |
   | `SPARK_APP_ID` | (你的讯飞星火 AppID) | 聊天功能必需 |
   | `SPARK_API_SECRET` | (你的讯飞星火 API Secret) | 聊天功能必需 |
   | `SPARK_API_KEY` | (你的讯飞星火 API Key) | 聊天功能必需 |

4. **点击 Deploy**
   - 点击 "Deploy" 按钮。
   - 等待几分钟，Vercel 会自动构建并发布。

## 3. 访问网站
部署成功后，Vercel 会给你一个域名（例如 `my-pixel-app.vercel.app`）。
你可以把这个链接发给任何人，他们就可以注册账号并使用你的像素任务助手了！

## 常见问题
- **为什么不用 GitHub Pages?**
  GitHub Pages 只能放静态页面，你的应用有登录、存档和聊天功能，这些都需要后端服务器支持。Vercel 可以同时处理这两者。
- **本地开发**
  本地开发时，如果没有设置 `MONGODB_URI`，系统会自动使用本地文件存储 (`server/data/db.json`)。
