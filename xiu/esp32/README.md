# 大梦西游 · 资源包（ESP32）

板子按清单增量下载：只下缺的包、只下版本变了的包。

| 文件 | 说明 |
|---|---|
| `xiu_packs.txt` | 清单：每个包的 name / ver / size / sha256 / 4KB 块数 |
| `<包名>.pack` | 资源包体（XIUP v1，板子合并成 `/xiu_res` 只读文件系统） |
| `<包名>.crc` | 每 4KB 一个 CRC32（小端 uint32 数组），板子边收边校验 |

## 下载地址（三源，主用 jsDelivr CDN）

- 主：`https://cdn.jsdelivr.net/gh/zyqifly/MosaicoMapSrc@main/xiu/esp32/xiu_packs.txt`（支持 Range/206）
- 备：`https://raw.githubusercontent.com/zyqifly/MosaicoMapSrc/main/xiu/esp32/xiu_packs.txt`（支持 Range，国内可能慢）
- 兜底：`https://gitee.com/zyqi_fly/mosaico-map-src/raw/main/xiu/esp32/xiu_packs.txt`（不支持 Range，仅整包下载）

清单里的 `url=` 是相对路径，解析基准就是清单所在目录，换源不用改包。

## 包划分（ESP32，共 63.4 MB）

| 包 | 体积 | 内容 |
|---|---|---|
| base | 3.82 MB | Lua + 字库 + UI 图（必需） |
| scenes | 29.67 MB | 背景/场景图 |
| maps | 10.38 MB | 地图底图 |
| players | 5.86 MB | 人物战斗帧 |
| beasts | 3.96 MB | 神兽 |
| enemies | 3.51 MB | 怪物 |
| items | 3.11 MB | 物品图标 |
| fx | 1.11 MB | 特效 |
| pets | 1.04 MB | 宝宝 |
| misc | 0.66 MB | 兜底 |
| avatars | 0.32 MB | 头像 |

## 更新流程

1. 改 Lua/资源 → `py tools/make_res.py`（重出引导包）
2. `py tools/make_res_packs.py --only esp32`（重出分包 + 清单，包版本=内容哈希）
3. 把 `build/dist/packs/esp32/` 覆盖到本目录，commit & push
4. 板子开机拉清单：**没变的包 ver 一致 → 一个字节都不下**；变了的只下那一包
