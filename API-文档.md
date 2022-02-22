## 写在前面
1. Qexo 的 API 后方通常加上斜杠，否则可能出现重定向，可能会影响使用
2. 若没有特殊说明，以下 API **都需要鉴权**，具体方法为在 POST 或 GET 中添加项 token="API密钥"
3. Qexo 的 API 分为对外与程序请求使用两种，分别位于 pub 和 api 路径下，本文只说明对外 API，即可以通过 API 密钥进行校验
4. 若没有特殊说明，本文提到的参数均需要 POST 请求
## 对外 API
### pub/save/
修改文件
|  file   | content  |
|  ----  | ----  |
| 文件路径  | 内容 |
### pub/save_post/
修改文章
|  file   | content  |
|  ----  | ----  |
| 文章名  | 内容 |
### pub/save_draft/
保存文章草稿
|  file   | content  |
|  ----  | ----  |
| 文章名  | 内容 |
### pub/new/
新建文件
|  file   | content  |
|  ----  | ----  |
| 文件路径  | 内容 |
### pub/delete/
删除文件
|  file   |
|  ----  |
| 文件路径  |
### pub/delete_post/
删除文章
|  file   |
|  ----  |
| 文章名  |
### pub/create_webhook/
创建 Webhook 事件
|  uri   |
|  ----  |
| https://xxx/api/webhook/  |
### pub/upload/
上传图片
|  file   |
|  ----  |
| 图片  |
### pub/get_update/
获取更新
### pub/get_posts/
获取文章列表
### pub/get_pages/
获取页面列表
### pub/get_configs/
获取配置列表
### pub/get_images/
获取图片列表
### pub/fix/
自动修复程序
### pub/friends/
获取友链 **无需鉴权**
### pub/add_friend
新增友链
|  name   | url  | image | description | status |
|  ----  | ----  | ---- | ---- | ---- |
| 名称  | 链接 | 图片URL | 描述 | 状态(隐藏/显示) |
### pub/edit_friend
编辑友链
|  name   | url  | image | description | time | status |
|  ----  | ----  | ---- | ---- | ---- | ---- |
| 名称  | 链接 | 图片URL | 描述 | 该友链的时间戳 | 状态(隐藏/显示) |
### pub/del_friend
删除友链
| time |
| ---- |
| 该友链的时间戳 |
### pub/ask_friend
申请友链 **无需鉴权但需要在设置中开启**
|  name   | url  | image | description |
|  ----  | ----  | ---- | ---- |
| 名称  | 链接 | 图片URL | 描述 |
### pub/last
获取博主最后在线时间 **无需鉴权**