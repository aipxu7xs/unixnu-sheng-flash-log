# dnuya #8（early-done 修正版）A/B 分析 — 2026-11-26 晚场

构建：run 45636652161（main @c037347e），cmdline 带 dpu-early-done=1（修正名、无 sheng- 前缀）。
会话：show Hello（data-reset=2），logo 约 21:31，header uptime_s=881，diag 导出 600s 准时触发（rings 头注 diag_export_at=600s now=601s），slots 438 rounds、write_errors=0。日志：~/workspace/unixnu-prep/logs-20261126-no8/（tail sha256 10edf572…、diag 3cc38460…；diag_bytes=132,423,724，DP 按头现算 32,331 块整段拉全）。

## Q1 第一道门：early-done 是否生效 —— 通过，且是全量生效（本项目首次）

内核自报 boot-args 含 dpu-early-done=1。S 环 51,905 事件、9,064 个交换，显示头注 direct 9064 / gpu 0 / cpu 0（适用面 100%）。三口径：

| 口径 | dnuya #8 本轮 | dnuya4 重跑轮（对照） |
| --- | --- | --- |
| 原始事件流：每次 flip 后第一个 5/6 事件 | **6（retire）9,062 / 9,062，无一例外** | 5（latch）6,719 / 6,719 |
| 孤儿检查：note(6) 前 1 ms 内无 note(5) | **8,447 / 9,064** | 0 / 6,719 |
| 按交换分组（5、6 齐全 7,760 组） | 6 先于 5 共 6,430 组，领先中位 **4.13 ms**（p95 8.16） | 6 先于 5 为 0 |

分组口径里 1,330 组「5 先」系分组伪影：相邻交换的 latch 迟到落入下一组（flip→latch 中位 3.54 ms、爆发段 inter-validate 可短于此）；不依赖分组的两口径一致全量翻转，以其为准。
机制核对：flip→latch 中位 3.54 ms（与基线 3.52–3.56 同，机制未动）；validate→retire 中位 6.21 ms ≈ validate→flip 6.20 ms——退休已贴在 flip 时刻，latch 段（≈3.5 ms）按设计被旁路。本轮 validate→flip 中位高于基线（3.7–3.8）系会话构成（首启风暴 + 向导 + 设置），非补丁回归。

## Q2 疗效：肉眼判负

机主在场实测： 「开始使用」起闪烁；设置页白屏（内容层不呈）→ 内容迟到且颜色发淡发灰 → 闪烁 + 卡屏。开关全量生效之下，闪屏一点没让。向导背景层发黑（桌面壁纸正常，仅向导）；小组件仨坏（天气蓝板/空白块/黑底绿弧）；Wi-Fi 为历轮最佳（向导连上、进桌面直接有网，手动网关未用）；App Store 提示没网（服务层，与网络无关）。

## 判决

**early-done 生效，但不是闪屏的解 —— B1 线就此结案。** latch 段从来不是闪的成因；闪的主体仍是 backboardd 串行生产环 + 翻页不对齐面板 vsync（本轮 vsync 仍 sent=0 / arms=0）。dnuya4 两轮的「未生效」结论由本轮反证闭环：当时病根就是参数名 sheng- 前缀，修正名一次全通。
后续按既定链：wangcoderx v4（引导链对照）→ PixelOS → persist。
