# DotaGridVoice 云端英雄资源包

DotaGridVoice（Mosaico 四宫格 Dota 1 语音应用）的单英雄资源包，按需下载、可单独删除，节省设备 NAND 空间。

- 索引：`index.json`（全部 110 个英雄，共 1841 条原声，36.1 MiB）
- 单英雄包：`packs/<英雄ID>.dgpack`，内含 180×180 头像 JPEG + 该英雄全部 IMA ADPCM 原声（裁剪首尾静音，超过 5 秒的长语音已剔除，同英雄重复语音只存一份）+ clip 表 + 中文名
- 内置默认四英雄：Opgh / Nfir / Nbbc / Hjai

## 下载地址

Gitee（主）：

```
https://gitee.com/zyqi_fly/mosaico-map-src/raw/main/dota_grid_voice/index.json
https://gitee.com/zyqi_fly/mosaico-map-src/raw/main/dota_grid_voice/packs/Opgh.dgpack
```

GitHub（备选）：

```
https://raw.githubusercontent.com/zyqifly/MosaicoMapSrc/main/dota_grid_voice/index.json
https://raw.githubusercontent.com/zyqifly/MosaicoMapSrc/main/dota_grid_voice/packs/Opgh.dgpack
```

## `.dgpack` 格式（小端）

64 字节头部：

| 偏移 | 类型 | 含义 |
|---:|---|---|
| 0 | char[4] | `DGPK` |
| 4 | u16 | 版本 = 1 |
| 6 | u16 | 头部长度 = 64 |
| 8 | char[8] | 英雄 ID（ASCII，`\0` 补齐） |
| 16 | u16 | clip 数量 |
| 18 | u16 | 头像宽 = 180 |
| 20 | u16 | 头像高 = 180 |
| 22 | u16 | flags = 0 |
| 24 | u32 | 头像 JPEG 偏移 |
| 28 | u32 | 头像 JPEG 字节数 |
| 32 | u32 | clip 表偏移（固定 64） |
| 36 | u32 | clip 表字节数（clip_count × 12） |
| 40 | u32 | ADPCM 音频区偏移 |
| 44 | u32 | ADPCM 音频区字节数 |
| 48 | u32 | 中文名 UTF-8 偏移 |
| 52 | u32 | 中文名 UTF-8 字节数 |
| 56 | u32 | 整包字节数 |
| 60 | u32 | 头部之后全部数据的 CRC32 |

clip 表每条 12 字节：`u32 offset`（相对文件起点）、`u32 bytes`、`u32 samples`。
每条 ADPCM 数据：`int16 pred, u8 step_index, u8 reserved, u32 sample_count` + 4-bit nibbles（低 nibble 在前）。

## 清理

设备端按英雄下载到 `/packs/<id>.dgpack`，删除单包或一键清空 `/packs/` 即可回收空间；内置四英雄不受影响。
