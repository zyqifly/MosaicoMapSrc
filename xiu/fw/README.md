# 大梦西游 · 固件通道（esp32）

远程刷机用。板端启动后连上 WiFi，会去 `version.json` 比版本号，和固件里 `XIU_FW_VER` 不一致就自动下载
`xiu.bin` 写进另一个 OTA 分区、校验 sha256、切启动分区并重启；失败会自动回滚，连续 3 次失败会关掉自升级。

## 地址

| 通道 | 地址 |
|---|---|
| 主（jsDelivr，支持 Range，国内快） | `https://cdn.jsdelivr.net/gh/zyqifly/MosaicoMapSrc@main/xiu/fw` |
| 备（GitHub raw） | `https://raw.githubusercontent.com/zyqifly/MosaicoMapSrc/main/xiu/fw` |
| 源仓库（同一份内容） | `https://github.com/zyqifly/DotaGridVoice/tree/main/xiu/fw` |

## 文件

- `xiu.bin` — 应用固件（A/B 分区，OTA 直接刷这一份）
- `version.json` — `{channel, game, version, file, size, sha256}`，板端只认 `version` 和 `sha256`

## 发版

```powershell
# 1. 改版本号（必须改，否则板子不认）
#    E:\FRANK_GITHUB\XiU\esp32\main\fw_version.h  → XIU_FW_VER "yyyyMMdd-HHmm"
# 2. 编译
#    idf.py build
# 3. 一键发布（写 version.json + 推 GitHub/Gitee + 刷 CDN 缓存）
pwsh -File E:\FRANK_GITHUB\XiU\tools\publish_fw.ps1
```

## 板端命令（USB 串口）

| 命令 | 作用 |
|---|---|
| `XOTA VER` | 看当前版本、通道地址、自升级开关 |
| `XOTACHECK` | 立刻比版本并升级（需已连 WiFi） |
| `XOTAURL <地址>` | 换固件通道基地址（存 NVS） |
| `XOTA AUTO 0/1` | 关/开开机自升级 |
| `XOTA RESET-OTA` | 清 otadata，回到 ota_0 启动（自救） |
