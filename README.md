# 取件码助手 - Android 版本

## 安装说明

这是一个Android WebView应用，加载本地的HTML文件。

## 如何获取APK文件

### 方法1：使用GitHub Actions自动编译（推荐）

1. 把这个文件夹上传到你的GitHub仓库
2. GitHub会自动运行Actions，编译APK
3. 在GitHub仓库的 Actions 页面下载编译好的APK

### 方法2：使用Android Studio编译

1. 安装Android Studio
2. 打开这个项目文件夹
3. 点击菜单：Build → Build Bundle(s) / APK(s) → Build APK(s)
4. 编译完成后，APK文件在：`app/build/outputs/apk/debug/app-debug.apk`

### 方法3：使用在线服务（最简单）

1. 访问 https://www.appsgeyser.com/
2. 选择 "HTML App"
3. 上传 `app/src/main/assets/www/PickupCodeApp.html` 文件
4. 填写应用名称：取件码助手
5. 点击生成，下载APK

## 项目结构

```
pickup-code-app-android/
├── app/
│   ├── src/main/
│   │   ├── assets/www/          # HTML文件放在这里
│   │   │   └── PickupCodeApp.html
│   │   ├── java/com/pickupcode/webapp/
│   │   │   ├── MainActivity.java       # 主Activity
│   │   │   └── PickupCodeApplication.java  # Application类
│   │   ├── res/
│   │   │   ├── layout/activity_main.xml  # 布局文件
│   │   │   └── values/strings.xml       # 字符串资源
│   │   └── AndroidManifest.xml          # 清单文件
│   └── build.gradle                    # 应用模块构建文件
├── build.gradle                        # 顶层构建文件
├── gradle/wrapper/gradle-wrapper.properties  # Gradle配置
├── gradlew.bat                         # Windows下运行Gradle的脚本
└── .github/workflows/android.yml      # GitHub Actions配置
```

## 注意事项

- 这个应用使用WebView加载本地HTML文件
- 所有数据保存在HTML的localStorage中
- 首次打开可能需要等待WebView加载
- 如果需要更新HTML内容，替换 `assets/www/PickupCodeApp.html` 即可

## 联系支持

如有问题，请参考HTML文件内的使用说明。
