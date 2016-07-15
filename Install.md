# Cocos2d-x Module 導入ガイド

## 概要

### はじめに
AMoAd Cocos2d-x Module（以下、モジュール）を適用することで、
Cocos2d-xアプリにAMoAdネットワークの広告を
表示することが可能になります。

> 広告の表示に必要なAMoAd SDKはこのリポジトリに同梱されています。

### 対象サービス

| サービス | 種類 | サイズ |
|:---|:---|:---|
| インライン広告 | 画像、HTML | 320×50、320×100、300×250、728×90 |
| インタースティシャル広告 | 画像、動画 | 300x250 |
| ネイティブ広告 | NativeHTML | 可変 |

## ダウンロード

[ZIPをダウンロード](https://github.com/amoad/amoad-cocos2dx-module/archive/master.zip)

## モジュールの適用手順
以下の手順でモジュールをCocos2d-xアプリに適用します。

### iOS

#### 1. Xcodeプロジェクトを出力する
#### 2. ATS (App Transport Security) を抑制する
<!--
-->
info.plist<br />
<img width="640" src="https://github.com/amoad/amoad-ios-sdk/wiki/Images/iOS9_ATS_Arbitrary.png" />

info.plist (ソースコード表示)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <!-- 省略 -->
  <key>NSAppTransportSecurity</key>
  <dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
  </dict>
</dict>
</plist>
```

#### 3. AMoAdCocos2dxModuleDemoフォルダ以下のファイルを次のとおりコピーする

```
Classes/AMoAdCocos2dxModule.h 
    → /Your Project/Classes/AMoAdCocos2dxModule.h

Classes/AMoAdNativeCocos2dxModule.h 
    → /Your Project/Classes/AMoAdNativeCocos2dxModule.h

proj.ios_mac/AMoAdModule/全ファイル
    → /Your Project/proj.ios_mac/AMoAdModule/

proj.ios_mac/AMoAdSdk/全ファイル
    → /Your Project/proj.ios_mac/AMoAdSdk/
```

#### 4. コピーしたファイルをXcodeに追加する

<!--
<img width="640" src="docs/res/ScreenShot04.png">
-->

#### 5. 関連フレームワークの追加

TargetのLinked Frameworks and Librariesに、＋ボタンで以下のライブラリを追加する。

| Name | Status |
|:---|:---|
| AdSupport.framework | Required |
| ImageIO.framework | Required |
| StoreKit.framework | Required |
| AVFoundation.framework | Required |
| CoreMedia.framework | Required |

#### 6. リンクオプションの追加

1. TargetのBuild Settingsタブを開き、LinkingカテゴリのOther Linker Flagsに「-ObjC」を設定する

### Android

#### Android Studio
1. AndroidStudioで「AMoAdCocos2dxModuleDemo/pro.android-studio」プロジェクトを開く
2. cocosコマンドでデモアプリを起動する

`$proj.andorid-studio> cocos run -p android --android-studio`

#### Eclipse
1. Eclipseで「libcocos2dx」をインポートする
2. Eclipseで「google-play-services_lib」をインポートする
3. Eclipseで「AMoAdCocos2dxModuleDemo」をインポートする
4. cocosコマンドでデモアプリを起動する

`$proj.andorid> cocos run -p android`