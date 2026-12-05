# 简短分享


一个基于 Cloudflare Workers 和 KV 存储的短链接生成服务。
因为[Cloudflare](https://www.cloudflare.com)的免费套餐有限制，所以不提供预览地址，请自行前往[cloudflare Work](https://dash.cloudflare.com)部署。  
正常来说免费套餐私人使用是完全够的，如有大量需求可付费升级套餐。

## 功能特点

- 🔗 生成短链接
- 🔒 支持密码保护
- ⏰ 支持链接有效期设置
- 🎨 简洁美观的用户界面
- ✨ 支持自定义短链接
- ⚙️ 支持API创建修改

## 部署步骤

### 准备工作（2026版Cloudflave worker部署教程,手把手教）

- 注册 [Cloudflare](https://dash.cloudflare.com) 账号
-------
- 去`存储和数据库`下的`Workers KV`中创建一个命名空间
![image](https://github.com/lhongcai/CloudflareWorker-KV-UrlShort-v1/blob/main/create_KV.webp)

- 去`计算`下的`Worker和Pages`中`创建应用程序`--`从Hello World!开始`
![image](https://github.com/lhongcai/CloudflareWorker-KV-UrlShort-v1/blob/main/create_worker.webp)

- `创建应用`--`部署`
![image](https://github.com/lhongcai/CloudflareWorker-KV-UrlShort-v1/blob/main/create_app.webp)

- 自动进入`概述`中，点击右上角的`</>编辑代码`
![image](https://github.com/lhongcai/CloudflareWorker-KV-UrlShort-v1/blob/main/edit_code.webp)

- 复制本项目中的[index.js](/index.js)的代码到Cloudflare Worker 点击`部署`
![image](https://github.com/lhongcai/CloudflareWorker-KV-UrlShort-v1/blob/main/deploy.webp)

- 在`设置`页中`+ 添加绑定`进入，选择`KV命名空间`--中变量名称填写`shortlink`, KV 命名空间填写你刚刚创建的命名空间
![image](https://github.com/lhongcai/CloudflareWorker-KV-UrlShort-v1/blob/main/settings_add_binding.webp)
![image](https://github.com/lhongcai/CloudflareWorker-KV-UrlShort-v1/blob/main/add_binding.webp)
![image](https://github.com/lhongcai/CloudflareWorker-KV-UrlShort-v1/blob/main/bind_KV.webp)


- 访问你的 Worker URL (例如: `https://url-shortener.你的用户名.workers.dev/short`)
 *预览图*
![image](https://github.com/lhongcai/CloudflareWorker-KV-UrlShort-v1/blob/main/urlshort-v1-1.webp)


**不建议直接用分配的Worker URL，因为kV常常被刷爆**
- 在`域`页中关闭`Worker URL` 和`+ 添加域名`
![image](https://github.com/lhongcai/CloudflareWorker-KV-UrlShort-v1/blob/main/add_domain_name.webp)
![image](https://github.com/lhongcai/CloudflareWorker-KV-UrlShort-v1/blob/main/connect_domain_name.webp)
![image](https://github.com/lhongcai/CloudflareWorker-KV-UrlShort-v1/blob/main/subdomain.webp)

- 直接访问`http://short.你的主域名`(但不能直接使用)
![image](https://github.com/lhongcai/CloudflareWorker-KV-UrlShort-v1/blob/main/urlshort-v1-2.webp)  
不是能用的主页面！需要加上路径`/short`
![image](https://github.com/lhongcai/CloudflareWorker-KV-UrlShort-v1/blob/main/urlshort-v1.webp)  

如果在主页直接能用，就进入`</>编辑代码`中  
第2行的`const ADMIN_PATH = "/short";`中short删掉  
第12行的`const STATICHTML = "https://lhongcai.github.io/CloudflareWorker-KV-UrlShort-v1/blob/main/404.html";`注释掉，行头加`//`  
![image](https://github.com/lhongcai/CloudflareWorker-KV-UrlShort-v1/blob/main/modify_code.webp)

### 步骤总结：

1. 创建KV
2. 粘贴work.js代码
3. 绑定KV
4. 绑定域名


## 使用说明

1. 访问你的 Worker URL (例如: `https://url-shortener.你的用户名.workers.dev/short`)
3. 输入需要缩短的链接
4. (可选) 设置:
   - 自定义短链接
   - 有效期
   - 修改密码
5. 点击生成按钮获取短链接

## API接口

本项目基于`https://github.com/lmq8267/CloudflareWorker-KV-UrlShort`，为了兼容项目`https://github.com/lmq8267/short-url-go`和项目`https://github.com/lmq8267/short-url-go`的API而修改

```
domain_name="域名" # 你的子域名，比如：short.123.xyz
long_url="" # 自定义内容
short_code="" # 短链接
password="" # 修改密码
curl  -Lk "${domain_name}/api" -X POST -d '{
      "longUrl": "'"${long_url}"'",
      "shortCode": "'"${short_code}"'",
      "type": "link",
      "expiration": "",
      "burn_after_reading": "false",
      "password": "'"${password}"'"
}'
```
其中 `longUrl` 表示 长链接或者文本内容
- `shortCode` 表示 后缀
- `type` 表示功能 link是链接 text是文本 html是网页
- `expiration` 表示有效期（分钟） 整数，留空表示永久有效
- `burn_after_reading` 表示是否启用阅后即焚 false关闭 true开启
- `password` 表示后缀密码，下次更新这个后缀的内容需要使用相同的密码才能更新

**配合natmap使用，来提交大内网web服务的访问http地址！**

## 注意事项
#### Workers  
每个请求最多占用 10 毫秒 CPU 时间  
第一个请求后的延迟最低  
每天最多 100,000 个请求 (UTC+0)  
#### KV  
全局性的低延迟键值边缘存储  
每天最多 100,000 次读取操作  
每天最多 1,000 次写入、删除和列出操作  
  
## 许可证

MIT License

## 感谢
感谢[Cloudflare](https://www.cloudflare.com)提供平台和服务。
