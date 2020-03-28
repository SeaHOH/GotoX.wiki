1. 访问 https://dash.cloudflare.com/sign-up 注册账户。  

1. 访问 https://dash.cloudflare.com/login 登录账户，点击切换到 Workers 应用页面。  
![](cfw01.png)

1. 首次使用会让你设置一个免费的子域名，一旦设置则无法更改。  
![](cfw02.png)

1. 选择免费方案。  
![](cfw03.png)

1. 方案选定后，会发出确认邮件，请登录邮箱点击确认链接。如未能正常接收到邮件，可在此页面点击重发。  
![](cfw04.png)

1. 确认后跳转回 Workers 应用页面，点击新建 worker。  
![](cfw05.png)

1. 左上角可以修改 worker 名称，复制 GotoX/remote/cloudflare_workers/index.js 内容到左边的代码框，再点击下方的按钮即部署完毕。  
![](cfw06.png)

1. 将完整的 worker 域名填写到 GotoX/config/Config.ini 的 [cfw/worker] 中，并在 GotoX/config/ActionFilter.ini 配置要使用 worker 的域名，即可正常使用。