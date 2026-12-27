# LLMBar · AI Quotas and Token Usage in the Mac Menu Bar

> Look up for quotas. Look back on your AI milestones.

Will your Codex quota last through the next task? LLMBar puts the balance in your Mac menu bar. Hover to see when it resets, or open the panel to check Antigravity, WorkBuddy and Doubao alongside it.

The little badge beside the app name keeps a different kind of record. Open the **Honors System** to find the first tool you tried, or flip through your year to see which day you used it most.

**[Download LLMBar](https://github.com/windycn/LLMBar/releases)** · **[User guide (Chinese PDF)](docs/LLMBar-User-Guide-zh-CN.pdf)** · [Release notes](CHANGELOG.md) · [简体中文](README.md)

<img src="media/dashboard.png" alt="Light and dark Liquid Glass dashboards showing quotas and reset times" width="880">

## New in V2.1.1

- **Codex weekly quota.** A stale reading from the previous cycle no longer triggers another reset alert or an extra drop in the chart.

- Click a new Codex task notification on Mac to open its conversation. If the conversation cannot be identified, LLMBar opens notification history.
- Choose apps for Mac and Bark alerts, group routine completions and track recurring issues and recoveries. Questions and failures stay separate.
- Compare yesterday with today and review overnight usage in the daily brief. The compact input and output counters now show whole units.
- Switch Doubao and Doubao Work independently. Manual WorkBuddy sync defaults to conversations only.

## Quota resets and notification icons

Hover over a Codex or Antigravity quota bar, then move the pointer to an orange reset marker or click it. The previous cycle summary shows the balance before reset, elapsed time and usage rate. When local usage can be attributed to that account and quota window, the summary includes input and output tokens and an estimated API cost in USD. Mac and Bark reset alerts also include the summary.

The chart and alerts now use the same reset rules. Small Antigravity corrections within a window no longer count twice. Fractional readings near zero or full quota stay distinct from those endpoints.

Codex uses a transparent cloud on Mac and the classic white background in Bark. Look for a question mark when a task needs an answer, a shield for an approval request, a checkmark for completion and a blue arrow for a quota reset. Custom Bark icons still take precedence. Full account names may appear on your lock screen by default. You can mask or hide them in mobile push settings. When timing and usage data are available, the completion alert shows the duration, total tokens, and an input/output breakdown.

## V2.0 highlights

Before stepping away, open the bell and pick Mac or Bark. Tap the heading to toggle enabled channels together. Keep the Mac awake and online with LLMBar running. This preset adds task completion and 15-minute inactivity alerts to important warnings. Animated menu bar icons are on by default. Choose separate indicators or turn them off in Menu Bar settings.

Hover over a quota bar to review overnight usage in five-minute intervals. The collapsed Codex card list shows how many cards expire within 24 hours. Expand it to schedule individual cards.

Choose task alerts separately for Mac and Bark, with up to three Bark devices. Open the bell to review delivery history. Use the newspaper icon for daily and weekly summaries, or look back by day, week, month or year.

[Release notes](https://github.com/windycn/LLMBar/releases/tag/v2.1.1) · [Illustrated guide in Chinese](docs/LLMBar-User-Guide-zh-CN.pdf)

## What’s in the menu bar?

Pin the accounts you check most and leave the rest in the panel. Codex and Antigravity show quota windows. WorkBuddy and Doubao show credits. Click the speed reading to see how fast replies have been arriving, or click the token total to explore usage by app, model and date.

### Menu bar styles and hover cards

Choose a **progress bar**, **dual percentages**, or a **semicircular gauge**. Dual percentages are available for compatible accounts with both 5-hour and 7-day quota windows.

<p align="center"><img src="media/menu-styles.png" width="530" alt="Progress bar, dual percentages, and semicircular gauge in the Mac menu bar"></p>

Hover over an account for quota, reset times, speed, and usage. Hover over the Honors badge for featured collectibles and recent awards.

<p align="center"><a href="media/menu-hover.png"><img src="media/menu-hover.png" width="580" alt="Account hover card and Honors hover card beneath the menu bar"></a></p>

### Hover over a seven-day quota bar

On the dashboard, hover over the colored bar in a **Codex or Antigravity seven-day quota** row. The tooltip uses your current cycle’s consumption rate to estimate when the quota might run out or whether it should last until reset. When enough recent history is available, it also gives a **14-day trend** estimate for comparison. WorkBuddy and Doubao credit bars show balance progress.

<p align="center">
  <a href="media/quota-forecast.png"><img src="media/quota-forecast.png" width="560" alt="Hovering over Codex’s seven-day quota shows current-cycle and 14-day forecasts"></a>
</p>

Before starting a long task, hover over a Codex or Antigravity quota bar to see **estimated usage over the next five hours**. Each forecast uses the last one to three hours of activity for that account and quota window. It appears once enough data is available.

## Schedule a Codex reset card

Find a card under Codex and select **预约用卡**. Choose to use it five minutes before expiry, or use it sooner if your seven-day quota runs out. The second option keeps the same five-minute fallback.

<p align="center"><img src="media/codex-reservation.png" width="386" alt="Codex reset card schedule and optional quit setting for ChatGPT (Codex)"></p>

Confirm each card separately. You can cancel before execution, receive alerts on your Mac or through Bark, and optionally quit ChatGPT (Codex) after a successful reset. Keep your Mac awake and online with LLMBar running. Forecasts never trigger a reset. A successful reset cannot be undone.

## WorkBuddy account syncing and daily check-ins

To pick up a conversation on another account, quit WorkBuddy, then click the sync icon next to the WorkBuddy heading. Choose the source and destination, then select conversations, memories, or both. The destination's existing conversations and memories are kept. You can also enable sync when switching accounts.

Use the account's **…** menu to enable daily automatic check-ins. LLMBar must be running for it to check in, and the account row shows the result and any confirmed reward.

<p align="center">
  <a href="media/workbuddy-sync.png"><img src="media/workbuddy-sync.png" width="48%" alt="WorkBuddy dialog for choosing source, destination, and sync scope"></a>
  <a href="media/workbuddy-checkin.png"><img src="media/workbuddy-checkin.png" width="48%" alt="WorkBuddy account showing a successful daily check-in and reward"></a>
</p>

## Honors System

<p align="center">
  <a href="media/gallery.png"><img src="media/gallery-preview.png" width="48%" alt="Left: unlocked Honors Gallery featuring DeepSeek"></a>
  <a href="media/recap.gif"><img src="media/recap.gif" width="48%" alt="Right: animated monthly and annual recap preview"></a>
</p>

Collect badges and equip titles in the **Honors Gallery**. **Monthly and annual recaps** trace active days, usage peaks, and favorite apps. Export the annual recap as a GIF or an MP4 with music.

Hover over a featured badge to see its front, edge, and engraved reverse.

<p align="center">
  <img src="media/badge-deepseek.gif" width="30%" alt="DeepSeek badge rotation">
  <img src="media/badge-antigravity.gif" width="30%" alt="Antigravity badge rotation">
  <img src="media/badge-codex.gif" width="30%" alt="Codex badge rotation">
</p>

### Share a badge

Share both sides of the DeepSeek badge to show the whale and its engraved inscription. You can change the name and title, or hide the date.

<p align="center">
  <a href="media/deepseek-share.png"><img src="media/deepseek-share.png" width="360" alt="DeepSeek badge share card with engraved reverse"></a>
</p>

*The screenshots and animation use demo data.*

## Which models used your tokens today?

Click the **token total** on the dashboard. In Overview, pick today, the last 7 or 30 days, or all time. Group by family to see how much you used ChatGPT, then select it for its trend, total and breakdown by model.

If you used GPT-6.3 Astra in both Codex and WorkBuddy, the model view combines their usage. Expand the row to see each app’s contribution and the original model IDs. Models without a known price still count toward usage. Doubao’s estimated output appears separately on its own page.

<p align="center">
  <a href="media/model-families.png"><img src="media/model-families.png" width="40%" alt="Today’s usage by model family"></a>
  <a href="media/model-series.png"><img src="media/model-series.png" width="40%" alt="ChatGPT total and share by model"></a>
</p>

## How to read output speed

The `tok/s` readout in the upper-left corner means output tokens per second. Hover for details, or click to open the chart.

- **Live output** shows recent response speeds and can be filtered by app. Some sources show an estimate as the reply arrives or calculate one after the reply finishes, using the output and timing data available.
- **Period averages** compare speeds over time. Only records with both output and elapsed time count toward the average. Token totals are available separately on the usage page.

<p align="center">
  <a href="media/output-speed.png"><img src="media/output-speed.png" width="880" alt="Live output chart on the left and period-average speeds on the right"></a>
</p>

## Sleep and display controls

The three shortcuts are at the bottom of the dashboard. The two keep-awake options default to off and reset when you quit LLMBar.

- **Keep awake with lid closed.** Keeps the MacBook running with the lid closed. Enabling it may require administrator authorization. Click again to restore the prior sleep setting.
- **Keep display on.** Prevents the screen from turning off when idle. Click again to restore idle display sleep.
- **Minimum brightness.** Fades the built-in display down while leaving the dashboard open. Click again to fade back up, use a keyboard brightness key, or use the built-in trackpad on supported MacBooks.

<p align="center">
  <a href="media/power-controls.png"><img src="media/power-controls.png" width="560" alt="Dashboard shortcuts for lid sleep, keeping the display on, and minimum brightness"></a>
</p>

## Download and install

**[Download the LLMBar V2.1.1 installer (PKG)](https://github.com/windycn/LLMBar/releases/download/v2.1.1/LLMBar-V2.1.1-arm64.pkg)** for Apple silicon Macs running macOS 15 or later.

1. Double-click the PKG and follow the installer. Open LLMBar from Applications, click its menu bar icon, then click **+** to add an account.
2. This release has not been notarized by Apple. If macOS cannot verify the developer, confirm you downloaded the installer from the link above. Open **System Settings → Privacy & Security**, find the blocked item and choose **Open Anyway**. [Apple’s installation guidance](https://support.apple.com/en-us/102445)
3. LLMBar checks for updates automatically. When a red dot appears on the dashboard icon, click it to review the update. Choose **安装更新** to install or **跳过这个版本** to dismiss this version’s reminder. Under **Settings → Software Update**, you can also check now or enable automatic download and installation.

**Install from Terminal or over SSH.** Run the following line on the target Mac. It downloads V2.1.1, checks its SHA-256 digest and installs it in Applications. At the password prompt, enter the target Mac administrator’s password.

```sh
(set -e; d=$(mktemp -d); cd "$d"; curl -fL --retry 2 -o LLMBar.pkg https://github.com/windycn/LLMBar/releases/download/v2.1.1/LLMBar-V2.1.1-arm64.pkg; echo "2bb28f70dab94a23c7985de9a1c7b4a7c2297e88024b518203ca62777a468478  LLMBar.pkg" | shasum -a 256 -c -; sudo /usr/sbin/installer -pkg LLMBar.pkg -target /; rm -f LLMBar.pkg; cd /; rmdir "$d")
```

## Send alerts to your iPhone with Bark

LLMBar can send Bark alerts for low quotas, new Codex reset cards, and WorkBuddy check-in results. Choose which events you want to receive in Settings.

1. [Install Bark from the App Store](https://apps.apple.com/us/app/bark-custom-notifications/id1403753865), open it on your iPhone, and allow notifications.
2. In Bark, open the **Server** tab. Under the default server’s usage example, tap **Copy** and choose **Copy Key**.
3. In LLMBar on your Mac, open **Settings → 手机推送 (Mobile Push)** and paste the device key. Click **保存并启用 (Save and Enable)**, then send a test and check your phone.

This version uses Bark’s hosted service at `https://api.day.app`. The Key help button shows illustrated steps. Keep your device key private. Bark also documents how to run its server independently.

[App Store](https://apps.apple.com/us/app/bark-custom-notifications/id1403753865) · [Bark documentation](https://bark.day.app/) · [Bark client](https://github.com/Finb/Bark) · [Bark server setup](https://github.com/Finb/bark-server)

## Data and support

Usage analytics, Honors progress, and share exports are processed on the Mac. Sign-in, quota checks, WorkBuddy check-ins, and optional push notifications contact their respective services.

For support, export and review a redacted diagnostic log from **Settings → Software Update**. Include the build, macOS version, and steps to reproduce in [Issues](https://github.com/windycn/LLMBar/issues). This repository hosts installers, documentation, and release notes.
