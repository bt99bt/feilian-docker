# 飞连 Docker + 本机 SOCKS5

在 Linux 容器中运行飞连客户端，将 VPN 线路通过本机 SOCKS5 提供给 Clash/Mihomo。镜像支持 `linux/arm64` 和 `linux/amd64`：Apple 芯片 Mac 使用 ARM64，x86 Windows Docker Desktop 使用 AMD64。宿主机无需安装飞连。

**验证状态：**2026-12-09 已在 Apple 芯片 Mac 的 Docker Desktop 上，从 ACR 匿名完整拉取并启动 `0.1.3`（ARM64）。保留原数据卷重建后无需重新扫码，VPN 自动恢复；通过 SOCKS5 访问 `odin.botaneeai.com`、`www.botaneeai.com` 均返回 HTTP 200，noVNC 页面与 WebSocket 通道正常。AMD64 已构建并完成基础检查，尚未在 Windows 上验证登录、TUN 和 VPN 链路。飞连官方未声明支持容器部署。

## 启动

先启动 Docker。Mac/Windows 使用 Docker Desktop，Windows 需切换到 **Linux containers** 模式。在本目录运行：

```sh
docker compose up -d
docker compose ps
docker compose exec -T feilian clash-config
```

Compose 默认从公开的阿里云 ACR 仓库拉取 `registry.cn-hangzhou.aliyuncs.com/misslle/misslle_public:latest`，无需登录，也不会在本地构建。建议在本地 `.env` 中固定已发布的版本，由自己决定何时升级：

```dotenv
FEILIAN_IMAGE=registry.cn-hangzhou.aliyuncs.com/misslle/misslle_public:0.1.3
```

也可填 `@sha256:...` 固定到 ACR 发布清单的摘要。`docker compose up -d` 每次都会检查并拉取所选镜像。已有 `.env` 中的 `FEILIAN_IMAGE` 会覆盖默认地址；需要使用 GHCR 时，将其改为 `ghcr.io/bt99bt/feilian-docker:0.1.3`。

容器启动日志会打印 Clash/Mihomo 配置；第三条命令可随时单独输出。SOCKS5 只监听宿主机 `127.0.0.1:1080`，仅支持 TCP CONNECT。

打开 [飞连操作页面](http://127.0.0.1:6080/vnc.html?autoconnect=1&resize=scale)，完成企业激活、扫码登录并连接 VPN。VPN 网卡及路由就绪后，SOCKS5 才会启动。从 `0.1.2` 起，前端登录数据、后端令牌和设备配置都保存在 Docker 卷中；普通重启或重建容器不会因文件丢失而要求重新登录。若企业服务端主动使会话过期，仍需重新登录。卷中含有登录凭据，不要分享或导出给他人。

## 配置 Clash/Mihomo

将以下节点、策略组和规则分别合并到现有配置的 `proxies`、`proxy-groups` 和 `rules` 列表，不要重复创建同名顶层字段。分流规则要放在 `MATCH` 等兜底规则之前：

```yaml
proxies:
  - name: FEILIAN
    type: socks5
    server: 127.0.0.1
    port: 1080
    udp: false

proxy-groups:
  - name: 飞连专用
    type: select
    proxies:
      - FEILIAN
      - DIRECT

rules:
  - DOMAIN-SUFFIX,botaneeai.com,飞连专用
```

Clash/Mihomo 保持**规则模式**，并在客户端启用 **TUN 模式**，让需要分流的应用流量进入规则处理。`飞连专用` 默认选择 `FEILIAN`；手动切到 `DIRECT` 时，这条规则不再走飞连 VPN。TUN 不会让此 SOCKS5 节点支持 UDP，飞连线路仍只转发 TCP。Clash/Mihomo 与 Docker 需运行在同一台机器上，节点中的 `127.0.0.1` 才能指向宿主机端口。

## 验证线路

Mac/Linux：

```sh
curl --socks5-hostname 127.0.0.1:1080 -I -L --max-time 15 https://odin.botaneeai.com/
curl --socks5-hostname 127.0.0.1:1080 -I -L --max-time 15 https://www.botaneeai.com/
```

Windows PowerShell：

```powershell
curl.exe --socks5-hostname 127.0.0.1:1080 -I -L --max-time 15 https://odin.botaneeai.com/
curl.exe --socks5-hostname 127.0.0.1:1080 -I -L --max-time 15 https://www.botaneeai.com/
```

`--socks5-hostname` 让代理端解析域名。连接正常时预期最终返回 HTTP 200。已发布的 `0.1.0` 镜像内置的 `clash-config` 仍只包含 `odin.botaneeai.com` 规则；使用该版本时，可按上节手动合并完整配置。访问网站请使用 `https://www.botaneeai.com/`，裸域名 `botaneeai.com` 当前没有 DNS 记录。其他企业域名需要自行添加 Clash 规则。

如果飞连容器把企业域名解析为 `198.18.x.x` 假 IP，SOCKS5 无法通过 VPN 连接该地址。从 `0.1.1` 起，镜像和 Compose 默认使用贝泰妮 VPN 的企业 DNS `10.12.41.241`，并且仅在 DNS 地址经 VPN 网卡可达时切换；VPN 断开后恢复原解析配置。其他企业或 DNS 地址变化时，在本地 `.env` 设置 `VPN_DNS_SERVER=实际企业内网 DNS 地址` 后重新创建容器。已发布的 `0.1.0` 镜像没有此修复。

## 分享给别人

当前 GHCR 和 ACR 都已发布 `0.1.3`，`latest` 指向此版本。分享本仓库链接即可；对方只需下载 `compose.yaml`，运行 `docker compose up -d` 即可从 ACR 拉取镜像，最后打开飞连操作页面完成自己的企业激活和扫码登录。Docker 的 Linux 环境必须提供 `/dev/net/tun`。登录数据保存在对方自己的 Docker 卷中，不在镜像或 Compose 文件里。

## 排查与停止

```sh
docker compose ps
docker compose logs --tail=100 feilian
docker compose exec -T feilian ip -br addr
docker compose down
```

`docker compose down` 保留登录数据卷；`docker compose down -v` 会删除该卷。已登录的 `0.1.1` 容器升级到 `0.1.2` 时，旧版存放在容器写入层的后端状态无法自动迁入卷，可能需要最后重新登录一次；以后重建会保留状态。若容器没有 `/dev/net/tun` 或权限不足，Docker 的 Linux 环境无法提供 VPN 所需 TUN 设备。若自动识别 VPN 网卡出错，可在本地 `.env` 中设置 `VPN_INTERFACE=实际网卡名`，再重建容器；不要设为 `eth0`。端口只绑定本机回环地址，其他设备无法直接使用。

## 镜像发布

[Container 工作流](.github/workflows/container.yml) 在 PR、`main` 推送和手动运行时检查脚本语法并构建 `linux/amd64`、`linux/arm64`，不推送镜像。只有推送 `vMAJOR.MINOR.PATCH` 标签时才发布：共用同一个 builder 和构建缓存，分别导出到 GHCR 和 ACR。当前仓库公开，使用标准 GitHub 托管 runner 免费，不占私有仓库的构建分钟额度。

发布目标为 `ghcr.io/bt99bt/feilian-docker` 和 `registry.cn-hangzhou.aliyuncs.com/misslle/misslle_public`。维护者需在 GitHub 仓库的 **Settings → Secrets and variables → Actions → Secrets** 配置 `ACR_USERNAME`、`ACR_PASSWORD`，分别填写 ACR 访问凭证页面提供的登录用户名和固定密码；GHCR 继续使用仓库自带的 `GITHUB_TOKEN`。ACR 只负责存储和分发，关闭 ACR 的「代码变更自动构建镜像」，避免另一套构建规则覆盖发布标签。仓库如需免登录分享，应在 ACR 控制台设为公开。

构建时从飞连官网下载 Linux v3.2.16 安装包并校验 SHA-256；仓库不包含飞连安装包、已构建镜像或登录状态。两个镜像仓库都生成 `MAJOR.MINOR.PATCH`、`sha-<短提交号>` 和 `latest` 标签。GHCR 保留 SBOM、构建来源信息；为兼容当前 ACR，ACR 导出关闭证明附件，并复用前一步的构建缓存。两边的索引摘要可能不同，各架构镜像摘要必须相同；固定摘要时使用所选仓库自己的索引摘要。

发布完成后逐个验证两个仓库的所有标签，确保索引摘要与各自导出结果一致、发布清单包含两个架构，并且两边各架构镜像摘要相同。凭据缺失、任一仓库推送或验证失败都会使发布失败。跨仓库推送无法保证原子性，失败时应先检查两个仓库的标签状态，再重跑失败的发布任务。镜像版本表示本仓库的封装版本，飞连客户端版本见 Dockerfile；二者独立更新。

首次向 ACR 上传约 1.2 GiB 的双架构镜像层时，曾遇到长时间阻塞和 HTTP/2 协议错误。发布 builder 使用 HTTP/1.1 传输，ACR 推送步骤设置 20 分钟超时，后续发布复用仓库中已有的镜像层。公开仓库的标准 GitHub runner 虽然免费，境外到 ACR 的传输仍可能成为瓶颈；频繁发布大镜像时，应评估国内构建节点。

后续发布示例：先把变更合入 `main` 并确认 Container 检查通过，再在该提交上执行：

```sh
git tag v0.1.4
git push origin v0.1.4
gh run list --workflow container.yml --limit 5
docker buildx imagetools inspect ghcr.io/bt99bt/feilian-docker:0.1.4
docker buildx imagetools inspect registry.cn-hangzhou.aliyuncs.com/misslle/misslle_public:0.1.4
```

后续发布递增本仓库版本号，不要将新内容重新推送到已有版本标签。旧版本不会自动补传到 ACR，首次使用 ACR 前先确认对应镜像已经发布。镜像更新后，使用方运行 `docker compose up -d` 才会拉取并重建容器。
