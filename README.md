# OpenSky · PICO Vibe Lab 构建工程

OpenSky 0.2.1 面向 PICO Space Pro。此目录是 Unity 导出的 Android Gradle 工程，用于 PICO Vibe Lab 云端构建。

- Unity 源码：[Dis-Able/opensky](https://github.com/Dis-Able/opensky)
- 源码版本：[dddcc4cf3df42dfa206febe2626ec5c98785b37d](https://github.com/Dis-Able/opensky/commit/dddcc4cf3df42dfa206febe2626ec5c98785b37d)
- 包名：`org.opensky.app`
- 工具链：Unity 6000.3.25f1、PICO XR、IL2CPP ARM64、Gradle 9.3.1、JDK 17、Android SDK 36

本机终验命令为 `./gradlew :launcher:assembleRelease`。Windows 使用 `.\gradlew.bat :launcher:assembleRelease`。本机需设置 `JAVA_HOME` 和 `ANDROID_HOME`，Unity 导出模板中的 SDK、NDK 和 JDK 路径供 Vibe Lab 云端适配。

工程已包含预编译的 IL2CPP 与对应的元数据。更新应用时应从同一个 Unity 版本重新导出并一起更新这两项。`.vibelab-prebuilt.json` 记录提交用的文件校验值。本机 APK 使用 Android 调试签名，分发签名由 Vibe Lab 生成。

OpenSky 自有代码采用 MIT。第三方影像、数据、字体和 SDK 适用各自的许可，见[源码仓库中的第三方声明](https://github.com/Dis-Able/opensky/blob/dddcc4cf3df42dfa206febe2626ec5c98785b37d/THIRD_PARTY.md)及应用内的「素材与鸣谢」。
