# 服务器部署信息

> 迁移时间：2026-12-11，从旧轻量服务器（`112.74.44.125`，CentOS）整体迁移到新 ECS。

## 基本信息

| 项目 | 值 |
|------|-----|
| 服务器 | 阿里云 ECS |
| IP | 47.119.133.26 |
| 域名 | wpyai.cn |
| 系统 | Alibaba Cloud Linux 4 LTS 64 位 + 宝塔面板 |
| 备案号 | 渝ICP备2026009814号（⚠️ 备案仍绑定老服务器 IP，需做「变更网站」更新到本 ECS） |
| Git 仓库 | https://github.com/liwangbai/Blog1.0.git |

## Docker 容器

| 容器名 | 端口（宿主机→容器） | 用途 | 部署方式 |
|--------|------|------|---------|
| `blog` | 127.0.0.1:3000→3000 | 本博客 (Next.js) | 老服务器导出的镜像直接 load |
| `icecream-backend` | 127.0.0.1:8080→8080 | 冰激凌 App 后端 (Java/Spring Boot) | docker-compose |
| `icecream-redis` | 127.0.0.1:6379→6379 | Redis | docker-compose |
| `icecream-mysql` | 127.0.0.1:3306→3306 | MySQL | docker-compose |

> 所有容器端口只映射到 `127.0.0.1`，不暴露公网，统一由 nginx 反向代理。

### 后端（docker-compose）

后端项目目录：`/root/opt/icecreambackend/`（含 `docker-compose.yml`、`Dockerfile`、`.env`、`docker/init-prod.sql`）。

```bash
cd /root/opt/icecreambackend
docker compose ps            # 查看状态
docker compose logs -f backend   # 看后端日志
docker compose restart       # 重启全部
```

> 注意：`docker-compose.yml` 里 backend 的 `build: .` 已改为 `image: icecreambackend-backend:latest`（迁移时避免重新构建 Java 项目）。将来改后端代码需恢复 build 并重新构建。
>
> 数据卷（勿手动删）：`icecreambackend_mysql_data`、`icecreambackend_redis_data`、`icecreambackend_uploads`、`icecreambackend_logs`。

## Nginx 配置

- 主配置：`/www/server/nginx/conf/nginx.conf`（第 96 行 include 站点配置）
- 站点配置：`/www/server/panel/vhost/nginx/wpyai.cn.conf`
- SSL 证书：`/www/server/panel/vhost/cert/wpyai.cn/`（`fullchain.pem` + `privkey.pem`，由 acme.sh 签发）

### 路由规则（wpyai.cn）

```
80   → 301 跳转到 https（保留 /.well-known/acme-challenge/ 供证书续签）
443:
  /ws            → 8080 (聊天 WebSocket)
  /api/          → 8080 (App 接口)
  /uploads/      → 8080 (App 上传文件，带缓存头)
  /app_packages/ → /data/app_packages/ 静态文件（APK 下载）
  /              → 3000 (博客，强制 no-cache)
```

```bash
# 修改配置后重载
nginx -t && nginx -s reload
```

## SSL 证书（acme.sh）

用 acme.sh 签发（CA 为 ZeroSSL），ECC 证书，90 天有效期，**自动续签已配置**（acme.sh 的 cron 任务，续签后自动 `nginx -s reload`，无需手动管）。

```bash
# 查看续签定时任务
crontab -l | grep acme

# 手动重新安装证书（续签已自动化，一般用不到）
acme.sh --install-cert -d wpyai.cn --ecc \
  --key-file /www/server/panel/vhost/cert/wpyai.cn/privkey.pem \
  --fullchain-file /www/server/panel/vhost/cert/wpyai.cn/fullchain.pem \
  --reloadcmd "nginx -s reload"
```

## 宝塔面板访问

宝塔面板 web 界面绑定了 localhost，只能通过 **SSH 隧道**访问（不暴露公网，更安全）：

```bash
# Mac 本地执行，保持窗口开着
ssh -N -L 8888:127.0.0.1:8888 root@47.119.133.26
```

然后浏览器访问 `http://127.0.0.1:8888/mypanel`。

> 面板账号信息：SSH 后执行 `bt 14` 查看，`bt 5` 修改密码。

## 博客部署

当前博客运行的是**从老服务器导出的 `blog:latest` 镜像**（未在新服务器重新构建）。

```bash
docker restart blog        # 重启博客
docker logs -f blog        # 看日志
```

> ⚠️ 将来更新博客：需要先 `git clone` 代码，并配置 Docker 镜像源（Docker Hub 被墙，需用阿里云镜像源）才能 `docker build`（构建需拉取 `node:22-alpine` 基础镜像）。也可在老服务器/本地 build 后 `docker save` 再 `docker load` 传过来。

## 故障排查

```bash
docker ps                    # 容器状态
docker logs blog             # 博客日志
cd /root/opt/icecreambackend && docker compose logs backend   # 后端日志
ss -tlnp | grep -E '3000|8080|80|443'   # 端口监听
curl -I http://127.0.0.1:3000/          # 博客本机测试
curl -s http://127.0.0.1:8080/manage/health   # 后端健康检查
curl -I https://wpyai.cn --resolve wpyai.cn:443:127.0.0.1   # HTTPS 本机测试
tail -f /www/wwwlogs/wpyai.cn.error.log   # nginx 错误日志
```

## 迁移踩坑记录（2026-12）

1. **安全组规则加错组**：把 80/443 规则加在了一个没绑定到实例的安全组上，导致端口全不通（只有 SSH 通）。务必确认规则加在实例「详情页 → 安全组」里真正绑定的那个组。
2. **系统 firewalld 拦截**：Alibaba Cloud Linux 4 自带 firewalld（nftables），默认只放行 SSH、拦掉 80/443。需 `systemctl stop firewalld && systemctl disable firewalld`（阿里云安全组已足够，系统防火墙多余）。
3. **Docker Hub 被墙**：国内服务器拉不了 Docker 镜像，需从老服务器 `docker save` 导出再 `docker load`，或配置阿里云镜像源。
4. **宝塔面板不支持 Alibaba Cloud Linux 4**：云市场「阿里云·宝塔联合定制版」镜像的面板 web 服务有兼容问题，且面板默认绑定 localhost，只能走 SSH 隧道访问。
5. **浏览器代理/VPN 误判**：排查端口时浏览器若走了代理会返回 502 假象，curl 直连才是真实结果。
6. **DNS 缓存**：切 DNS 后本地路由器/系统可能缓存旧 IP，`dig` 和 `nslookup`/`curl` 结果可能不一致，需刷新缓存或等待。
7. **旧证书过期**：老服务器宝塔的 Let's Encrypt 证书已过期且未续签，迁移时改用 acme.sh 重新签发（ZeroSSL）。

## 注意事项

- 修改 Nginx 配置时不要动 `/ws`、`/api/`、`/uploads/` 的 `location` 块，否则 App 接口/聊天会断。
- 冰激凌 App 接口路径均为 `/api/v1/` 开头，与博客路由不冲突。
- 旧服务器曾有一个 `icecream.conf`（绑定 IP 直连后端），迁移时未保留，如需 IP 直连后端可自行重建。
- 备案号仍绑定老服务器 IP，需尽快做「变更网站」更新到新 ECS（审核期间不影响网站访问）。
