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

## 修改 Configs
将configs.example.py的文件名修改为configs.py，并根据注释修改数据库配置信息，例如
```python
CONFIGS = {
    'DOMAINS': ['.vercel.app', '127.0.0.1', '.yoursite.com'],   # 你所允许通信的域名（安全域名）
    'MONGODB_HOST': 'mongodb+srv://cluster0.xxxx.mongodb.net',  # MongoDB 连接地址
    'MONGODB_PORT': 27017,  # 如果使用该教程的步骤填写为 27017 即可
    'MONGODB_USER': 'abudu',  # MongoDB 用户名
    'MONGODB_DB': 'Cluster0',  # MongoDB 数据库名
    'MONGODB_PASS': 'JWo0xxxxxxxx',  # MongoDB 密码
}
```
  

## 执行命令部署
```bash
vercel --prod
```