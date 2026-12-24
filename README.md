# 贪吃蛇 安卓版

## 方法一：GitHub 在线打包（不用装软件，建议用电脑）
1. 在 github.com 新建一个仓库
2. 解压本压缩包，把 snake-android 文件夹里面的全部内容上传到仓库根目录
   （要包含隐藏文件夹 .github；如果网页上传漏掉了它，就在网页上
   新建文件 .github/workflows/apk.yml 并粘贴内容）
3. 打开仓库的 Actions 页，等 Build APK 运行成功
4. 进入这次运行，在 Artifacts 处下载 snake-apk，解压得到 app-debug.apk
5. 传到手机安装，按提示允许“安装未知应用”

## 方法二：Android Studio
打开 snake-android 文件夹，菜单 Build > Build APK(s)。

这是调试版 APK，适合自己安装，不能直接上架应用商店。
