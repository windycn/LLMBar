# LLMBar · Mac 菜单栏里的 AI 用量与额度

想知道 Codex 还能用多久、Antigravity 什么时候重置，或者今天 WorkBuddy、豆包用了多少积分？打开 Mac 菜单栏，就能查看各账号的剩余额度、重置时间和用量趋势。

**[下载 LLMBar](https://github.com/windycn/LLMBar/releases)** · **[中文使用手册（PDF）](docs/LLMBar-User-Guide-zh-CN.pdf)** · [版本记录](CHANGELOG.md) · [English](README.en.md)

<img src="media/dashboard.png" alt="LLMBar macOS 菜单栏额度面板，展示 Codex 和 Antigravity 的剩余额度" width="340">

## 支持的应用

| 应用 | 可以查看 |
| --- | --- |
| OpenAI Codex | 额度窗口、重置时间、Credits、重置卡和本机 Token 用量 |
| Google Antigravity（反重力） | Gemini、Claude / GPT 额度窗口及本机可用的模型用量 |
| 腾讯 WorkBuddy | 积分余额、消耗明细、本机模型用量及账号同步入口 |
| 豆包（Doubao）和豆包工作（Doubao Work） | 积分余额、消耗明细及账号提供的工作额度 |

## 下载与安装

首个安装包正在准备发布。公开后会出现在 Releases 页面。

需要 **Apple 芯片 Mac 和 macOS 15 或更新版本**。在 [Releases](https://github.com/windycn/LLMBar/releases) 打开要安装的版本，从 **Assets** 选择 `LLMBar-…-arm64.pkg`。同页可下载中文使用帮助和 SHA-256 校验文件。

1. 升级前，从 LLMBar 主面板底部退出应用，并关闭荣誉展厅。
2. 双击安装包，将 LLMBar 安装到「应用程序」。
3. 打开 LLMBar，从屏幕顶部点击菜单栏图标，再点「＋」添加账号。

安装后可从「设置」底部打开《使用帮助》。

## 你可以用它做什么

- **看额度和积分**。查看各账号剩余额度、重置时间和积分消耗。把常用账号固定到菜单栏，悬停可查看详情。Codex 和 Antigravity 的 7 天额度条可显示用尽预测。
- **查用量和速度**。按软件、模型和日期查看 Token 用量与输出速度。可在「设置 → 数据来源」检查本机目录。
- **管理账号和提醒**。添加多个账号、切换受支持的客户端登录。可开启 Mac 通知或 Bark 手机推送，主页铃铛可临时静音六小时。
- **收藏与回顾**。在荣誉展厅查看徽章、称号和纪念册。年度总结可在本机导出 GIF 或带配乐的 MP4。
- **控制屏幕**。主页底部可设置合盖防休、持续亮屏和最低亮度。点「最低亮度」后可在原位再次点击恢复。

## 荣誉展厅

把积累下来的使用记录变成徽章。可以把徽章戴到菜单栏，或保存带正面和背面铭文的分享图。下图是点亮后的示例展厅，以及 DeepSeek 徽章的双面分享图。

<img src="media/gallery.png" alt="已点亮的荣誉展厅示例，以 DeepSeek 徽章为主展示" width="850">

<img src="media/deepseek-share.png" alt="DeepSeek 徽章分享图，展示正面鲸鱼图案和背面铭文" width="460">

## 月度回顾与年度总结

<img src="media/recap.gif" alt="月度回顾与年度总结界面轮播" width="680">

以上画面使用示例数据。

## 隐私与反馈

用量统计、荣誉进度和分享素材在本机处理。登录、额度查询、WorkBuddy 签到与可选推送会访问相应服务。请妥善保管账号导出文件和 Bark 设备 Key。

遇到问题，可以在「设置 → 软件更新」导出脱敏诊断日志。核对文件后，前往 [Issues](https://github.com/windycn/LLMBar/issues) 提交版本号、macOS 版本和复现步骤。

本仓库用于发布安装包、使用帮助和版本记录。
