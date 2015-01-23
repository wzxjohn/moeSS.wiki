不论你使用的是哪个版本的 Apache ，默认的配置文件中一定有这一行：

`AllowOverride None`

请把这一行改为

`AllowOverride All`

来启用 `.htaccess` 以保证程序的正常工作。

如果安装成功之后除了首页以外的所有页面都是 404，请检查这个配置。