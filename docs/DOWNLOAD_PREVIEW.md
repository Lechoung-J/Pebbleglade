# macOS 预览版 · 0.1.0-preview.12

[下载 Apple Silicon DMG](https://github.com/Lechoung-J/Pebbleglade/releases/download/v0.1.0-preview.12/Pebbleglade-0.1.0-preview.12-arm64.dmg) · [下载 ZIP](https://github.com/Lechoung-J/Pebbleglade/releases/download/v0.1.0-preview.12/Pebbleglade-0.1.0-preview.12-arm64.zip) · [查看 Release](https://github.com/Lechoung-J/Pebbleglade/releases/tag/v0.1.0-preview.12)

## 当前范围

- 适用机型：Apple Silicon Mac（M 系列），macOS 12 或更新版本。
- 产品定位：免费使用的闭源桌面预览。
- 新画布文件：`.pebb`。
- 旧文件：可打开 `.kanvaz` 并另存副本。
- 连接方式：应用内生成指令，交给本地 MCP Harness 配置。

Intel Mac、Windows 和 Linux 版本暂未发布。

## 安装

1. 保存并退出正在使用的旧版。
2. 下载并打开 DMG。
3. 将 Pebbleglade 拖到 Applications。
4. 从 Applications 启动。

也可解压 ZIP，将其中的应用放入 Applications。
DMG 与 ZIP 包含同一版本，通常选一种安装方式即可。

本版沿用 Developer ID 签名。
应用与 DMG 均已通过 Apple 公证并附加票据。
Apple 公证不等同于 App Store 审核。

新 Mac 可直接下载安装，无需安装证书或关闭 Gatekeeper。
首次打开时，macOS 仍可能询问是否打开从互联网下载的应用。
确认应用名称和来源后，按系统提示打开即可。
跨机首次安装体验仍待新 Mac 实测。

## 画布操作

- 触控板两指滑动可横向、纵向平移，无需按键。
- 捏合用于缩放，普通鼠标滚轮围绕指针缩放。
- 中键拖动继续用于平移，框选与素材拖动保留。
- 长文本、Markdown 预览和设置面板保留自身滚动。
- 大范围布局可继续缩小；右下导航只保留素材分布和视口框。
- 点击或拖动导航框可定位。画布移出视野时，点击右下角适配图标或按 F 找回全部素材。
- 视频导入和重开画布时默认静音，需用静音按钮或音量条手动开声。
- 视频名称与图片一样，仅单选时显示，取消或多选后隐藏。

若输入识别不确定，画布会回退到鼠标缩放行为。
若睡眠唤醒后手势异常，可保存后重开应用再试。
本版已完成自动化成品验收，真人捏合、惯性和睡眠唤醒体验仍待反馈。

## Agent 与备注

在「连接 Agent」中选择 Harness，复制指令到对应聊天窗口。
接入完成后，应用显示真实连接状态。
内置运行文件，不要求另装 Node。

图片和分组备注直接显示在画布上，可编辑、拖动和调整宽高。
空白处右键可添加独立文本框，再选择关联为图片或分组备注。
Agent 可通过 MCP 读写同一份备注。

## 文件与数据

旧 `.kanvaz` 首次保存时需另存为 `.pebb`。
Preview 12 可打开旧 v2 `.pebb` 和旧 JSON 画布；新保存的 `.pebb` 为 v3 原始资产格式，支持 GB 级大画布与内容去重，旧版 Preview 11 会拒绝打开 v3 文件。
可通过「文件 → Import / Merge Boards…」合并多张画布，通过「编辑 → Find Duplicate Images…」对比并可撤销地精简重复图片摆放。
重要画布请保留自己的备份。
应用数据和最近列表保存在本机，使用独立的 Pebbleglade 数据目录。

## 更新

Preview 3–6 用户需手动覆盖安装本版一次。
Preview 7 起使用 Developer ID 证书。
Preview 3–6 的旧更新器会拒绝跨证书更新。
Preview 7 及后续版本沿用同一签名身份。
同证书更新仍受网络和系统环境影响，可手动安装本版。

保存并退出旧应用，把本版拖入 Applications 并选择替换即可。
不用卸载，也不用删除画布、设置或本地数据。
重要画布请先备份。
跨机和不同系统的升级体验仍待验证。

Release 同时附带更新 ZIP、blockmap、通道清单和 SHA-256 校验和。
这些是下载和更新所需资料，日常安装只需 DMG 或 ZIP。
