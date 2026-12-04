# 个人改动记录 / Personal Update Log

日期：2026-12-04  
项目：`world-execute-me-lyric-mv`

本文件只记录**相对于原版项目的大改动**。
如果原作者能够看到，并且认定侵权，请联系删除(最末尾)

---

## 1. 自动播放开关

涉及文件：`config.json`、`src/main.js`

- 在 `config.json` 最前端新增顶层项 `autoPlay: true`。
- `src/main.js` 在预览加载完成后，按该值决定是否自动调用 `play()`。
- 浏览器若阻止带声音的自动播放，画面仍按原有静音回退机制继续；按空格或点击 play 后恢复声音。
- 把 `autoPlay` 改为 `false` 即关闭自动播放。

## 2. 默认音量与音量控制

涉及文件：`config.json`、`index.html`、`src/main.js`

- 在 `config.json` 最前端新增顶层项 `volume: 0.25`，默认音量 25%。
- 在 play 按钮右侧新增音量控件：`vol` 标签 + 滑杆 + 百分比数字，样式沿用原页面的深色底、蓝色 accent 和等宽字体。
- 音量初值改为读取 `cfg.volume`；滑杆拖动与键盘控制都同步更新显示和 `audio.volume`。
- 新增快捷键：
  - `↑` / `↓`：音量 ±5%
  - `m`：静音 / 恢复（恢复到静音前的音量）
- 原有快捷键保持不变：`space` 播放/暂停、`←/→` ±1 秒、`shift+←/→` ±5 秒、`,` / `.` ±1 帧。
- 页面底部帮助文字同步更新。

## 3. WebCodecs 导出路径（`export:4K`）

涉及文件：`package.json`、`export/export.mjs`、`export/wsframes.mjs`、`src/main.js`

- `package.json` 新增 `export:4K`（大写 K），命令为 `npm run export:4K`。
- 浏览器侧新增 `?mode=webcodecs` 分支：用 `VideoEncoder` 直接把 canvas 编码成 H.264（Annex B，默认码率约 70 Mbps），不再逐帧 `readPixels` 出原始 RGBA。
- Node 侧新增 `chunkSocketHandler`，接收可变大小的 H.264 chunk；WebSocket 仍是逐消息 ACK。
- ffmpeg 侧用 `-f h264 -i pipe:0 -c:v copy` 直接封装，不再重新编码；音频照常从 WAV 混入。
- 修复过一次 `EncodedVideoChunk.close()` 的误用：`EncodedVideoChunk` 没有 `close()`，只有 `VideoFrame` 有；现在 chunk 通过 `copyTo()` 取出后直接发送。
- 修复 WebCodecs 封装时 `-shortest` 导致音频流被丢弃的问题：改用显式 `-t` 控制输出时长，音频正常混入。

### 两个导出指令对比

| 项目 | `export:4k`（原始路径，小写 k） | `export:4K`（WebCodecs，大写 K） |
| --- | --- | --- |
| 数据来源 | WebGL `readPixels` → 原始 RGBA | `VideoEncoder` 编码 canvas → H.264 Annex B |
| 每帧传输量 | 约 31.6 MiB | 约 0.15 MiB（70 Mbps ÷ 60 fps） |
| 全片传输总量 | 约 400 GiB | 约 1.9 GiB |
| ffmpeg 工作 | 解码 rawvideo + 编码（x264 / AMF / NVENC） | `-c:v copy`，只封装 |
| 画质控制 | CRF / CQ 参数 | 固定码率约 70 Mbps |
| 实测速度 | 约 3 fps，13017 帧 ETA 约 1 小时 | 约 32.2 fps，全片约 6.7 分钟（10800/13017 时 ETA 69 s） |
| CPU / GPU 表现 | 占用低，瓶颈在帧搬运 | 编码在浏览器内完成，瓶颈预计在渲染/编码本身 |
| 输出路径 | `out/world_execute_me_4k60.mp4` | 同路径，会覆盖前一个结果 |

实测结论：WebCodecs 路径约比原始路径快一个数量级（32.2 fps vs 3.0 fps），把 4K 全片导出从约 1 小时压到约 7 分钟。代价是画质由约 70 Mbps 固定码率决定，不再能按 CRF 调节。

## 4. 许可证说明

涉及文件：`LICENSE`

- 在原 MIT 许可证中补充声明：本副本包含 `README.md` 记录的个人改动，这些改动同样按 MIT 许可证授权。
- 原版权声明 `Copyright (c) 2026 Nyankomint` 保持不变。

---

## 5. 改动文件清单

- `config.json`
- `index.html`
- `package.json`
- `src/main.js`
- `export/export.mjs`
- `export/wsframes.mjs`
- `LICENSE`
- `README.md`（本文件）



mail:cloud9asd@163.com
q:2194751359(推荐，不常看邮箱)