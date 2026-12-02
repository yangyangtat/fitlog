减脂保肌助手 V1.2 — 手动私人网盘同步版

部署：将本压缩包解压，把所有文件上传到 GitHub 仓库根目录（不要仅上传 ZIP），在 Settings > Pages 选择 main / (root)，开启 HTTPS。不要上传个人数据备份。手机用 Safari 打开 Pages 地址，分享 > 添加到主屏幕。若旧版已有记录，先在旧版设置页导出 JSON，再在新版导入；同一网页来源的原本地记录通常会保留。

首次配置 Google Drive（与 ChatGPT 的 Google Drive 连接独立）：
1. 登录 https://console.cloud.google.com/ ，创建项目，启用 Google Drive API。
2. 在 Google Auth Platform 设置 Branding、Audience、Data Access；个人测试选 External，并把自己的 Google 邮箱加入 Test users。添加范围 https://www.googleapis.com/auth/drive.file （仅限应用创建或获准使用的文件）。
3. Clients > Create Client > Web application。Authorized JavaScript origins 填实际 Pages 的来源，例如 https://你的GitHub用户名.github.io（不要加 /fitlog 路径）。不需要把 client secret 写入网页。复制 Client ID。
4. 打开部署后的程序，点顶部“网盘同步”，输入 Client ID，保存。点“同步到私人 Google Drive”，在 Google 登录弹窗选择自己的账号并授权。如登录组件首次加载，请再点一次按钮。若弹窗被拦截，先使用 Safari 普通浏览器窗口完成测试。
5. 成功后程序显示成功时间和备份链接；Google Drive 根目录新增 Fitlog-private-*.json 文件。ChatGPT 在网盘连接有效且能读取该文件时，可按最新备份分析。不要公开分享文件。
6. 需要恢复时先备份本机，再点“查看并恢复云端备份”，选择编号并确认覆盖本机。每次同步创建独立完整快照，不是自动双向合并。请不要同时在多个设备各自录入后直接互相覆盖。

隐私：仅点击同步时上传；Google access token 不写入本地存储或备份。Client ID 是公开标识符，不是密码，不要填写 client secret。没有后台上传，没有公开分享逻辑，没有自建服务器。Google Drive 是你的私人云端存储，但其账号与共享设置仍需你自行保护。

测试：JavaScript 语法及模拟 API 上传、失败保留、备份格式检查已通过。真实 OAuth、Google Drive 写入和恢复、iPhone 主屏幕及离线体验尚未实测。必须完成上述首次配置，才能实际使用云端同步。

官方配置参考：https://developers.google.com/drive/api/quickstart/js
