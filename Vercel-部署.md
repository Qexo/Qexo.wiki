## 下载 Release
在 [Release](https://github.com/am-abudu/Qexo/releases) 下载最新的版本 *Source code (zip)* 并解压
## 安装 Vercel-cli
```bash
npm i -g vercel
```
## 申请 MongoDB 
[注册 MongoDB 账号](https://www.mongodb.com/cloud/atlas/register) 创建免费 MongoDB 数据库，区域推荐选择 AWS / N. 
  Virginia (us-east-1) 在 Clusters 页面点击 CONNECT，按步骤设置允许所有 IP 地址的连接），创建数据库用户，并记录数据库连接信息，密码即为你所设置的值
![image](https://user-images.githubusercontent.com/51912589/140946317-bafeac24-fe3f-408b-927a-ca9a88168fa8.png)
## Fork 本项目
打开 [项目主页](https://github.com/am-abudu/Qexo) 点击 Fork 将项目复刻到您的账户下
## 创建 Vercel 项目
打开 [Vercel](https://vercel.com) 注册账号并绑定 Github 新建一个项目并绑定 Fork 的仓库
## 配置环境变量
打开项目主页 Settings -> Environment Variables 添加环境变量
| 名称 | 意义 | 示例 |
| --- | --- | --- |
| DOMAINS | 你所允许通信的域名（安全域名）注意双引号 | [".vercel.app", "127.0.0.1", ".yoursite.com"] |
| MONGODB_HOST | MongoDB 连接地址 | mongodb+srv://cluster0.xxxx.mongodb.net |
| MONGODB_PORT | MongoDB 通信端口 默认应填写 27017 | 27017 |
| MONGODB_USER | MongoDB 用户名 | abudu |
| MONGODB_DB | MongoDB 数据库名 | Cluster0 |
| MONGODB_PASS | MongoDB 密码 | JWo0xxxxxxxx |

## 部署
打开项目主页 Deployments -> 最近的一条部署 -> ⁞ -> Redeploy