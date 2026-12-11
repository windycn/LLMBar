# LLMBar · Mac 菜单栏里的 AI 用量与额度

> 抬头看额度，回头看足迹。

准备开一个长任务时，抬头看看 Codex 还剩多少、Antigravity 何时重置，或者 WorkBuddy 和豆包今天花了多少积分。任务做完，再沿着当天的 Token 曲线回看用量。到了月底和年末，**荣誉系统**会把这些记录整理成徽章、称号和可以翻阅的回顾。

**[下载 LLMBar](https://github.com/windycn/LLMBar/releases)** · **[中文使用手册（PDF）](docs/LLMBar-User-Guide-zh-CN.pdf)** · [版本记录](CHANGELOG.md) · [English](README.en.md)

<img src="media/dashboard.png" alt="LLMBar 的浅色与深色液态玻璃面板，展示同一背景下的额度和重置时间" width="880">

## 打开菜单栏，就能确认下一步

- **额度还够吗？** 看剩余比例、重置时间和积分。将常用账号固定到菜单栏，悬停可查看详情。Codex 和 Antigravity 的周额度支持[用量预测](#把鼠标停在7-天额度条上)。
- **用量去哪儿了？** 按软件、模型和日期查看 Token 用量，沿图表追到具体时段，或点速度数字打开[输出速度页](#看懂输出速度)。
- **换哪个账号继续？** 在同一个面板管理多个账号，切换受支持的客户端登录。可以启用 macOS 通知或 [Bark 手机推送](#用-bark-把提醒发到-iphone)，也能从主页铃铛静音六小时。

| 支持的应用 | 可查看的数据 |
| --- | --- |
| OpenAI Codex | 额度窗口、重置时间、Credits、重置卡和本机 Token 用量 |
| Google Antigravity（反重力） | Gemini、Claude / GPT 的额度窗口及可读到的模型用量 |
| 腾讯 WorkBuddy | 积分余额、扣费明细和本机模型用量 |
| 豆包（Doubao）和豆包工作（Doubao Work） | 积分余额、扣费明细和账号提供的工作额度 |

### 菜单栏样式与悬停卡片

可为账号选择**进度条、双百分比或半圆环**。同时提供匹配的 5 小时和 7 天额度窗口时，可以用双百分比一起看。

<p align="center"><img src="media/menu-styles.png" width="530" alt="菜单栏账号图标的进度条、双百分比和半圆环三种样式"></p>

把鼠标停在菜单栏账号上，可看额度、重置时间、速度和用量；停在荣誉徽章上，则会看到收藏进度、精选展示和最近获得的徽章。

<p align="center"><a href="media/menu-hover.png"><img src="media/menu-hover.png" width="580" alt="菜单栏下方的账号悬停卡与荣誉悬停卡"></a></p>

### 把鼠标停在「7 天」额度条上

在主页找到 **Codex 或 Antigravity** 的「7 天」一行，把鼠标停在彩色进度条上。气泡会按**本周期的消耗速度**估算是能用到重置，还是可能在某个时段用完。近期记录足够时，还会显示一条**近 14 天趋势**的预测，方便对照。WorkBuddy 和豆包的积分条显示余额进度。

<p align="center">
  <a href="media/quota-forecast.png"><img src="media/quota-forecast.png" width="560" alt="在 Codex 的 7 天额度条上悬停，气泡并列显示本周期与近 14 天预测"></a>
</p>

## WorkBuddy 对话同步和每日签到

添加两个 WorkBuddy 账号后，点标题旁的同步图标，选定来源、目标以及要同步的范围，可选对话、记忆或两者。同步会保留目标账号原有内容。也可以为目标账号开启「切换时同步对话和记忆」。

在账号右侧的「…」菜单开启「每日自动签到」。LLMBar 运行时会执行签到，在账号行显示签到结果与已确认的奖励。

<p align="center">
  <a href="media/workbuddy-sync.png"><img src="media/workbuddy-sync.png" width="48%" alt="WorkBuddy 同步窗口，可选来源、目标和同步范围"></a>
  <a href="media/workbuddy-checkin.png"><img src="media/workbuddy-checkin.png" width="48%" alt="WorkBuddy 每日签到成功与积分奖励"></a>
</p>

## 荣誉系统

同样是用量记录，有人会发现自己连续工作了多少天，有人会打开年度总结，找到用量最高的那一天。你可以把喜欢的徽章戴到菜单栏，也可以把回顾保存下来，留到以后再翻。

<p align="center">
  <a href="media/gallery.png"><img src="media/gallery-preview.png" width="48%" alt="左图，点亮后的荣誉展厅，主舞台展示 DeepSeek"></a>
  <a href="media/recap.gif"><img src="media/recap.gif" width="48%" alt="右图，月度回顾与年度总结动图"></a>
</p>

**荣誉展厅**收藏徽章、佩戴称号。**月度与年度回顾**记录活跃日、用量峰值和常用应用，年度总结可导出 GIF 或配乐 MP4。

把鼠标移到精选徽章上，能看到它转过侧边，再露出背面铭文。

<p align="center">
  <img src="media/badge-deepseek.gif" width="30%" alt="DeepSeek 徽章旋转">
  <img src="media/badge-antigravity.gif" width="30%" alt="Antigravity 初见徽章旋转">
  <img src="media/badge-codex.gif" width="30%" alt="Codex 初见徽章旋转">
</p>

### 把喜欢的徽章做成分享图

「深海无声，鲸向光处求索。」DeepSeek 徽章可以正反面一起分享，署名、称号和日期都可以调整。

<p align="center">
  <a href="media/deepseek-share.png"><img src="media/deepseek-share.png" width="360" alt="DeepSeek 徽章双面分享图"></a>
</p>

*界面截图和动图均使用示例数据。*

## 看懂输出速度

主页左上角的 `tok/s` 是每秒输出的 Token 数。把鼠标停在数字上可看速度详情，点击可打开图表。

- **实时输出**记录最近的回复速度，可按应用筛选。接收中的读数可能是估算；部分来源会在回复完成后，按取得的输出量和耗时估算。
- **时段平均**用于比较一段时间内的输出速度。只有同时有输出量和耗时的记录参与平均。用量页的 Token 总数则统计输入、输出等类别。

<p align="center">
  <a href="media/output-speed.png"><img src="media/output-speed.png" width="880" alt="左侧为实时输出走势，右侧为时段平均速度和软件分布"></a>
</p>

## 合盖防休、持续亮屏与最低亮度

三个按钮都在主页底部，悬停可查看简短提示。

- **合盖防休**。合上 MacBook 后保持运行。首次启用可能需要管理员授权，再点恢复原系统睡眠设置。
- **持续亮屏**。防止屏幕因闲置自动熄灭，再点恢复自动熄屏。
- **最低亮度**。内建屏幕渐暗，主页留在原位。再点会渐亮恢复，也可按键盘亮度键，或在支持的 MacBook 上用内建触控板恢复。

<p align="center">
  <a href="media/power-controls.png"><img src="media/power-controls.png" width="560" alt="主页底部的合盖防休、持续亮屏和最低亮度快捷操作"></a>
</p>

## 下载与安装

**[下载 LLMBar V1.0.0 安装包（PKG）](https://github.com/windycn/LLMBar/releases/download/v1.0.0/LLMBar-V1.0.0-arm64.pkg)** · Apple 芯片 Mac，macOS 15 或更高版本。

1. 首次安装时，双击下载的 PKG，按向导安装到「应用程序」。打开 LLMBar，点菜单栏图标，再点「＋」添加账号。
2. 如果 macOS 提示无法验证开发者，本版尚未经过 Apple 公证。确认安装包来自上面的发行链接后，在「系统设置 → 隐私与安全性」找到刚被拦截的项目，点「仍要打开」并确认。[Apple 安装提示](https://support.apple.com/zh-cn/102445)
3. 以后打开「设置 → 软件更新」即可检查更新，也可保留默认的自动检查。收到提示后选择安装，LLMBar 会下载并验证更新，然后重新启动。如果旧版显示「手动安装」，先关闭荣誉展厅、退出 LLMBar，再用新版 PKG 覆盖安装一次。

## 用 Bark 把提醒发到 iPhone

额度快用完、Codex 收到重置卡，或 WorkBuddy 签到完成时，LLMBar 可以通过 Bark 发通知到 iPhone。你可以在设置中选择要接收的事件。

1. 在 iPhone 上从 [App Store 安装 Bark](https://apps.apple.com/cn/app/id1403753865)，打开应用并允许通知。
2. 在 Bark 底部打开「服务器」，在默认服务器的「使用示例」下点「复制」，选择「复制 Key」。
3. 在 Mac 打开 LLMBar 的「设置 → 手机推送」，粘贴设备 Key。点「发送测试」，确认手机收到后点「保存」，再开启「启用手机推送」。

当前版本使用 Bark 官方服务 `https://api.day.app`。「如何获取 Key」里有图文指引。设备 Key 请保存在自己的设备上。Bark 也提供独立的自部署文档。

[App Store](https://apps.apple.com/cn/app/id1403753865) · [Bark 官方文档](https://bark.day.app/) · [Bark 客户端](https://github.com/Finb/Bark) · [Bark 服务端部署](https://github.com/Finb/bark-server)

## 数据与反馈

用量统计、荣誉进度和分享素材在本机处理。登录、额度查询、WorkBuddy 签到及可选手机推送会联系对应服务。

遇到问题，可在「设置 → 软件更新」导出脱敏日志。核对后到 [Issues](https://github.com/windycn/LLMBar/issues) 附上版本号、macOS 版本和复现步骤。这个仓库提供安装包、文档和版本记录。
