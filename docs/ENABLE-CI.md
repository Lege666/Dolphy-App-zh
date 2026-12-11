# GitHub Actions 自动打包

> **状态：已启用 ✅**（2025-12-11）。`main` 上已有 `.github/workflows/build.yml`，首次运行 Build #2 已成功，产物见 [Releases](../../releases)。
>
> 以后怎么用：改完代码 push 到 `main` 即自动出包；也可以到 [Actions → Build Dolphy ZH APK](../../actions/workflows/build.yml) 点 **Run workflow** 手动构建。

## （历史记录）当初启用时的操作步骤

> 为什么需要手动一步？GitHub 有一项硬性安全策略：**任何没有 `workflow` 权限的令牌（包括 OAuth、SSH Deploy Key）都无法创建或修改 `.github/workflows/` 下的文件**，这是为防止恶意应用篡改 CI 窃取密钥。因此自动打包的 workflow 文件需要你在网页上创建一次。

## 操作步骤

1. 打开这个链接（文件名已预填）：
   https://github.com/Lege666/Dolphy-App-zh/new/main?filename=.github/workflows/build.yml
2. 把本仓库 `docs/build-workflow.yml` 的**全部内容**复制粘贴进去
3. 点 **Commit changes**

完成后，每次 push 代码到 `main`，GitHub 会自动：
- 用 JDK 17 + Android SDK 36 编译 `assembleRelease`
- 产出 APK 上传为 Actions Artifact（保留 90 天）
- 自动发布到 Releases（带版本号 tag）

当前已手动构建的成品：见 [Releases](../../releases)。

---

## 替代方案：本地一键打包

如果不想用 Actions，可在本地构建（需 JDK 17 + Android SDK 36）：

```bash
# Linux / macOS
./gradlew assembleRelease
# Windows
.\gradlew.bat assembleRelease
```

产物：`app/build/outputs/apk/release/app-release.apk`
