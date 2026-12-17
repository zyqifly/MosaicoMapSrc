# MosaicoMapSrc — 离线地形底图资源库

Mosaico 户外轨迹板（ESP32-S3 / 480×480）的**等高线底图**资源库，公开托管、与应用解耦：只放地图数据，设备联网后按 URL 直接拉取，不依赖天地图 Key。

- 区域：周至 — 蓝田 秦岭北麓（107.95–109.50°E，33.72–34.16°N，约 143 × 49 km）
- 数据：Copernicus DEM GLO-30 本地计算，等高线 + 山体阴影 + 高程色阶
- 纯地形：无水系、无地名、无路网

## 目录

| 路径 | 内容 | 体积 |
|---|---|---|
| `maps/compact/` | 上板用的单文件打包版：`map.pak` 18.7 MB + `index.bin` + `meta.bin` + `meta.json` | 18.9 MB |
| `maps/hd/` | 高清散瓦片：z14/z15，2× 超采样 + 32 色抗锯齿，按需逐块取 | 80.5 MB |
| `dota_grid_voice/` | DotaGridVoice 单英雄资源包：110 个 `.dgpack`（头像+ADPCM 原声）+ `index.json` | 49.4 MB |

瓦片为标准 XYZ：`{z}/{x}/{y}.png`，z14 概览（约 2 km/块，1800 块），z15 主视图（约 1 km/块，6958 块）。

`meta.json`：

```json
{"format":"EWMA","ver":1,"zoom":15,"x0":26209,"y0":13072,"radius":142,"lat":33.94,"lon":108.725}
```

## 下载地址（每个文件独立，互不牵连）

整包（推荐，一次请求拿齐四件，写 NAND）：

```
https://raw.githubusercontent.com/zyqifly/MosaicoMapSrc/main/maps/compact/map.pak
https://raw.githubusercontent.com/zyqifly/MosaicoMapSrc/main/maps/compact/index.bin
https://raw.githubusercontent.com/zyqifly/MosaicoMapSrc/main/maps/compact/meta.bin
https://raw.githubusercontent.com/zyqifly/MosaicoMapSrc/main/maps/compact/meta.json
```

单块瓦片（省流量、边走边下）：

```
https://raw.githubusercontent.com/zyqifly/MosaicoMapSrc/main/maps/hd/15/{x}/{y}.png
https://raw.githubusercontent.com/zyqifly/MosaicoMapSrc/main/maps/hd/14/{x}/{y}.png
```

> 设备端只用上面两类 raw 单文件地址。仓库打包 zip（`/archive/refs/heads/main.zip`）会把整库 99 MB 全下来，不要用。

`map.pak` 与 `index.bin` 必须配套；`meta.bin`/`meta.json` 决定块坐标原点（x0=26209, y0=13072, zoom=15, radius=142）。

## Gitee 分片下载（绕开大文件 403）

Gitee raw 对匿名下载的大文件返回 403（实测 19.6 MB 的 `map.pak` 被拦，140 KB 的 `index.bin` 正常）。所以 `maps/compact/parts/` 里放了 `map.pak` 的 2 MiB 切片，每片都能直接取：

```
https://gitee.com/zyqi_fly/mosaico-map-src/raw/main/maps/compact/parts/map.pak.part00 … part09
https://gitee.com/zyqi_fly/mosaico-map-src/raw/main/maps/compact/parts/manifest.json
```

`manifest.json` 给出总长度 19,646,597、SHA-256 `1c5724a4…fd117c`、每片字节数和 `index.bin` 的校验值。板子按 `part00…part09` 顺序拼接后必须核 SHA-256，通过就等价于整包 `map.pak`。

## DotaGridVoice 英雄资源

目录 `dota_grid_voice/`，按英雄单独下载，删除即回收空间：

```
https://gitee.com/zyqi_fly/mosaico-map-src/raw/main/dota_grid_voice/index.json
https://gitee.com/zyqi_fly/mosaico-map-src/raw/main/dota_grid_voice/packs/<英雄ID>.dgpack
```

GitHub 备选前缀：`https://raw.githubusercontent.com/zyqifly/MosaicoMapSrc/main/dota_grid_voice/`

## 镜像

Gitee 同步仓：`https://gitee.com/zyqi_fly/mosaico-map-src`

## 局限

30 m 格网能表达山脊沟谷，表达不了 5 m 级冲沟；高清档观感更顺但 80.5 MB 对 NAND 压力大，默认只作按需取块源。
