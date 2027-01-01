# 下载 / Downloads

v2.3.0，支持 PCL2 2.99.0.0 / 2.99.0.1（常量开关形态）、2.99.1.0 / 2.99.1.1（开发者密钥判定形态）与 2.100.0.0（下载权限判定形态）；2.100.x 修补后离线账号同样可以使用下载功能。

## 文件

| 文件 | 说明 |
| --- | --- |
| `LauncherDownloadFix.exe` | 单文件版，双击即用，无需额外文件 |
| `LauncherDownloadFix-2.3.0-portable.zip` | 外置目录版，便于排障与回退 |
| `SHA256SUMS.txt` | 校验值 |
| `CHANGELOG.md` / `LICENSE` / `THIRD-PARTY-NOTICES.md` | 变更记录与许可 |

## 用法

1. 双击 `LauncherDownloadFix.exe` 打开界面，选择你的 `Plain Craft Launcher 2.exe`。
2. 先点“校验”确认识别为 PCL2 且可打补丁，再点“应用”。默认会生成 `.bak` 备份。
3. 需要还原时用“还原”，或命令行 `LauncherDownloadFix.exe "路径" --restore`。

命令行：

```text
LauncherDownloadFix.exe "D:\PCL\Plain Craft Launcher 2.exe" --verify
LauncherDownloadFix.exe "D:\PCL\Plain Craft Launcher 2.exe" --side-by-side --output D:\PCL\PCL-fixed.exe
LauncherDownloadFix.exe "D:\PCL\Plain Craft Launcher 2.exe" --restore
```

## 校验

```powershell
Get-FileHash .\LauncherDownloadFix.exe -Algorithm SHA256
```

二进制均为未签名构建，可能触发 SmartScreen 提示。仓库不分发 PCL2 / HMCL 本体，请自备启动器副本。
