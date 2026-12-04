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

## 3. 许可证说明

涉及文件：`LICENSE`

- 在原 MIT 许可证中补充声明：本副本包含 `README.PERSONAL_UPDATE.md` 记录的个人改动，这些改动同样按 MIT 许可证授权。
- 原版权声明 `Copyright (c) 2026 Nyankomint` 保持不变。

---

## 4. 改动文件清单

- `config.json`
- `index.html`
- `src/main.js`
- `LICENSE`
- `README.PERSONAL_UPDATE.md`（本文件）



mail:cloud9asd@163.com
q:2194751359(推荐，不常看邮箱)
