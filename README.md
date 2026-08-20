# 间歇计时器

一个 macOS 原生悬浮工作/休息计时工具。

## 当前能力

- 始终置顶、不主动抢占输入焦点的悬浮窗口
- 冷启动进入“待开始”，避免登录后无人操作时误计时
- 工作与休息一键切换
- 连续工作超过 45 分钟后红色提醒
- 正常工作和休息计时时自动淡化，悬停后可用竖向滑杆调整透明度
- 今日总工作与总休息时长
- 锁屏和系统睡眠自动暂停
- 同一天退出并重新打开后继续记录，离线时间不计入
- 可选的 macOS 登录时自动启动
- SwiftData 本地历史记录、每日摘要和时间线
- 多桌面空间、全屏辅助显示和窗口位置记忆

## 系统要求

- macOS 14 或更高版本
- Apple Silicon 或 Intel Mac（交付产物为 Universal 2）

## 构建

```bash
./Scripts/build-app.sh
```

应用输出到 `dist/IntervalTimer.app`，并包含 Universal 2 可执行文件和完整 macOS App Icon。首次使用“登录时启动”前，请先将应用移动到 `/Applications`。

这是本地 ad-hoc 签名构建，正式分发前需要使用 Developer ID 签名并完成 Apple 公证。

## 测试

```bash
CLANG_MODULE_CACHE_PATH=.build/module-cache \
SWIFTPM_CUSTOM_CACHE_PATH=.build/swiftpm-cache \
swift test --disable-sandbox
```

数据默认保存在当前用户的 `Application Support/IntervalTimer` 目录，不会上传网络。
