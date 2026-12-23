# 部署说明

## 静态前端

构建产物由静态 Web 服务器托管，生产环境启用 HTTPS、长缓存和 gzip/Brotli。HTML 使用短缓存，带哈希的 JavaScript、CSS 和音频资源使用一年缓存。

## 反向代理

代理需要转发 `/api/` 和 `/health`，并保留 `X-Request-ID`。上传解析接口限制单文件 25 MB，超时 30 秒，解析完成后立即释放临时文件。

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:8787;
    proxy_set_header Host $host;
    proxy_set_header X-Request-ID $request_id;
    client_max_body_size 25m;
    proxy_read_timeout 30s;
}

location = /health {
    proxy_pass http://127.0.0.1:8787/health;
}
```

## 验收

```powershell
Invoke-WebRequest https://piano.shisanerliu.party/ -Method Head
Invoke-WebRequest https://piano.shisanerliu.party/health -Method Get
```

上线前检查跨域来源、上传大小限制、错误响应格式、音频上下文恢复和移动端触摸事件。生产密钥只能通过部署环境注入，不能写入仓库。
