# LLMBar · Mac 菜单栏里的 AI 用量与额度

> 抬头看额度，回头看足迹。

最怕任务跑到一半，才发现这周的额度快用完了。LLMBar 把常用账号挂在 Mac 菜单栏上，抬眼就能看余额，把鼠标停上去就知道几点重置。Codex、Antigravity、WorkBuddy 和豆包都可以放在一起看。

用久了，面板旁边那枚小徽章也会慢慢有故事。点开**荣誉系统**，能翻到第一次用某个工具的徽章，也能在年度回顾里找到用量最高的那一天。

**[下载 LLMBar](https://github.com/windycn/LLMBar/releases)** · **[中文使用手册（PDF）](docs/LLMBar-User-Guide-zh-CN.pdf)** · [版本记录](CHANGELOG.md) · [English](README.en.md)

<img src="media/dashboard.png" alt="LLMBar 的浅色与深色液态玻璃面板，展示同一背景下的额度和重置时间" width="880">

## V2.1.1 有哪些新变化？

- **Codex 周额度**　重置后短暂返回旧周期读数时，避免重复提示和重复统计消耗。

- **从提醒回到对话**　在 Mac 点按新的 Codex 任务提醒，或在通知详情里点「打开对应对话」。无法确认目标时会打开通知记录。
- **只收关心的提醒**　按应用选择 Mac、Bark 通知。普通完成提醒可以合并，待回答与失败单独提醒。异常中心可看历史和恢复状态。
- **比较今天与昨天**　主页和用量页新增「昨天」。主页输入、输出统一显示整数，详细用量保留原始计数。日报新增夜间用量。
- **分别切换两款豆包**　选择客户端，只切换该客户端的本机账号。WorkBuddy 手动同步默认仅对话。

## 额度重置与通知图标

- **上周期用了多少？** 在 Codex 或 Antigravity 的额度曲线上，移近或点一下橙色重置点。上周期的用量、余额和消耗速度会出现在「上周期小结」里。匹配到本机记录时还可查看输入与输出 Token 及 API 费用估算。Mac 和 Bark 的额度重置提醒也会附上小结。
- **为什么余额往上跳了？** LLMBar 会核对重置时间和用卡记录。Antigravity 在同一窗口内小幅回升时，曲线标出「读数微调」，随后回落的部分不会重复计算。
- **哪条提醒需要马上处理？** 通知图标上会标出任务状态。Codex 在 Mac 上使用透明云朵，在 Bark 上默认使用经典白底图标。问号表示等你回答，盾牌表示等待授权，对勾表示本轮完成。蓝色回转箭头表示额度重置。Bark 优先使用自定义图标。Bark 默认显示完整账号，可能出现在锁屏上，可在手机推送设置中选择「隐私账号」或「不显示」。任务结束时，若记录完整，通知会显示耗时、Token 总量和输入输出明细。

## V2.0 常用功能

- **昨晚用了多少额度？** 悬停额度条，选近 12 小时，沿曲线对照睡前和起床时的读数。最细可按 5 分钟查看，跨周期时分段显示。
- **重置卡快到期了吗？** 收起卡包也能看到 24 小时内即将到期的张数。展开后逐张预约，多张周额度预约优先处理较早到期的卡。
- **离开电脑时提醒**　出门前点顶部铃铛，在「离开电脑时提醒」旁选 Mac 或 Bark。点标题可一次开启已启用的渠道，再点一次恢复原来的提醒。这个模式需要手动开启，请保持 Mac 唤醒、联网，并让 LLMBar 继续运行。
- **哪些事值得回来处理？**　除了等待确认、执行失败、额度受限和异常消耗，还会提醒任务完成或超过设定时间仍无进展（默认 15 分钟）。Codex 有问题等你回答时也会提醒。能匹配到任务时显示「任务标题」，记录完整时附耗时和 Token 用量。
- **动态图标**　默认在菜单栏显示任务状态。生成时图标轻微流动，橙色表示等待确认，绿色表示完成，红色表示失败，黄色表示长时间无进展，靛色表示额度受限。空闲时恢复静态。到「设置 → 菜单栏显示 → 显示任务状态」可关闭或改用独立图标。Codex、Antigravity 和 WorkBuddy 可显示的状态取决于各自的任务记录。
- **今天主要用了什么模型？** 点击报纸图标查看简报。可在晚上看当天进度，第二天早上再看全天数据。历史简报支持日、周、月、年四种范围。

[完整更新说明](https://github.com/windycn/LLMBar/releases/tag/v2.1.1) · [图文手册](docs/LLMBar-User-Guide-zh-CN.pdf)

## 菜单栏里能看到什么

Codex 和 Antigravity 看剩余额度，WorkBuddy 和豆包看积分。手头有几个账号，可以只把最常用的固定在菜单栏，其余的留在面板里。点左上角的速度数字能看到最近的回复有多快，点 Token 总量则能按日期、软件和模型往下看。

| 支持的应用 | 可查看的数据 |
| --- | --- |
| OpenAI Codex | 额度窗口、重置时间、Credits、重置卡和本机 Token 用量 |
| Google Antigravity（反重力） | Gemini、Claude / GPT 的额度窗口及可读到的模型用量 |
| 腾讯 WorkBuddy | 积分余额、扣费明细和本机模型用量 |
| 豆包（Doubao）和豆包工作（Doubao Work） | 积分余额、扣费明细和账号提供的工作额度 |

### 菜单栏样式与悬停卡片

喜欢看数字，可以给账号选**双百分比**，把配对的 5 小时和 7 天额度上下排在一起。菜单栏位置紧，就换成一小截**进度条**或**半圆环**。每个账号可以单独选。

<p align="center"><img src="media/menu-styles.png" width="530" alt="菜单栏账号图标的进度条、双百分比和半圆环三种样式"></p>

两张卡片都能直接从菜单栏唤出。鼠标停在账号上，看额度、重置时间和最近的速度；移到徽章上，就能看到刚收进展厅的藏品。

<p align="center"><a href="media/menu-hover.png"><img src="media/menu-hover.png" width="580" alt="菜单栏下方的账号悬停卡与荣誉悬停卡"></a></p>

### 把鼠标停在「7 天」额度条上

比如周额度还剩 18%，能不能撑到周日？把鼠标停在 **Codex 或 Antigravity 的 7 天额度条**上，看看照这几天的用法，大概什么时候会用完。记录攒够后，气泡里会多一行按近 14 天习惯算的结果。WorkBuddy 和豆包的积分条只显示余额进度。

<p align="center">
  <a href="media/quota-forecast.png"><img src="media/quota-forecast.png" width="560" alt="在 Codex 的 7 天额度条上悬停，气泡并列显示本周期与近 14 天预测"></a>
</p>

准备跑一个长任务？悬停在 Codex 或 Antigravity 的额度条上，还能看到**未来 5 小时预计消耗**。LLMBar 按账号和额度窗口分别计算，参考最近 1 至 3 小时的实际消耗。记录不足时会先隐藏这项预测。

## 预约使用 Codex 重置卡

重置卡快到期，周额度却还够用？在 Codex 下找到那张卡，点「预约用卡」，可以选两种时机。

- **到期前 5 分钟使用**，尽量把这张卡留到最后。
- **7 天额度用尽时使用**，如果周额度先用完，就提前用卡。周额度还有剩余时，仍会在卡片到期前 5 分钟尝试使用。

<p align="center"><img src="media/codex-reservation.png" width="386" alt="预约使用 Codex 重置卡，选择用卡时间和重置后是否退出 ChatGPT（Codex）"></p>

每张卡都要单独确认。预约后可以在原处取消，也可以通过 Mac 或 Bark 接收提醒。想在重置成功后退出 ChatGPT（Codex），再勾选窗口里的退出选项。

请保持 Mac 唤醒、联网并运行 LLMBar。预测不会触发用卡，重置成功后无法撤销。[查看使用帮助第 21 页](docs/LLMBar-User-Guide-zh-CN.pdf#page=21)

## WorkBuddy 对话同步和每日签到

换到另一个 WorkBuddy 账号，还想接着聊上次的话题？先退出 WorkBuddy，再点 LLMBar 里 WorkBuddy 名字旁的同步按钮。选好从哪个账号复制到哪个账号，对话和记忆可以分开选，目标账号原来的内容会保留。也可以为目标账号开启「切换时同步对话和记忆」。

在账号右侧的「…」菜单开启「每日自动签到」。LLMBar 运行时会执行签到，在账号行显示签到结果与已确认的奖励。

<p align="center">
  <a href="media/workbuddy-sync.png"><img src="media/workbuddy-sync.png" width="48%" alt="WorkBuddy 同步窗口，可选来源、目标和同步范围"></a>
  <a href="media/workbuddy-checkin.png"><img src="media/workbuddy-checkin.png" width="48%" alt="WorkBuddy 每日签到成功与积分奖励"></a>
</p>

## 荣誉系统

点开菜单栏的徽章，就进了荣誉展厅。挑一枚喜欢的放上主舞台，或者直接戴到菜单栏。想知道那个月到底在忙什么，可以翻开月度回顾，看看哪几天最活跃、哪款工具用得最多。

<p align="center">
  <a href="media/gallery.png"><img src="media/gallery-preview.png" width="48%" alt="左图，点亮后的荣誉展厅，主舞台展示 DeepSeek"></a>
  <a href="media/recap.gif"><img src="media/recap.gif" width="48%" alt="右图，月度回顾与年度总结动图"></a>
</p>

年度总结可以存成 GIF，也可以导出成带配乐的 MP4。徽章和佩戴的称号则可以一起做成分享图。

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

## 今天的 Token 都用在哪个模型上？

点主页的 **Token 总量**，在「总览」里选今天、近 7 天、近 30 天或总计。想知道 ChatGPT 一共用了多少，选「按系列」。再点 ChatGPT，就能看到它自己的趋势图、用量合计和各型号占比。

同一个 GPT-6.3 Astra，可能在 Codex 和 WorkBuddy 里都用过。「按型号」会先把用量加在一起。展开这一行，就能核对各软件分别用了多少，连日志里的原始型号也能看到。豆包的估算输出在豆包页单列，未定价的模型仍然计入用量。

<p align="center">
  <a href="media/model-families.png"><img src="media/model-families.png" width="40%" alt="按系列查看今天的用量和占比"></a>
  <a href="media/model-series.png"><img src="media/model-series.png" width="40%" alt="选择 ChatGPT 后查看系列合计与各型号占比"></a>
</p>

## 看懂输出速度

主页左上角的 `tok/s` 是每秒输出的 Token 数。把鼠标停在数字上可看速度详情，点击可打开图表。

- **实时输出**记录最近的回复速度，可按应用筛选。接收中的读数可能是估算；部分来源会在回复完成后，按取得的输出量和耗时估算。
- **时段平均**用于比较一段时间内的输出速度。只有同时有输出量和耗时的记录参与平均。用量页的 Token 总数则统计输入、输出等类别。

<p align="center">
  <a href="media/output-speed.png"><img src="media/output-speed.png" width="880" alt="左侧为实时输出走势，右侧为时段平均速度和软件分布"></a>
</p>

## 合盖防休、持续亮屏与最低亮度

三个按钮都在主页底部。合盖防休和持续亮屏默认关闭，退出 LLMBar 后会恢复原设置。

- **合盖防休**。合上 MacBook 后保持运行。首次启用可能需要管理员授权，再点恢复原系统睡眠设置。
- **持续亮屏**。防止屏幕因闲置自动熄灭，再点恢复自动熄屏。
- **最低亮度**。内建屏幕渐暗，主页留在原位。再点会渐亮恢复，也可按键盘亮度键，或在支持的 MacBook 上用内建触控板恢复。

<p align="center">
  <a href="media/power-controls.png"><img src="media/power-controls.png" width="560" alt="主页底部的合盖防休、持续亮屏和最低亮度快捷操作"></a>
</p>

## 下载与安装

**[下载 LLMBar V2.1.1 安装包（PKG）](https://github.com/windycn/LLMBar/releases/download/v2.1.1/LLMBar-V2.1.1-arm64.pkg)** · Apple 芯片 Mac，macOS 15 或更高版本。

1. 首次安装时，双击下载的 PKG，按向导安装到「应用程序」。打开 LLMBar，点菜单栏图标，再点「＋」添加账号。
2. 如果 macOS 提示无法验证开发者，本版尚未经过 Apple 公证。确认安装包来自上面的发行链接后，在「系统设置 → 隐私与安全性」找到刚被拦截的项目，点「仍要打开」并确认。[Apple 安装提示](https://support.apple.com/zh-cn/102445)
3. LLMBar 默认自动检查更新。主页图标旁出现红点时，点「有更新」查看详情。「安装更新」会下载并验证新版，「跳过这个版本」会收起红点，下个新版仍会提醒。在「设置 → 软件更新」里也可以手动检查，或开启「自动下载并安装」。

**通过终端或 SSH 安装**　如果你正在远程操作目标 Mac，可以复制下面这一行，在已登录的 SSH 终端执行。命令会从本项目下载 V2.1.1，核对 SHA-256 后安装到「应用程序」。看到 `Password:` 时输入目标 Mac 的管理员密码，输入时屏幕不会显示字符。完成后可从「应用程序」打开 LLMBar。

```sh
(set -e; d=$(mktemp -d); cd "$d"; curl -fL --retry 2 -o LLMBar.pkg https://github.com/windycn/LLMBar/releases/download/v2.1.1/LLMBar-V2.1.1-arm64.pkg; echo "2bb28f70dab94a23c7985de9a1c7b4a7c2297e88024b518203ca62777a468478  LLMBar.pkg" | shasum -a 256 -c -; sudo /usr/sbin/installer -pkg LLMBar.pkg -target /; rm -f LLMBar.pkg; cd /; rmdir "$d")
```

更多操作可在「设置」底部打开离线使用手册。

## 用 Bark 把提醒发到 iPhone

额度快用完、Codex 收到重置卡，或 WorkBuddy 签到完成时，LLMBar 可以通过 Bark 发通知到 iPhone。哪些事值得提醒，由你在设置里勾选。想安静一会儿，点主页面板底部的铃铛就能静音。默认 6 小时，可在通知页改为 1 至 24 小时。

1. 在 iPhone 上从 [App Store 安装 Bark](https://apps.apple.com/cn/app/id1403753865)，打开应用并允许通知。
2. 在 Bark 底部打开「服务器」，在默认服务器的「使用示例」下点「复制」，选择「复制 Key」。
3. 在 Mac 打开 LLMBar 的「设置 → 手机推送」，粘贴设备 Key。点「保存并启用」，再点「发送测试」确认手机收到提醒。

当前版本使用 Bark 官方服务 `https://api.day.app`。「如何获取 Key」里有图文指引。设备 Key 请保存在自己的设备上。Bark 也提供独立的自部署文档。

[App Store](https://apps.apple.com/cn/app/id1403753865) · [Bark 官方文档](https://bark.day.app/) · [Bark 客户端](https://github.com/Finb/Bark) · [Bark 服务端部署](https://github.com/Finb/bark-server)

## 数据与反馈

用量统计、荣誉进度和分享素材在本机处理。登录、额度查询、WorkBuddy 签到及可选手机推送会联系对应服务。

遇到问题，可在「设置 → 软件更新」导出脱敏日志。核对后到 [Issues](https://github.com/windycn/LLMBar/issues) 附上版本号、macOS 版本和复现步骤。这个仓库提供安装包、文档和版本记录。
