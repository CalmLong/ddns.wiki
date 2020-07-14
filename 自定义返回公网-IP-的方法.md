程序中默认使用 `http://icanhazip.com` 提供的服务来获取你的公网 IP

你可以通过以下方法自建该服务

## Nginx

新建一个 `nginx` 配置文件并写入以下配置(示例)，访问 `ip.example.com` 即可返回你的本机公网 IP

```nginx
server
{
   listen 80;
   server_name ip.example.com;

   server_tokens off;
   charset utf-8;

   location / {
      default_type text/plain;
      return 200 $remote_addr;
   }
}
```

## 其他

自行编译 `server.go` 或者在发布页面下载并运行即可，程序默认监听 `:6666`；例如 `ip.example.com:6666`

支持 Nginx 反向代理

## 使用

程序启动时添加 `-s` 参数指向你的服务器地址即可 `./ddns -s "https://ip.example.com"`