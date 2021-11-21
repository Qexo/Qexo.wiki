## 什么是 API 密钥
在您完成初始化之后可在设置界面修改/创建 API 密钥，用于 Webhook 中的身份验证。若使用一键创建 Webhook 且没有创建过 API 密钥系统会随机生成一个 API 密钥
## Webhook 是什么
Qexo 中的 Webhook 指 /api/webhook 用于自动化操作，目前可用于自动清除缓存
## 安装后出现 504 Time out
出现这个问题表示您的数据库没有正确配置或没有允许所有 IP 白名单访问，可在 MongoDB 控制台进行修改，修改完成后**一定要重新部署**
## 安装后出现 5xx 错误
请检查你的数据库配置，如果确认没有问题请发出 Issue
## AssertionError("xxx object can't be deleted because its id attribute is set to None.")
请检查你是否曾使用过0.01或0.1版本，这两个版本有严重问题，请重新创建数据库并部署
