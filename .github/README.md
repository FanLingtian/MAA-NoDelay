# MAA-NoDelay

基于 [MaaAssistantArknights（MAA）](https://github.com/MaaAssistantArknights/MaaAssistantArknights) 的个人修改版：为「启动 MAA 后自动运行任务 / 自动拉起模拟器前的 10 秒倒计时」增加一个可关闭的设置开关。

> [!IMPORTANT]
> **当前兼容的最新版本：MAA v6.23.3（Windows x64）**
>
> 补丁包只适用于对应版本。旧版本的补丁包见 [Releases](https://github.com/FanLingtian/MAA-NoDelay/releases)，其他版本请按下文「迁移到新版本」自行重新编译。

## 与官方版本的区别

「设置 → 启动设置」中新增复选框 **自动运行前显示 10 秒倒计时**：

- **勾选（默认）**：与官方行为一致，启动后弹出可取消的 10 秒倒计时。
- **取消勾选**：跳过倒计时，直接自动运行任务 / 启动模拟器（或 PC 客户端）。

开关值保存在当前配置的 `gui.json`（`StartUpSettings.StartupAutoRunCountdown`）中。其余功能与官方版本完全一致。

## 给已安装的 MAA 打补丁

适用于已安装官方 **v6.23.3 x64** 的用户。补丁只替换 GUI 程序集 `MAA.dll`，会自动备份原文件。

1. 从 [Releases](https://github.com/FanLingtian/MAA-NoDelay/releases/tag/v6.23.3-nodelay) 下载 `MAA-NoDelay-v6.23.3-x64.zip` 并解压。
2. 退出 MAA。
3. 在解压出的目录中执行（将路径换成你的 MAA 安装目录）：

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\apply.ps1 -InstallDir "<你的 MAA 安装目录>"
   ```

4. 启动 MAA，在「设置 → 启动设置」中找到新开关。

还原为官方文件：

```powershell
powershell -ExecutionPolicy Bypass -File .\restore.ps1 -InstallDir "<你的 MAA 安装目录>"
```

> [!WARNING]
> 官方自动更新会覆盖 `MAA.dll`，补丁随之失效。更新后请下载对应新版本的补丁包重新应用；**不要用旧版本补丁包的 `restore.ps1` 还原**，否则会把 GUI 退回旧版本。

## 从源码编译

需要 .NET 10 SDK。版本号须与已安装的 MAA 一致（以 v6.23.3 为例），否则程序会被识别为开发版。后三个 `-p` 参数用于避免把本机路径编进 `MAA.dll`：

```powershell
dotnet restore src/MaaWpfGui/MaaWpfGui.csproj -p:Platform=x64
dotnet publish src/MaaWpfGui/MaaWpfGui.csproj --no-restore -c Release -p:Platform=x64 `
  -p:Version=6.23.3 -p:FileVersion=6.23.3 -p:AssemblyVersion=6.23.3 -p:InformationalVersion=v6.23.3 `
  -p:ContinuousIntegrationBuild=true -p:DebugType=none -p:DebugSymbols=false `
  -o build/patch-publish
```

产物 `build/patch-publish/MAA.dll` 即为补丁文件。

## 迁移到新版本

改动集中在一个提交中，可直接移植到官方新版本：

```powershell
git fetch upstream --tags
git switch -c feat/startup-countdown-toggle-vX.Y.Z vX.Y.Z   # 官方发布标签
git cherry-pick 649d55af6b   # 倒计时开关提交
```

然后按「从源码编译」重新生成 `MAA.dll`，并同步更新本文的兼容版本号。

## 许可与致谢

本项目遵循上游的 [AGPL-3.0](../LICENSE) 许可。全部功能归功于 [MAA 官方团队与贡献者](https://github.com/MaaAssistantArknights/MaaAssistantArknights)；官方说明见根目录 [README.md](../README.md)。
