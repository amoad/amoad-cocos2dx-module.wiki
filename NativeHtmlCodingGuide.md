# ネイティブHTML広告 実装ガイド for Cocos2d-x Module

## 実装例
[NativeHtmlScene.cpp](https://github.com/amoad/amoad-cocos2dx-module/blob/master/AMoAdCocos2dxModuleDemo/Classes/NativeHtmlScene.cpp)

## デバッグ
> loadメソッドに以下のJSON文字列を渡すことで、広告の枠線を表示することができます。

<img width="160" height="284" src="https://github.com/amoad/amoad-native-ios-sdk/raw/master/docs/res/ScreenShot01D.png">

```c++
// DEBUG 枠線が表示されます
AMoAdNativeCocos2dxModule::load(
    sid, "ad01", 100, 300, 140, 120, 
    "{\"border\": \"dotted 2px #0000ff\"}");
```

## API

[Native HTML API](https://github.com/amoad/amoad-cocos2dx-module/blob/master/AMoAdCocos2dxModuleDemo/Classes/AMoAdNativeCocos2dxModule.h)

