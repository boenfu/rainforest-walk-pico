# 漫步丛林 · Rainforest Walk

![雨林泥径旁的岩壁小瀑](docs/rainforest-walk.jpg)

《漫步丛林》是一段为 PICO 头显制作的 VR 雨林漫步体验。从清晨的倒木下出发，沿泥径走到小瀑布前，再穿过长满青苔的岩石夹道。绕过巨树板根，踩着落叶走过两段木桥，便回到出发的地方。

环路全长约 101.7 米，含 86.2 米泥径和 15.5 米木桥。按默认步速走一圈约需 2 分 22 秒。林中四分钟过一昼夜，停下来时天色仍会变化，雨也一直在下。

## 体验

- **扳机**　轻扣任一手柄的扳机开始漫步，再扣一次停下。
- **捏合**　允许手部追踪后，拇指与食指轻捏一次再松开即可切换行走与停留。
- **左摇杆**　前后推可以自行控制移动。坐着或站着都可以体验。
- **右摇杆**　向左推可以回拨时间，向右推可以快进。

## Android 构建

这是供 PICO Vibe Lab 构建的 Unity 6 导出工程。版本 V2.4.0，包名 `studio.muyu.rainforest.unity`。场景在 Blender 中建模，使用 Unity URP 和 Vulkan 渲染。工程保留了预编译的 ARM64 库和 Unity 数据，构建时跳过 IL2CPP 编译。

本地复现使用 Unity 6000.0.73f1 随附的 OpenJDK 17 和 Gradle 8.13，Android SDK 35、Build Tools 36.0.0、NDK 27.2.12479018。将 `ANDROID_PLAYER` 指向该版本的 `PlaybackEngines/AndroidPlayer` 目录。在仓库根目录运行以下命令。

```sh
export ANDROID_HOME="$ANDROID_PLAYER/SDK"
export ANDROID_SDK_ROOT="$ANDROID_HOME"
export JAVA_HOME="$ANDROID_PLAYER/OpenJDK"
"$JAVA_HOME/bin/java" -cp "$ANDROID_PLAYER/Tools/gradle/lib/gradle-launcher-8.13.jar" \
  org.gradle.launcher.GradleMain :launcher:assembleRelease
```

其他机器如需调整 Unity 工具路径，请在本地构建副本中处理。PICO Vibe Lab 在云端处理工具路径和发布签名。发布页的图片和视频由创作者平台独立上传，构建应用无需这些文件。

## 素材

自然声、扫描模型、贴图、海报和预览视频的来源、改动与各自许可见 [CREDITS.txt](CREDITS.txt)。鸟虫声改编音轨与含混音的预览视频按 CC BY-SA 3.0 提供。
