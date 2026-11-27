# WireMock for TOS

WireMock simulates HTTP services for development and tests. Install the package for your NAS architecture on TOS 7 with Docker Engine.

From the NAS, create a stub, try it, and save the mappings for the next container start.

```sh
curl -fsS -X POST http://127.0.0.1:19230/__admin/mappings \
  -H 'Content-Type: application/json' \
  -d '{"request":{"method":"GET","url":"/sample"},"response":{"status":202,"jsonBody":{"source":"wiremock"},"headers":{"Content-Type":"application/json"}}}'
curl -fsS -i http://127.0.0.1:19230/sample
curl -fsS -X POST http://127.0.0.1:19230/__admin/mappings/save
```

The app listens on the NAS loopback interface. If you need to use it from another device, reach it through an authenticated proxy that restricts access to `/__admin/`. Back up the Docker volume mounted at `/tmp`, where WireMock stores saved mappings and response files under `/tmp/wiremock`.

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 上安装对应架构的包。从 NAS 本机运行上方命令添加存根，验证 `/sample` 返回 HTTP 202，再保存配置。需要其他设备访问时，请使用带身份验证的代理，并限制 `/__admin/` 管理接口的访问。

WireMock 将已保存的存根及响应文件写入 `/tmp/wiremock`，请备份容器挂载到 `/tmp` 的 Docker 卷。

[Stubbing guide / 存根配置](https://wiremock.org/docs/stubbing/) · [Upstream license / 上游许可证](https://github.com/wiremock/wiremock/blob/3.13.2/LICENSE.txt)

[Privacy policy / 隐私政策](PRIVACY.md)
