# 咸鱼之王私服源码｜发布说明与文件校验

本项目提供非官方私服服务端源码及部署参考，不是官方源码、完整客户端工程或一键开服包。原服务器已停止运营。

## 文件范围及验证状态

| 内容 | 说明 |
| --- | --- |
| `active-source/server/`、`gateway-source/` | 核心游戏逻辑与网关的独立 Go 构建目录。已核对原包内两份二进制与 `baseline.json` 一致，未完成独立复编。 |
| `auxiliary-source/` | Switch／Battlefield 参考源码，未验证与附带的二进制完全对应。 |
| `rootfs/`、`web-source/`、`build-source/` | 后台、H5、热更制品和前端构建参考，不保证可从现有工程还原全部线上制品。 |
| `templates/`、`database/` | 服务模板和空库 SQL；先更换旧入口、回调和平台配置，再在新环境使用。 |

未完成新机建库、登录、战斗的端到端验收。外部共享平台、支付、证书需自行配置或停用。旧 Android 2.0.19 APK 是 ARM64 多区服制品，不是客户端源码，且保留旧服务器入口；仅供参考，未做独立服安装和登录测试。

## 修复暂存目录里的单个损坏文件

若使用的是此前核验过的原版归档，`rootfs/data/data/webstatic/data1/46d7afdc24/level.json` 有 CRC 和 SHA-256 错误。该文件属于运行资源；只阅读 Go 源码不受影响。优先换用已校验的归档。如果只能用原包，请解到独立目录，确认只有上述一条解包错误，再从解包根目录按下面的命令恢复。不要在运行中的服务器目录操作。

```bash
src='rootfs/data/data/webstatic/data1/46d7afdc24_toys/level.json'
dst='rootfs/data/data/webstatic/data1/46d7afdc24/level.json'
want='323a6b187ee438e1b72af67378abb98362f836064dc834a2f363f65076a04772'
printf '%s  %s
' "$want" "$src" | sha256sum -c - &&
  cp -- "$src" "$dst" &&
  sha256sum -c --quiet SHA256SUMS
```

不要用 `data/46d7afdc24/level.json` 这个同名文件替代，两者内容不同。如果你整理了一个新压缩包，请重新生成并公布该版本的校验值。

## 发布前检查

优先提交可公开的核心源码、说明和脱敏配置示例。已知旧地址出现在 Go 源码、配置模板、SQL 和运行资源中；停服不代表这些文件无需检查。另查凭据、玩家数据、支付配置及第三方授权。需要发布压缩包时，先验证归档完整性，再作为 GitHub Release 附件发布。
