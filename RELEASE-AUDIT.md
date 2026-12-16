# 153 迁移包与 Android 2.0.19 核验记录

仅作本地文件核验；没有连接或修改现网、没有改写原 ZIP/APK，也没有发布到 GitHub。

## 153 迁移 ZIP

- 包内标记为 **153 / 10001，2026-12-16，`153-open-v2`**。有 Go Logic、独立 Gateway 构建输入、离线 Go 模块代理、Switch / Battlefield 参考源码、PHP 后台、前端参考工程、H5 和热更资源、服务模板，以及 `xianyu_game` / `ayadmin` 空库 SQL。包内 Logic、Gateway 二进制 SHA-256 与 `baseline.json` 一致；这只是制品核对，不是复编结论。
- 全量读取：共 130,264 个条目，**130,263 个通过 CRC**；能读出的 `SHA256SUMS` 条目均匹配。失败文件是 `rootfs/data/data/webstatic/data1/46d7afdc24/level.json`，CRC 和原 SHA-256 均不符。已在同包找到 4 份内容与原 SHA-256 一致的副本，可无损恢复。
- 本次复编未完成：本机 Go 1.22.2，而模块最低 Go 1.23.4；获取归档指定的 Go 1.24.13 超时。未验证全新服务器建库、登录和战斗端到端流程。Switch / Battlefield 与归档运行文件是否完全对应也未确认。
- **不是全端源码**：没有完整 Cocos 编辑器项目、可重建该 APK 的 Android/Gradle 工程或签名；外部共享平台、支付和证书不在包内。已部署前端和线上补丁不保证可从现有前端工程一键复原。
- `clean` 在这里意指空服迁移，不等于公开发行。静态扫描在模板、Go 源码、空库 SQL、H5/前端及部署资源内发现旧服地址；并非全量秘密或资产权属审计。未发布候选、编译器/依赖副本、旧二进制和生产部署实例默认不进入公开仓库。

### 修复暂存目录里的单个损坏文件

建议优先取得重导的完整包。如果只能用当前归档，解到独立暂存目录（`unzip` 会报告上述一条 CRC 错误）。**只在确认没有其他解包错误时**，从解包根目录执行：

```bash
src='rootfs/data/data/webstatic/data1/46d7afdc24_toys/level.json'
dst='rootfs/data/data/webstatic/data1/46d7afdc24/level.json'
want='323a6b187ee438e1b72af67378abb98362f836064dc834a2f363f65076a04772'
printf '%s  %s\n' "$want" "$src" | sha256sum -c - &&
  cp -- "$src" "$dst" &&
  sha256sum -c --quiet SHA256SUMS
```

这只是用已确认同 SHA-256 的副本恢复原文件，不是用近似版本替换；同名的 `data/46d7afdc24/level.json` 并不相同。整包通过校验后再做脱敏或打包，不要跳过 CRC、改过后冒用原版 SHA-256，或在现网目录修复。

## 咸鱼荣耀 Android 2.0.19

| 项目 | 结果 |
| --- | --- |
| APK | 854,258,833 字节（约 814.7 MiB），63,119 个 ZIP 条目全部通过 CRC |
| Manifest | `com.mao.xyzw.nativeclient`，`versionName=2.0.19`，`versionCode=219`，min SDK 21，target SDK 34 |
| 原生 ABI | 仅发现 `arm64-v8a/libcocos2djs.so`；不宣称支持 32 位或 x86 模拟器 |
| 区服 | 内置 `10001`、`10002`、`10003` 区服清单，不是 153 专用包 |
| 签名 | 存在 `META-INF` 旧式签名条目及 APK Signing Block；未用 `apksigner` 做密码学验签，未做真机安装、登录或热更测试 |
| 旧地址 | 已在原生启动/登录/更新脚本、悬浮窗、H5 登录和 `classes2.dex` 发现旧入口；不能简单改一个 IP 就当独立客户端 |

## 公开前检查

按白名单建一个新的 Git 仓库，只放确认有授权的源码、脱敏配置、文档和必要的初始化数据。重新检查历史、SECRETS、数据库种子、构建输出和地址，不要 `git add .` 把工作区的 ZIP、APK、`.backup` 一起提交。GitHub 普通 Git 仓库不接受超过 100 MiB 的单文件；有权分发且通过验收的二进制可另发 Release 或对象存储。