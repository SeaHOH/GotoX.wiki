- 什么是 SNI？  
    https://zh.wikipedia.org/wiki/服务器名称指示

- 被封锁网站的 SNI 和 GFW 有什么关系？  
    https://zh.wikipedia.org/wiki/防火長城#针对SNI的连接

- 如何绕过 GFW 对 SNI 的封锁？  
    修改 TLS 连接原本的 SNI 为其它未封锁的名称，或者不设置发送 SNI 扩展。

- 在 GotoX 中该如何设置和修改 SNI？  
    具体配置位置为 `config/ActionFilter.ini`，仅 fakecert 规则适用。  
    写法为：`域名 = SNI`（SNI 即以下几个选项），可参考[默认配置示例](https://github.com/SeaHOH/GotoX/blob/master/config/ActionFilter.ini)。  
    - 直接填写替代的域名字符串
    - 仅 `@none`，不发送 SNI
    - 仅 `*`，随机，默认生成方法
    - `*` 作为通配符，限定部分随机
    - `*{n}` 作为通配符，限定部分随机，可指定长度数字 n

    部分网站需配合 IPv6 使用，可以在 `forward/direct` 规则中用 `@v6` 限定。

- 如何判断网站是否被 GFW 封锁 SNI？以及如何选择伪造的 SNI 名称？  
    1. 新建标签页

    1. 按下 `F12` 打开开发者工具，选择 `网络/network` 面板
    1. 输入转到使用 HTTPS 的目标网址，等待页面加载完成，面板日志会记录失败的请求
    1. 点击日志条目查看，一般 `消息头/Headers` 中没有 `响应头/Response Header` 的就是 SNI 封锁
    1. Ping 上一步得到的域名，如果有回应，基本可以肯定就是 SNI 封锁，否则就是 DNS 污染或 IP 封锁
    1. 可以先尝试不发送 SNI，服务器将发送默认证书
    1. 如果上一步失败，尝试限定使用 IPv6 连接（如果有）
    1. 如果上一步失败，尝试修改原域名的次级域名作为 SNI，如：  
        `.palemoon.org = img.palemoon.org`  
    1. 或者修改成同一个服务器的其它未封锁域名，如：  
        `www.instagram.com = graph.cdninstagram.com`