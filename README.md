<div align="center">
  <h1>Nrfr</h1>
  <p>🌍 免 Root 的 SIM 卡国家码修改工具，让你的网络更自由</p>

  <p>
    <img src="https://img.shields.io/badge/platform-Android-3DDC84?logo=android" alt="Platform">
    <img src="https://img.shields.io/badge/Android-8+-3DDC84?logo=android" alt="Android Version">
  </p>

  <p>
      <img src="https://img.shields.io/github/stars/Ackites/Nrfr?style=flat" alt="Stars">
      <img src="https://img.shields.io/github/forks/Ackites/Nrfr?style=flat" alt="Forks">
      <img src="https://img.shields.io/github/issues/Ackites/Nrfr?style=flat" alt="Issues">
      <img src="https://img.shields.io/github/last-commit/Ackites/Nrfr?style=flat" alt="Last Commit">
      <a href="https://github.com/ytingone/Nrfr/releases/latest"><img src="https://img.shields.io/github/release/ytingone/Nrfr?style=flat" alt="Release"></a>
      <img src="https://img.shields.io/github/downloads/ytingone/Nrfr/total?style=flat" alt="Downloads">
      <img src="https://img.shields.io/github/license/Ackites/Nrfr?style=flat" alt="License">
      <img src="https://img.shields.io/badge/Follow-@actkites-1DA1F2?logo=x&style=flat" alt="Follow on X">
  </p>

  <div style="display: flex; justify-content: center; align-items: center; gap: 20px; margin: 20px 0;">
    <img src="docs/images/app.png" alt="Android 应用界面" width="220">
  </div>
   <br>
</div>

> 本分支仅维护和发布 [Android APK](https://github.com/ytingone/Nrfr/releases/latest)。桌面端快速启动工具（[nrfr-client](nrfr-client/)）已弃用，源码仅供参考。

Nrfr 是一款强大的 SIM 卡国家码修改工具，无需 Root 权限即可修改 SIM 卡国家码。本项目完全基于 Android 系统原生 API 实现，不依赖
Xposed、Magisk 等任何第三方框架，仅通过调用系统级接口实现功能。通过修改国家码，你可以：

- 🌏 解锁运营商限制，使用更多本地功能
- 🔓 突破某些区域限制的应用和服务
- 🛠️ 解决国际漫游时的兼容性问题
- 🌐 帮助使用海外 SIM 卡获得更好的本地化体验
- ⚙️ 解决部分应用识别 SIM 卡地区错误的问题

## 📱 使用案例

### 运营商配置优化

- 手机无法正确识别运营商配置
- 某些运营商特定功能无法使用
- 网络配置与当地运营商不匹配

### 运营商参数适配

- 运营商功能配置不完整
- 网络参数与运营商默认配置不匹配
- 运营商特定服务无法正常启用

### 漫游网络识别

- 漫游时运营商名称显示异常
- 网络配置与漫游地运营商不匹配
- 运营商特定功能无法使用

### TikTok 区域限制解除

- TikTok 网络错误
- 无法正常使用 TikTok 的完整功能

### Samsung Health 区域限制解除

- 无法通过 Samsung Health 的首次 SIM 卡检测
- 无法同步健康数据
- 无法正常使用 Samsung Health 的完整功能

你可以：

1. 使用 Nrfr 修改 SIM 卡国家码为支持的地区（如 JP、US 等）
2. 重新打开 TikTok，就可以正常使用了

## 💡 实现原理

Nrfr 通过调用 Android 系统级 API（CarrierConfigLoader）修改系统内的运营商配置参数，而**不是直接修改 SIM 卡**。这种实现方式：

- 完全在系统层面工作，不会对 SIM 卡本身进行任何修改或造成损坏
- 仅改变系统对 SIM 卡信息的读取方式
- 基于 Android 原生 API 实现，不依赖任何第三方框架（如 Xposed、Magisk 等）
- 通过 Shizuku 仅提供必要的权限支持
- 所有修改都是可逆的，随时可以还原

## ✨ 特性

- 🔒 安全可靠
   - 无需 Root 权限
   - 不修改系统文件
   - 不影响系统稳定性
   - 不会对 SIM 卡造成任何影响
- 🔄 功能完善
   - 支持随时还原修改
   - 支持双卡设备，可分别配置
   - 一次修改永久生效，重启后保持
- 🚀 简单易用
   - 自动检测 SIM 卡状态
   - 简洁优雅的用户界面
   - 轻量且高效，安装包体积小

## ⚠️ 注意事项

- 需要安装并启用 Shizuku
- 修改国家码可能会影响运营商服务，请谨慎操作
- 部分设备可能不支持修改国家码
- 如需还原设置，请使用应用内的还原功能

## 🚀 快速开始

1. 在手机上安装 [Shizuku](https://shizuku.rikka.app/zh-hans/download/)，按[官方指南](https://shizuku.rikka.app/zh-hans/guide/setup/)启动服务。
2. 从[本分支的 Releases 页面](https://github.com/ytingone/Nrfr/releases/latest)下载并安装 `nrfr-*.apk`。
3. 打开 Nrfr，按提示授予 Shizuku 权限。
4. 选择要修改的 SIM 卡，设置目标国家码并应用。需要还原时，请使用应用内的还原功能。

## 📦 构建 Android APK

使用 JDK 17、Gradle 8.9 和 Android SDK 34（Build Tools 34.0.0）。项目依赖隐藏 API，构建前请按 [CI 工作流](.github/workflows/build.yml) 的方式在独立的 SDK 目录中替换 Android 34 的 `android.jar`。

在仓库根目录执行以下命令：

```bash
gradle :app:assembleDebug
```

生成的 APK 位于 `app/build/outputs/apk/debug/app-debug.apk`。

在 GitHub Actions 中手动运行 **Build Android APK** 可下载调试版 APK。推送 `v*` 标签时，工作流会构建正式版 APK，签名并验证通过后，将 `nrfr-<标签>.apk` 发布到 GitHub Releases。

## 🤝 贡献

欢迎提交 Pull Request 和 Issue！在提交之前，请确保：

- 代码经过测试
- 遵循现有的代码风格
- 更新相关文档
- 描述清楚改动的目的和影响

## 📄 许可证

本项目采用 [Apache-2.0](LICENSE) 许可证。

## ⚠️ 免责声明

本工具仅供学习和研究使用。使用本工具修改系统设置可能会影响设备的正常使用，请自行承担风险。作者不对任何可能的损失负责。

## 💖 支持

如果你觉得这个项目有帮助：

- 在 X 上关注 [@actkites](https://x.com/intent/follow?screen_name=actkites)
- 给项目点个 Star ⭐
- 分享给更多的人

## ⭐ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=Ackites/Nrfr&type=Date)](https://star-history.com/#Ackites/Nrfr&Date)

## 🙏 鸣谢

- [Shizuku](https://shizuku.rikka.app/) - 感谢 Shizuku 提供的特权服务支持
