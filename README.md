# LLMBar · Mac 菜单栏里的 AI 用量与额度

准备开一个长任务时，抬头看看 Codex 还剩多少、Antigravity 何时重置，或者 WorkBuddy 和豆包今天花了多少积分。任务做完，再沿着当天的 Token 曲线回看用量。到了月底和年末，**荣誉系统**会把这些记录整理成徽章、称号和可以翻阅的回顾。

**[下载 LLMBar](https://github.com/windycn/LLMBar/releases)** · **[中文使用手册（PDF）](docs/LLMBar-User-Guide-zh-CN.pdf)** · [版本记录](CHANGELOG.md) · [English](README.en.md)

<img src="media/dashboard.png" alt="LLMBar 的浅色与深色液态玻璃面板，展示同一背景下的额度和重置时间" width="880">

## 打开菜单栏，就能确认下一步

- **额度还够吗？** 看剩余比例、重置时间和积分。将常用账号固定到菜单栏，悬停可查看详情。Codex 和 Antigravity 的周额度支持[用量预测](#把鼠标停在7-天额度条上)。
- **用量去哪儿了？** 按软件、模型和日期查看 Token 用量，沿图表追到具体时段，也能查看实时输出速度。
- **换哪个账号继续？** 在同一个面板管理多个账号，切换受支持的客户端登录。可以启用 macOS 通知或 Bark 推送，也能从主页铃铛静音六小时。

| 支持的应用 | 可查看的数据 |
| --- | --- |
| OpenAI Codex | 额度窗口、重置时间、Credits、重置卡和本机 Token 用量 |
| Google Antigravity（反重力） | Gemini、Claude / GPT 的额度窗口及可读到的模型用量 |
| 腾讯 WorkBuddy | 积分余额、扣费明细和本机模型用量 |
| 豆包（Doubao）和豆包工作（Doubao Work） | 积分余额、扣费明细和账号提供的工作额度 |

### 把鼠标停在「7 天」额度条上

在主页找到 **Codex 或 Antigravity** 的「7 天」一行，把鼠标停在彩色进度条上。气泡会按**本周期的消耗速度**估算是能用到重置，还是可能在某个时段用完。近期记录足够时，还会显示一条**近 14 天趋势**的预测，方便对照。WorkBuddy 和豆包的积分条显示余额进度。

## 荣誉系统

同样是用量记录，有人会发现自己连续工作了多少天，有人会打开年度总结，找到用量最高的那一天。你可以把喜欢的徽章戴到菜单栏，也可以把回顾保存下来，留到以后再翻。

<table>
<tr>
<td width="50%" valign="top"><strong>荣誉展厅</strong><br>收集徽章、佩戴称号，把喜欢的藏品放到主舞台。</td>
<td width="50%" valign="top"><strong>月度回顾与年度总结</strong><br>逐页回看活跃日、用量变化和常用应用；年度总结可以导出 GIF 或带配乐的 MP4。</td>
</tr>
<tr>
<td valign="top"><img src="media/gallery.png" width="430" alt="点亮普通徽章后的荣誉展厅，主舞台展示 DeepSeek 徽章"></td>
<td valign="top"><img src="media/recap.gif" width="430" alt="月度回顾和年度总结的章节轮播"></td>
</tr>
</table>

### 把喜欢的徽章做成分享图

DeepSeek 徽章的正面是一头鲸，翻到背面能看到铭文、署名和达成日期。分享时可以更换署名与称号，也可以隐藏日期。

<img src="media/deepseek-share.png" width="500" alt="DeepSeek 徽章双面分享图，铭文为深海无声，鲸向光处求索">

*界面截图和动图均使用示例数据。*

## 下载与安装

需要 **Apple 芯片 Mac 和 macOS 15 或更新版本**。首个安装包公开后，会出现在 [GitHub Releases](https://github.com/windycn/LLMBar/releases) 的 **Assets** 中。选择 `LLMBar-…-arm64.pkg`，安装后从「应用程序」打开 LLMBar，再点击菜单栏里的「＋」添加账号。升级前请先退出应用并关闭荣誉展厅。

稳定频道启用后，LLMBar 会自动检查新版本。看到更新提示后点击安装，应用会下载、验证并完成更新。自动检查可在「设置 → 软件更新」调整。「设置」底部可以离线打开[中文使用手册](docs/LLMBar-User-Guide-zh-CN.pdf)。

## 数据与反馈

用量统计、荣誉进度和分享素材在本机处理。登录、额度查询、WorkBuddy 签到及可选手机推送会联系对应服务。

遇到问题，可在「设置 → 软件更新」导出脱敏日志。核对后到 [Issues](https://github.com/windycn/LLMBar/issues) 附上版本号、macOS 版本和复现步骤。这个仓库提供安装包、文档和版本记录。
