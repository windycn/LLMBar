# 版本记录 / Release notes

## V1.1.0 · 重置卡预约与额度预测

### Codex 重置卡

- 在主页按卡片设置预约。可选择到期前 5 分钟使用，或在 7 天额度用尽时提前使用。选择提前使用后，如果到期前 5 分钟仍有周额度，LLMBar 也会检查并尝试使用这张卡。
- 支持预约成功和执行前提醒，可在 Mac 系统通知和 Bark 中分别设置。可选在重置成功后退出 ChatGPT（Codex），默认关闭。
- 预约窗口支持切换用卡时机、点击「取消」或按 Esc 关闭。只有明确确认才会保存预约。提交前会再次核对账号、卡片及有效期。

### 菜单栏与额度

- 修复后台任务结束后，菜单栏可能长时间不再更新额度的问题。优先刷新菜单栏账号，先完成的账号先显示结果。
- 改进间歇使用和短时高消耗场景下的额度预测。鼠标悬停在 Codex 或 Antigravity 的额度条上，可查看未来 5 小时的预计用量。预测按账号和额度窗口分别计算，记录不足时不显示。

预约需要 Mac 保持唤醒、联网并运行 LLMBar。预测不参与用卡判断。用卡前可取消预约，用卡成功后无法撤销。操作步骤见[使用帮助第 21 页](docs/LLMBar-User-Guide-zh-CN.pdf#page=21)。

### English

Schedule a Codex reset card for five minutes before it expires, or use it earlier if the seven-day quota runs out. Each card requires confirmation. You can receive alerts on your Mac or through Bark and optionally quit ChatGPT (Codex) after a successful reset. Keep your Mac awake and online with LLMBar running.

Pinned accounts now refresh first and update independently. This release also fixes stalled menu bar readings and adds a five-hour consumption forecast for Codex and Antigravity when enough recent data is available.

## V1.0.0 · 模型用量统计

- 在用量总览中按软件、系列或型号统计。筛选后同步显示趋势和合计，展开型号可核对各个软件的用量。
- 速度图接起短暂的采样空档，保留长停顿。悬停时直接在图下查看时段和读数。
- 改进重置卡临期、额度重置和徽章提醒。点击通知可直达对应内容。
- 合盖防休和持续亮屏仅在本次运行中生效，默认关闭。

## V1.0.0 · 账号切换修复

- **Antigravity**：修复退出登录后再切换账号时误报「钥匙串格式已变化」的问题。重新打开客户端后，LLMBar 会核对实际登录账号。
- **WorkBuddy**：修复切换后重开客户端仍显示已退出的问题。在客户端手动换号后，面板会重新核对当前身份。确认期间来源账号发生变化时会取消切换，避免把对话同步给错误的账号。
- **切换失败时**：改进 Codex、Antigravity 和 WorkBuddy 的回滚。登录信息或 LLMBar 的账号记录保存失败时，会尝试恢复原状态。诊断日志会标明已识别的失败步骤，如钥匙串读取、写入校验或客户端仍在运行。
- **通知**：点击账号通知会回到对应服务的额度页，普通通知不再误开荣誉展厅。

已经安装 V1.0.0 的用户可直接在「设置 → 软件更新」检查并安装本次修复。更新前后的显示版本均为 V1.0.0。


## V1.0.0

**抬头看额度，回头看足迹。** LLMBar 的首个公开版本把 Codex、Antigravity、WorkBuddy 和豆包的常用信息放进 Mac 菜单栏。

- **任务开始前**，看看账号还剩多少额度、何时重置。悬停在受支持的 7 天额度条上，可以按本周期和近期记录估算还能用多久。
- **任务进行时**，查看输出速度、Token 趋势与积分消耗。WorkBuddy 支持对话同步和自动签到，额度提醒也可通过 Bark 发到 iPhone。
- **月底或年末**，在荣誉系统里翻看用量回顾、收藏徽章与称号，把年度回顾导出成 GIF 或带音乐的 MP4。

### English

The first public release brings account quotas, reset forecasts, output speed and points to the Mac menu bar. Sync WorkBuddy conversations, receive alerts through Bark, and revisit your usage through badges and monthly or annual recaps. Annual recaps can be exported as GIFs or videos with music.
