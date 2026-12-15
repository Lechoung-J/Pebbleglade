# 0.1.0-preview.11

[下载与安装](DOWNLOAD_PREVIEW.md) · [GitHub Release](https://github.com/Lechoung-J/Pebbleglade/releases/tag/v0.1.0-preview.11)

本版让大画布更容易定位，并避免打开多个视频时同时出声。

## 本版调整

- 右下缩略导航精简为无文字画布框，保留点击与拖动定位。
- 右下适配图标可一键找回移出视野的素材，作用与 F 快捷键相同。
- 大范围布局可继续缩小并适配全部，不再卡在 8%。
- 视频导入和重开画布时默认静音；需手动操作才开启当前视频声音。
- 视频名称仅在单选时显示，与图片保持一致，画面不再为常驻标签留空。
- 修复时间观测变化后双指平移持续退回缩放的问题。

## 验证状态与已知范围

App 与 DMG 使用既有 Developer ID 签名，分别公证并附加票据。
新签名成品已完成隔离运行、视频重开、导航找回、输入及保存检查。
更新附件、服务端摘要和匿名下载按发行流程核对。

源时间真正失配或极近输入歧义时，仍可能回退到鼠标缩放。
真人触控板手感、惯性和睡眠唤醒后的表现仍待反馈。
自动化验收不代表所有系统的首次下载或自动安装已实测。
GB 级素材加载上限未在本版改造。

适用于 Apple Silicon Mac，macOS 12 或更新版本。
Preview 7 及后续版本沿用同一 Developer ID 身份。

---

## 0.1.0-preview.9（历史版本）

[下载与安装](DOWNLOAD_PREVIEW.md) · [GitHub Release](https://github.com/Lechoung-J/Pebbleglade/releases/tag/v0.1.0-preview.9)

本版改善触控板平移，并修正混合输入识别。

## 本版调整

- 触控板两指滑动可横向、纵向平移画布，无需按键。
- 修复遗留滚动输入可能将鼠标缩放误识别为平移的问题。
- 保留捏合缩放、鼠标指针缩放、中键平移及对象拖动。
- 文本、Markdown 预览和面板保留原生滚动。

## 验证状态与已知范围

App 与 DMG 均使用 Developer ID 签名，已公证并附加票据。
签名成品已完成隔离运行、输入回归、保存和 MCP 检查。
最终 ZIP、DMG、更新清单及下载摘要已核对。

极近的混合输入或识别异常时，会回退到鼠标缩放行为。
若睡眠唤醒后手势异常，可保存后重开应用再试。
本版真人捏合、惯性、实体鼠标及睡眠唤醒体验仍待反馈。
跨机首次下载打开与自动升级体验不等同于自动化验收。

适用于 Apple Silicon Mac，macOS 12 或更新版本。
Preview 3–6 用户需手动覆盖安装本版一次。
Preview 7 及后续版本沿用同一 Developer ID 身份。

---

## 0.1.0-preview.7（历史版本）

[下载与安装](DOWNLOAD_PREVIEW.md) · [GitHub Release](https://github.com/Lechoung-J/Pebbleglade/releases/tag/v0.1.0-preview.7)

本版将 macOS 分发签名切换为 Developer ID。

## 本版调整

- 转用 Developer ID 签名。
- 应用与 DMG 均已通过 Apple 公证并附加票据。
- Preview 3–6 用户需手动覆盖安装一次，完成签名证书迁移。
- 新 Mac 可直接下载安装，无需安装证书或关闭 Gatekeeper。

## 验证状态

应用与 DMG 的签名、公证票据及本机系统评估均已通过。
最终 ZIP 已完成隔离启动、画布保存和 51 个 MCP 工具检查。
跨机首次下载和安装体验仍待新 Mac 实测。
Apple 公证不等同于 App Store 审核。

## 当前范围

适用于 Apple Silicon Mac（M 系列），macOS 12 或更新版本。
Intel Mac、Windows 与 Linux 版本暂未发布。
旧版内置更新器会拒绝跨证书更新，Preview 6 也需手动安装。
保存并退出旧版，将新应用拖入 Applications 并选择替换。
画布、设置和本地数据无需删除，重要画布请先备份。

---

## 0.1.0-preview.6（历史版本）

[下载与安装](DOWNLOAD_PREVIEW.md) · [GitHub Release](https://github.com/Lechoung-J/Pebbleglade/releases/tag/v0.1.0-preview.6)

本版将画布滚轮操作统一为缩放。

## 本版调整

- 在画布内直接滚动滚轮即可围绕指针缩放，不再上下平移。
- 按住鼠标中键拖动，继续用于平移画布。
- 保留空格或 Alt 加拖动、触控板捏合和输入框原生滚动。
- 旧的滚动平移选项已移除，升级后直接采用新行为。
- 沿用 Preview 5 的固定签名身份，可从应用内检查更新。

## 当前功能

- 在同一画布放置图片、视频、GIF 和 3D 参考。
- 按项目保存画布，整理分组并写下参考判断。
- 连接 Agent 后，通过 MCP 读取和编辑画布。
- 图片和分组备注常驻画布，可原地修改与调整尺寸。
- 空白处右键可添加独立文本框，并关联为单图或整组备注。
- 新画布使用 `.pebb`，兼容读取旧 `.kanvaz`。
- 原生应用名、菜单、图标和安装窗口使用 Pebbleglade 品牌。

## 本版验证

安装包已完成滚轮方向、指针锚点、文字区域、中键拖动及 MCP 检查。
Preview 5 到 Preview 6 的同证书测试版本完成了原生替换和重启。
安装前未保存文字与设置均保留。
DMG 与 ZIP 中的应用文件一致。

## 已知范围

当前仅发布 Apple Silicon macOS 版本。
采用固定自签名，尚未完成 Developer ID 签名和 Apple 公证。
Preview 5 可从应用内更新；旧临时签名 Preview 3 / 4 仍需手动安装一次。
本机验证不等于所有系统和跨机安装已验收。

公开展示图使用合成示例素材。
本仓库用于介绍和分发，专有源码在私有仓库管理。

## 第三方

画布基于 Kanvaz（MIT，P4inz Interactive Labs）派生。
第三方许可保留于 [许可说明](../THIRD_PARTY_NOTICES.md)及安装包。
