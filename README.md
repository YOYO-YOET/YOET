# YOET

> 幻实验室（HuanLab Engine）把 Android 设备监控和调优放在同一界面。可以对照温度、CPU 负载和实际刷新率，为不同应用设置性能与后台策略。通过 Shizuku 修改设置后，控制台会重新读取系统值，方便核对哪些调整已生效、哪些需要回退。  
> HuanLab Engine · An Android device tuning console

[中文](#中文) · [English](#english)

**版本 / Version:** 1.2.2 (4)  
**包名 / Package:** `com.huanlab.engine`  
**系统 / Android:** 8.0+ (minSdk 26 / targetSdk 35)  
**大小 / Size:** ~11.6 MB  
**下载 / Download:** [YOET_1.2.2.apk](./YOET_1.2.2.apk)  
**SHA-256:** `85ca7f6a44aa17ce8022fbc6a98394a30db2809ed13841df7a2077a3eb683336`

---

## 中文

### 简介

YOET（HuanLab Engine，应用内也称「幻实验室」）是一个面向 Android 设备的调优控制台。它把设备状态监控、性能模式、刷新率、应用级方案和后台管控集中到一套界面里，通过 Shizuku 以 shell / root 身份执行系统操作，并在操作后回读实际值做一致性检查。

它的目标不是「跑分」，而是让每一项调整都有明确的当前值、来源和回滚方式：能读到的数据显示真实来源，读不到的项目显示「—」，不会用估算值冒充真实数据。

### 功能

- **设备状态监控**：
  - CPU 使用率：`dumpsys cpuinfo` 两次采样差值；
  - CPU 频率：`/proc/cpuinfo`、`scaling_cur_freq` 等内核/硬件报告值；
  - 内存：`/proc/meminfo`；
  - 温度：thermal zone 与 `ThermalStatus`，区分传感器来源；
  - 刷新率：`Display.getMode().refreshRate` 与系统请求值。
- **性能控制**：切换固定性能模式、调整省电策略和动画缩放，修改系统刷新率；执行后读取实际值检查是否生效。
- **应用级方案**：为指定应用保存性能与刷新率方案；当该应用进入前台时自动下发，离开后可恢复。
- **应用管控**：批量或逐个锁定后台应用，通过 AppOps 限制后台运行与唤醒锁，并设置受限待机桶；解锁时按保存的原值恢复。它不是彻底冻结进程。
- **Doze 白名单**：通过 `deviceidle whitelist` 把应用加入或移出电池优化白名单。
- **性能悬浮窗**：前台服务展示实时采样数据，可随时开关。
- **诊断与自检**：检查 Shizuku 安装、运行、授权和版本状态，探测 ROM 与系统能力，显示执行记录，并导出不含凭据的诊断报告。
- **一致性与回滚**：记录原始状态，支持一键恢复；对无法确认的结果给出明确的状态，而不是假设成功。

### 能力与前置条件

| 功能 | 需要 |
|---|---|
| CPU / 内存 / 刷新率实时监控 | 无额外权限 |
| 温度与热状态 | 系统 thermal 节点可读时显示真实值，否则显示「—」 |
| 性能模式 / 刷新率 / 动画缩放 | Shizuku 已运行并授权 |
| 应用方案自动切换 | 「使用情况访问」权限 + Shizuku |
| 后台管控（AppOps / 待机桶） | Shizuku |
| Doze 白名单 | Shizuku |
| 性能悬浮窗 | 「显示在其他应用上层」权限 |
| 诊断报告导出 | 存储权限 |

### 使用方法

1. 安装 APK。
2. 安装并启动 Shizuku，按提示把权限授予 YOET。
3. 授予「使用情况访问」和「显示在其他应用上层」权限。
4. 打开首页查看设备当前状态、Shizuku 状态和刷新率；首次使用建议先看自检页。
5. 按需操作：
   - **性能模式**：选择均衡/性能等模式，观察执行结果与实际值；
   - **刷新率**：选择目标刷新率，应用后检查回读值；
   - **应用方案**：添加应用并设置性能/刷新率，之后切到该应用时会自动应用；
   - **应用管控**：选择应用锁定或解除，或使用批量操作；
   - **悬浮窗**：授权后开启性能悬浮窗。
6. 如果调整结果不符合预期，使用一键恢复回到记录的原状态。

### 安全与回滚

- 应用管控会记录每个应用原来的 AppOps 和待机桶值，解除锁定时按记录恢复。
- 修改性能模式、刷新率、动画缩放前不会强制改变不可读的状态；执行结果会显示系统回读值。
- 一键恢复用于批量还原应用管控和方案设置；不同 ROM 对系统命令的支持存在差异，建议先在自检页确认能力。
- 后台管控不等同于强制停止或冻结，它影响后台运行、唤醒锁和待机桶，可能改变通知、同步、定位和音乐播放行为。

### 常见问题

**Q：首页显示 Shizuku 未就绪怎么办？**  
A：先确认 Shizuku 已安装并启动，再检查是否已给 YOET 授权；可以在自检页查看具体状态并重新检测。

**Q：温度或 CPU 频率显示「—」？**  
A：对应系统节点或接口不可读。应用不会用估算值填充，换一个可读的来源或 ROM 后才能显示真实值。

**Q：为什么修改刷新率后没有变化？**  
A：部分系统会覆盖应用的刷新率设置，或需要特定模式/应用才生效。执行后请查看回读的实际值。

**Q：锁定应用后通知收不到？**  
A：这是后台管控的正常影响。解除锁定并按记录恢复原值后再观察；必要时应把应用加入 Doze 白名单。

**Q：会修改系统文件或需要 Root 吗？**  
A：大部分操作通过 Shizuku 的 shell 权限执行；Shizuku 以 root 运行时才具备 root 能力。应用不会替换系统文件。

### 权限说明

| 权限 | 用途 |
|---|---|
| `moe.shizuku.manager.permission.API_V23` | 通过 Shizuku 执行系统命令和探测 |
| `PACKAGE_USAGE_STATS` | 识别前台应用，触发应用方案 |
| `SYSTEM_ALERT_WINDOW` | 性能悬浮窗 |
| `QUERY_ALL_PACKAGES` | 列出可添加方案的应用 |
| `MANAGE_EXTERNAL_STORAGE` | 导出诊断报告等文件 |
| `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_SPECIAL_USE` | 悬浮窗和采样服务保持运行 |

### 版本信息

- 版本：1.2.2（versionCode 4）
- 包名：`com.huanlab.engine`
- APK：`YOET_1.2.2.apk`
- APK 大小：11,595,589 字节（约 11.6 MB）
- SHA-256：`85ca7f6a44aa17ce8022fbc6a98394a30db2809ed13841df7a2077a3eb683336`

### 使用提示

- 修改性能模式、刷新率、动画缩放和后台策略可能影响续航、通知、同步和定位；请在了解后果后使用，并保留一键恢复手段。
- 本仓库提供编译好的 APK 与说明，不包含源代码。

---

## English

### Overview

YOET (HuanLab Engine, also shown as "幻实验室" inside the app) is a device tuning console for Android. It brings device monitoring, performance modes, refresh rate control, per-app profiles, and background management into one interface. Privileged operations are executed through Shizuku as shell/root, and results are read back from the system to verify what actually changed.

The goal is not benchmark scores but transparency: every adjustment shows the current value, its source, and a way to roll back. Values that cannot be read are shown as "—" instead of being replaced with estimates.

### Features

- **Live device monitoring**:
  - CPU usage: deltas from two `dumpsys cpuinfo` samples;
  - CPU frequency: kernel/hardware-reported values from `/proc/cpuinfo`, `scaling_cur_freq`, etc.;
  - memory: `/proc/meminfo`;
  - thermal: thermal zones and `ThermalStatus`, with sensor source labels;
  - refresh rate: `Display.getMode().refreshRate` and the system-requested value.
- **Performance control**: toggle fixed performance mode, adjust battery-saver policy and animation scales, and set system refresh rate; results are verified by reading the actual value back.
- **Per-app profiles**: save performance and refresh-rate settings per app; apply them when the app comes to the foreground and restore when it leaves.
- **App control**: lock/unlock background behavior in bulk or individually using AppOps for background execution and wake locks plus a restricted standby bucket; unlocking restores the saved original values. This is not a hard process freeze.
- **Doze whitelist**: add/remove apps from the battery optimization whitelist via `deviceidle whitelist`.
- **Performance overlay**: a foreground service shows live samples and can be toggled at any time.
- **Diagnostics**: checks Shizuku installation, service, authorization, and version; probes ROM/system capabilities; shows execution history; and exports a report without credentials.
- **Consistency and rollback**: original state is recorded, one-tap restore is available, and unverifiable results are reported as such rather than assumed successful.

### Capabilities and requirements

| Feature | Requires |
|---|---|
| CPU / memory / refresh-rate monitoring | No extra permission |
| Thermal / thermal status | Shown when system thermal nodes are readable; otherwise "—" |
| Performance mode / refresh rate / animation scale | Shizuku running and authorized |
| Automatic per-app profiles | Usage access + Shizuku |
| Background control (AppOps / standby bucket) | Shizuku |
| Doze whitelist | Shizuku |
| Performance overlay | "Display over other apps" permission |
| Diagnostic report export | Storage permission |

### Getting started

1. Install the APK.
2. Install and start Shizuku, then grant permission to YOET.
3. Grant Usage Access and Display over other apps.
4. Open the home screen to see device state, Shizuku status, and refresh rate; check the self-test page first.
5. Use the features as needed:
   - **Performance mode**: choose balanced/performance and inspect the result and actual values;
   - **Refresh rate**: pick a target rate and verify the read-back value;
   - **Per-app profiles**: add an app and its performance/refresh settings; they apply when the app is in the foreground;
   - **App control**: lock/unlock apps individually or in bulk;
   - **Overlay**: enable the performance overlay after granting permission.
6. If a change is not what you want, use one-tap restore to return to the recorded original state.

### Safety and rollback

- App control records the original AppOps and standby bucket for each app and restores them when unlocked.
- Performance, refresh rate, and animation changes are not forced when the original state is unreadable; the UI shows the system read-back value.
- One-tap restore reverts app control and profile changes in bulk. System command support differs between ROMs; check the self-test page first.
- Background control is not a hard freeze: it affects background execution, wake locks, and standby buckets, and can change notifications, sync, location, and music playback.

### FAQ

**Q: The home page says Shizuku is not ready.**  
A: Make sure Shizuku is installed and running, and that YOET has been granted permission. The self-test page shows the exact state and can re-check it.

**Q: Why do temperature or CPU frequency show "—"?**  
A: The corresponding system node or API is not readable. The app does not fill in estimates; a readable source is required for real values.

**Q: Refresh rate did not change after applying.**  
A: Some ROMs override app refresh-rate settings, or the change only applies in specific modes/apps. Check the read-back value after applying.

**Q: I lost notifications after locking an app.**  
A: That can be a normal effect of background control. Unlock the app to restore its recorded values, and consider adding it to the Doze whitelist if needed.

**Q: Does it modify system files or require root?**  
A: Most operations run through Shizuku with shell privileges; root capabilities are available only if Shizuku itself runs as root. The app does not replace system files.

### Permissions

| Permission | Purpose |
|---|---|
| `moe.shizuku.manager.permission.API_V23` | Execute system commands and probes through Shizuku |
| `PACKAGE_USAGE_STATS` | Detect the foreground app and trigger profiles |
| `SYSTEM_ALERT_WINDOW` | Performance overlay |
| `QUERY_ALL_PACKAGES` | List apps for profiles |
| `MANAGE_EXTERNAL_STORAGE` | Export diagnostic reports and files |
| `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_SPECIAL_USE` | Keep overlay and sampling services running |

### Build information

- Version: 1.2.2 (versionCode 4)
- Package: `com.huanlab.engine`
- APK: `YOET_1.2.2.apk`
- APK size: 11,595,589 bytes (~11.6 MB)
- SHA-256: `85ca7f6a44aa17ce8022fbc6a98394a30db2809ed13841df7a2077a3eb683336`

### Usage notes

- Changing performance mode, refresh rate, animation scales, and background policy can affect battery life, notifications, sync, and location. Use with understanding and keep one-tap restore available.
- This repository provides the compiled APK and documentation only; source code is not included.

---

> 功能说明基于 APK 解包信息整理，未修改应用二进制。 / Feature descriptions are based on APK inspection; the app binary is unmodified.
