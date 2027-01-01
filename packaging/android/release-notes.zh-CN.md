# Starling 0.9.4 简体中文社区版

基于 [上游 starling 分支的 f1a187f0](https://github.com/starling-client/starling/commit/f1a187f08476fd77fd866b426e273d811cc119e7)，采用 Sunrise 内核。此构建不是官方签名版，也不等同于官方 v0.9.4 标签。

- 将 [原汉化项目](https://github.com/lihua4706-dot/starling-zh-cn) 的启动器文案和中文字体迁移到 Sunrise，补充首启向导及设置翻译。部分界面仍可能显示英文。
- 多数 Android 手机选择 `arm64-v8a`。32 位 ARM 设备选择 `armeabi-v7a`，模拟器请按架构选择 `x86` 或 `x86_64`。
- Preview 采用调试签名，可能无法直接覆盖旧包。请先备份存档和配置，勿在未备份时卸载旧版。
- APK 不包含 Minecraft 游戏文件。
