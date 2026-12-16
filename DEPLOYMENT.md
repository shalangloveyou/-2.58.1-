# 咸鱼之王私服源码｜部署教程

本教程用于部署本仓库的非官方咸鱼之王私服服务端。请用新服务器、新域名、新数据库和测试账号；原站数据和支付不参与测试。本文中的 `game.example.com` 等均为占位符。部署软件、安装包和素材须有相应的使用及分发权限。

## 1. 买服务器和域名

| 场景 | 起步建议 |
| --- | --- |
| 自测、小范围内测 | x86-64，4–8 vCPU、16 GB 内存、100–200 GB SSD、10–20 Mbps 公网带宽 |
| 长期开服 | 优先独享 **Core i9-14900** 或同档高主频机器，**64 GB RAM、1 TB NVMe、50–100 Mbps 公网**起步；重视主机散热、稳定性和异地备份 |

这不是在线人数承诺。盐场、战斗计算和客户端首包下载要分别压测。2.0.19 APK 约 814.7 MiB，建议把下载和静态热更放在自己的对象存储/CDN，避免和登录、WebSocket 抢带宽。域名建议拆成 `game.example.com`（游戏/H5）、`assets.example.com`（可选静态资源）、`admin.example.com`（受限管理入口）。先配 DNS 后签证书；选机房时按玩家所在地和当地合规要求考虑域名接入与备案。

## 2. 装系统、宝塔和运行环境

1. 选择 **Ubuntu Server 24.04 LTS x86_64**。更新系统，用 SSH 密钥登录，创建独立运维账号；公网仅放行所需的 HTTP/HTTPS，SSH 和宝塔后台限制来源。MySQL、Redis、PHP-FPM、Logic/GM 等内部端口不对公网开放。
2. 宝塔不是必需。需要面板时，从 [宝塔官网](https://www.bt.cn/) 的 Linux 安装页复制当前 Ubuntu 对应的官方安装命令，核对来源后在新机执行。按安装提示登录，先更新面板、改强密码、配置管理 IP 白名单或 VPN，然后在软件商店安装 **Nginx、MySQL 8.0、PHP 8.3**；Redis 可用面板版或系统版。不要同时用两套服务监听或管理同一个端口、数据目录和 socket。
3. PHP-FPM 至少检查 `pdo_mysql`、`mysqli`、`mbstring`、`curl`、`openssl`、`fileinfo`，以及头像处理用到的 `gd`；按实际后台依赖再装 `redis`、`zip` 等。进入 PHP 后台目录，用同版本 PHP 执行 `composer check-platform-reqs`。安装 `rsync`、`unzip`、`python3`、`ca-certificates`、`curl`，重新编译用 **Go 1.24.13**，重新打包前端时按项目 lockfile 选择 Node/npm；战斗引擎按运行配置使用归档对应的 Node/脚本组合，不要随意升级替换。
4. 归档的 `templates/etc/systemd/` 是系统包布局参考，不是宝塔脚本。比如 MySQL 模板使用 `127.0.0.1:13306` 和 `/run/mysqld/mysqld.sock`，而 PHP-FPM、Nginx 也有固定二进制路径。用宝塔时，应把服务配置指向实际运行的数据库/Redis/FPM，复用已有服务；不用宝塔则按模板逐一配置独立服务。不要照抄样例中的路径、转发目标、证书或共享平台配置。

## 3. 解包、编译、建空库

在 Linux 暂存目录操作，**不能向 `/` 或运行中的站点直接解包**。如果拿到的是核验记录中提到的原版压缩包，其中有一个文件存在 CRC 错误，先按 [核验记录](RELEASE-AUDIT.md#修复暂存目录里的单个损坏文件) 恢复或重新拿完整包；校验通过前不要继续部署。下面是对修复后或重新导出的完整包执行的检查：

```bash
mkdir -p "$HOME/xianyu-stage"
unzip /path/to/verified-migration.zip -d "$HOME/xianyu-stage" &&
  ( cd "$HOME/xianyu-stage" && sha256sum -c --quiet SHA256SUMS )
```

1. 将 `rootfs/data/`、`rootfs/www/wwwroot/xianyu-admin/backend/` 部署到独立目录；模板用 `/data` 和 `/srv/xianyu-experience-10001/`，可以按模板建独立目录/挂载，也可以统一改所有绝对路径。先建 `runtime`、`uploads`、`avatars`、`logs` 等路径，分别授予服务用户所需权限，不能用 `chmod -R 777`。`unpublished/` 不启用。
2. 对全新 MySQL 8.0 实例，**先改 `database/empty-server.sql` 中的旧区服入口和平台种子，再导入**。SQL 涵盖 `xianyu_game` 和 `ayadmin`，包含跨库视图、函数、触发器。用有必要权限的初始化账号按文件顺序导入（如 `mysql --socket=/actual/mysql.sock -u <初始化用户> -p < database/empty-server.sql`，先换掉占位符）；随后为各组件新建最小权限运行账号。新建空 Redis 实例和新后台管理员，不导入老服 Redis、玩家数据或旧管理账号。
3. Logic 和 Gateway 必须在各自目录编译。下面示例针对已完成地址清理的副本；离线代理只用于归档的固定模块，缺失时查依赖，不要直接改 `go.mod` 掩盖问题。

```bash
STAGE="$HOME/xianyu-stage"
mkdir -p "$STAGE/local-build"
export GOOS=linux GOARCH=amd64 GOAMD64=v1 CGO_ENABLED=0 GOTOOLCHAIN=local GOWORK=off
export GOPROXY="file://$STAGE/active-source/go-proxy"
# 只在使用归档且已验证完整性、固定版本的离线代理时关闭远程模块校验。
export GOSUMDB=off
( cd "$STAGE/active-source/server" && go build -mod=readonly -trimpath -buildvcs=false -pgo=off -p=2 -o "$STAGE/local-build/logic-linux" ./cmd/logic )
( cd "$STAGE/gateway-source" && go build -mod=readonly -trimpath -buildvcs=false -pgo=off -p=2 -o "$STAGE/local-build/gateway-linux" ./cmd/gateway )
```

Switch / Battlefield 优先核对源码、配置和当前二进制版本是否对应。原包中的旧二进制不能靠改配置就保证零旧地址；有旧地址则回到对应源码重构，无法取得可重建源码或授权的组件不随公开版分发。

## 4. 更换所有指向旧服的 IP 和域名

**不要全局替换所有 IP。** 把旧服的公网 IP、域名、备用线路、Host/SNI、跳转和回调做成迁移清单，逐项决定改到新地址还是移除；保留有意使用的 `127.0.0.1`、`::1`、监听地址、私网及已确认的第三方服务。旧服地址只放在本地扫描清单，别把真实值提交到 GitHub。

| 位置 | 检查内容 |
| --- | --- |
| `templates/srv/…/config/`、`templates/etc/` | `game.env`、Gateway/Logic 配置、Nginx `server_name`/`proxy_pass`、证书、`login-manifest`、FPM、systemd 和 drop-in；跨服转发不能照搬 |
| `active-source/server/`、`gateway-source/` | Go 中写死的域名/URL；尤其核对头像、勋章及公开资源入口。尽量改为环境配置，改完分别重新编译 |
| `database/empty-server.sql` 和已导入库 | `game_servers`、区服记录、商务平台、回调和默认 URL；导入后再检查数据库实际生效值 |
| `rootfs/data/`、`rootfs/www/` | H5 静态包、登录/区服清单、热更对象、资源/CDN、后台、代理和补给站；修改生成源并重建输出，别只改一份入口 JS |
| 运行态及第三方 | Nginx 生效配置、进程环境、DNS、证书、CORS、WebSocket、OAuth/支付回调。外部共享平台不在包中，未接好前关闭相关入口；没有独立支付就不要保留旧支付地址 |

本地审阅可以在暂存目录运行 `rg --hidden --no-ignore -l -F -f /secure/old-public-endpoints.txt .`，只负责找文本；另查压缩附件、二进制可见字符串、URL 转义和运行时下发。更新资源后从解包根目录按清单运行 `python3 prepare-gzip.py` 生成所需静态压缩副本；同步重生 manifest 的 URL、路径、版本、大小、哈希以及确实启用了的签名；先上传资源对象再切清单。不要只改旧 gzip 或通过关闭校验来强行加载。

## 5. 启动和验收

1. 启动 MySQL 和 Redis，先用实际运行账号验证权限、socket/端口和空库；然后依模板 `After`/`Requires`、实际配置和日志启动 Switch、Logic、Battlefield、Gateway。启用服务前核对 `systemctl cat <服务名>` 的真实路径、用户、环境文件和 drop-in，再 `systemctl daemon-reload`、`systemctl start <服务名>` 并查 `journalctl -u <服务名> -n 100`。如果缺少自己的平台依赖，不宣称能完整独立登录或充值。
2. 启动 PHP-FPM、登录清单和 Nginx；先 `nginx -t`，确认 Nginx WebSocket 转发和 HTTPS 生效，再重载。按模板核对游戏/H5、`/h5-api/29999`、远程资源、热更、后台和补给站。后台单独限流、限源或放在 VPN 内。初期只开放测试账号；`XY_CLOSE_NEW_REGISTRATION=1` 关闭新注册/建角，开放前确认开关、邀请码和账号校验。
3. 先用 H5 验证注册、选服、建角、重新登录、战斗和存档。仅在自行提供安卓客户端时，再验收首装、冷启动、热更、切服和悬浮窗。检查登录响应、重定向、WebSocket、资源请求和断线回退，确保不联系任何旧服，验证备份可恢复。完成后才开放入口；支付、代理、跨服需要各自独立验收。

## 6. 可选：自建 Android 客户端（旧 APK 仅供参考）

安卓客户端不是服务端部署的前置条件，先用 H5 验收。旧 2.0.19 APK 是 **多区服编译产物**，不是 Android/Cocos 工程，不作为新服安装包。需要安卓端的话，请用自己的或有权使用的工程构建，接入自有服务器和热更地址，并用自己的包名和密钥签名。下列旧 APK 路径只供了解接入点和检查旧服地址，不是重打包教程。

- 核查 `assets/native-boot.js`、`native-login.js`、`native-login-noagreement.js`、`native-update.js`、`assets/floating-webview.js`、`assets/src/h5login.js`、`assets/realm-manifests/`、`remote-bundles.json` 和游戏 bundle；区服默认、下载、回退、登录、悬浮窗、外部浏览器都要检查。只开 10001 时，另行删除自有工程中的其他区服入口及回退线路，不将多个区服盲目转向同一服务。
- **已在 `classes2.dex` 查到旧域名**：只改 `assets` 不够。还要审阅 Android 启动逻辑、DEX 对应源码、原生库和 TLS 策略，将入口改成自有 HTTPS 域名并从源码重建；不要在 DEX/`.so` 上做任意字节替换，也不要关 TLS 或签名验证。`net::ERR_CERT_*` 应修正 DNS、证书、Host/SNI 或受信代理，不是关闭校验。
- 用生成工具同步重建 `native-boot-seed.json`、`native-builtin.json`、渠道/区服清单、`hotupdate-manifest.json` 和远端对象，保留工具规定的路径和压缩格式。APK 内容变化后旧签名即失效。独立分发建议使用自有 `applicationId` 和独立签名，防止覆盖旧客户端。使用 Gradle 的项目优先通过工程生成已签名的 release；未签名 APK 用 Android Build Tools 按 `zipalign` → `apksigner sign` → `apksigner verify --verbose --print-certs` 顺序处理。使用不同密钥不能覆盖同包名的旧安装；密钥不入库。
- 在干净的 ARM64 真机测试首次安装、不留旧缓存的启动、退后台恢复及热更后的二次启动。通过自有服务访问日志和授权设备的 DNS/连接观测确认实际目标；看到旧的主站/备用站/支付域名即不放行。未验收前不要把该 APK 当独立服客户端发布。