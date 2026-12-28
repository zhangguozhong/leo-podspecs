# Leo CocoaPods Specs

Aeris、LeoURN 和 Modora 的公开 CocoaPods Specs 索引，供 iOS 原生工程、React Native 和 Flutter 插件解析原生依赖。

## 配置 Podfile

```ruby
source 'https://github.com/zhangguozhong/leo-podspecs.git'
source 'https://cdn.cocoapods.org/'

platform :ios, '15.0'

# 按项目需要选择以下依赖
pod 'Modora'
pod 'AerisContracts', '= 0.26.0-preview.2'
pod 'Aeris/Core', '= 0.26.0-preview.2'
```

按需选择 `Aeris/UIKitContext`、`Aeris/Transports`、`AerisHost/Web`、`AerisHost/Unity`、`AerisHost/ReactNative` 或 `AerisHost/Flutter`。

RN/Flutter 插件通常由各自平台工具自动链接。使用 npm 包 `leo-urn` 时，`LeoURN` 和 `AerisRN` 由 RN 自动链接，Podfile 保留上面的源配置，不要重复声明其他来源的同名 Pod。URN 最低 iOS `15.1`，Swift 模块名为 `URN`。

Modora 支持独立使用或组合使用 Swift 模块管理、类型安全路由和服务注入。使用上方两个 source 后，在应用的 target 内声明 `pod 'Modora'` 即可。仅需模块、路由和服务时，改用 `pod 'Modora', :subspecs => %w[Module Router Service]`，可按需删减列表。共享契约和 UI 适配层也可通过 `Modora/Core`、`Modora/UIKit` 或 `Modora/SwiftUI` 接入。已有本仓库的本地索引时，请先同步索引再安装。详见 [Modora 接入指南](https://github.com/zhangguozhong/Modora#cocoapods)。

## 版本

| 组件 | 当前版本 |
|---|---|
| Modora | `1.0.0` |
| AerisContracts / Aeris / AerisHost | `0.26.0-preview.2` |
| LeoURN | `0.3.0-preview.1` |

更新依赖后执行 `pod install`，通过生成的 `.xcworkspace` 打开应用。

## 使用说明

- [Modora](https://github.com/zhangguozhong/Modora)
- [Aeris](https://github.com/zhangguozhong/aeris-sdk)
- [URN](https://github.com/zhangguozhong/leo-urn)
- [FlutterHull](https://github.com/zhangguozhong/flutter-hull)
