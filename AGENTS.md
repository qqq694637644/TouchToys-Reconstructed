# AGENTS.md — TouchToys-Reconstructed 开发交接

> 本文件位于 Git 仓库根目录，与 `TouchToys.sln`、`README.md` 同级，适用于本仓库及其子目录。面向 GPT-6 / Codex 等开发代理。交接基线：2026-11-28。历史测试与本机状态只是参考，执行新任务前以实际源码、Git、构建产物和设备状态为准。

## 1. 项目定位与开发约定

- 本项目是原 TouchToys 0.8.54.0 Windows 应用的独立反编译重建版，不是原作者公开源码。目标是在尽量保留原功能与交互的前提下持续修复、维护和开发。
- 技术栈：C# 12、.NET 8、WinUI 3、Windows App SDK 1.8，包含 WPF/Windows Forms 及 Win32 互操作。目标框架 `net8.0-windows10.0.22621.0`，支持 x64、ARM64，采用 MSIX 打包。
- 构建工具使用 .NET 10 SDK（`global.json` 指定 10.0.100，允许最新 feature band），运行与测试仍需要 .NET 8。
- **统一使用 PowerShell 7（pwsh），不要改用 Windows PowerShell 5.1。** 用户明确要求如此。本机曾使用 pwsh 7.7.0。
- 用户沟通采用中文；优先给出实际排查、修改、验证结果，而不是反复提出方案。已授权的任务执行到底；有真实阻塞时明确说明。显式选择意图确认流程时先确认再执行。
- 不主动进行大规模重构、重写原有功能、全局压制编译警告或替换用户配置。先定位问题，再做最小必要修改及回归测试。
- 仓库尚无明确开源许可证；公开可见不代表可以任意复用或重新分发源码、资源和原始安装包。

## 2. 接手时先检查

所有相对路径均以**本 Git 仓库根目录**为基准，不需要访问上级工作区才能理解项目。先阅读 `README.md` 与相关源码；按任务选择性阅读 `docs/FUNCTION_PARITY.md`、`docs/REVERSE_ENGINEERING.md`，不要一次加载全部源码。

```powershell
git status --short --branch
git log -5 --oneline
git remote -v
dotnet --info
```

涉及远端维护时，再使用 `git fetch origin`、`gh pr list`、`gh pr view` 等确认实时状态。不要输出凭据或令牌。关键原生命令执行后检查 `$LASTEXITCODE`；不能因最后一个命令成功就判定整个操作通过。

## 3. 源码地图

主要源码在 `src/TouchToys/`。以下目录中的文件名均相对于仓库根目录。

| 路径 | 职责与定位入口 |
| --- | --- |
| `TouchToys.sln` / `global.json` | 解决方案与构建 SDK 约束 |
| `src/TouchToys/TouchToys.csproj` | 应用目标框架、RID、NuGet、资源配置 |
| `src/TouchToys/TouchAssistant/App.cs` | 主生命周期、功能协调、托盘、启动参数及内置测试；文件较大，按方法名搜索 |
| `src/TouchToys/TouchAssistant.Core/` | 手势识别、几何、触控板算法等可独立回归的逻辑 |
| `src/TouchToys/TouchAssistant.Native/` | 原生输入、全局多指、触控转发、悬浮球、环形菜单、虚拟触控板/Dial/手柄等 |
| `src/TouchToys/TouchAssistant.Models/` | 设置、配置档案、动作、序列化；重点 `Settings.cs`、`SettingsStore.cs` |
| `src/TouchToys/TouchAssistant.Services/` | 动作服务、系统集成、诊断、字体兼容、启动注册 |
| `src/TouchToys/TouchAssistant.UI/` | 设置窗口、控制中心等 UI |
| `src/TouchToys/Package/` | 生产/CI MSIX 清单；分别为 `AppxManifest.xml`、`AppxManifest.CI.xml` |
| `src/TouchToys/app.manifest` | EXE 清单，含 UIAccess 声明；文件很大，只提取所需 XML 节点 |
| `src/TouchToys/App.xaml` / `App.xbf` | 应用级资源；大部分 UI 在 C# 中实现 |
| `src/TouchToys/TouchToys.Localization.tsv` | 本地化文本资源 |
| `tests/TouchToys.RegressionTests/` | 确定性回归测试 |
| `scripts/` | 构建 MSIX、冒烟测试、CI 安装辅助脚本 |
| `.github/workflows/windows-ci.yml` | CI：Windows 2022/2025 测试及 x64/ARM64 打包 |
| `tools/XbfCompiler/` / `docs/` | XBF 工具、反编译恢复过程及功能等价性记录 |
| `artifacts/` | 本地构建、签名和测试产物（忽略项），不是源码或正式发布记录 |

### 功能定位速查

- 手势和多指：`GlobalTouchGestures.cs`、`MultiTouchRecognizer.cs`、`RelayIntegrationTest.cs`；输入转发、边缘识别、触控板和虚拟手柄分别位于 Native/Core 对应类。
- 环形菜单：`FloatingBall.cs`、`WheelDrawing.cs`、`Settings.cs` 和 `App.cs`。文字/图标异常先检查 `IconFontResolver.cs` 及模型中的默认值、迁移逻辑。
- 开机启动：`TouchAssistant.Services/StartupRegistration.cs`，`TouchAssistant.UI/SettingsWindow.cs`，`TouchAssistant/App.cs`，以及两个 MSIX 清单。此处三个文件名相对于 `src/TouchToys/`。
- 控制中心、虚拟触控板、Dial、快捷 Ark、任务切换器：按对应功能类名搜索；详细映射见 `docs/FUNCTION_PARITY.md`。
- 真实用户设置位于 `%LOCALAPPDATA%\TouchAssistant\settings.json`，不是仓库内的测试数据。测试不要覆盖真实设置。

## 4. 构建与回归

从仓库根目录使用 pwsh 运行。先确认本机同时具备 .NET 10 SDK、.NET 8 运行时及 Windows SDK；Git 是否已经 commit 不影响本地源码编译。

```powershell
dotnet build .\TouchToys.sln -c Release
dotnet run --project .\tests\TouchToys.RegressionTests\TouchToys.RegressionTests.csproj -c Release -r win-x64
.\scripts\Build-Msix.ps1 -Architecture x64 -Configuration Release -CiManifest
.\scripts\Build-Msix.ps1 -Architecture arm64 -Configuration Release -CiManifest
```

- 正式生产清单打包时去掉 `-CiManifest`。输出 `artifacts/TouchToys-Reconstructed-<arch>.msix`。脚本会重建对应 publish/layout 并覆盖该 MSIX；如果已有需要保留的签名包，先备份。
- 本机历史上 .NET 10 SDK 位于 `$env:USERPROFILE\.dotnet`，系统 .NET 8 host 位于 `C:\Program Files\dotnet\dotnet.exe`。遇到 SDK/运行时不匹配，先查 `Get-Command dotnet`、`dotnet --list-sdks` 和 `dotnet --list-runtimes`；不要永久修改 PATH。若测试已编译但无法启动，可在确认目标 DLL 存在且与当前源码一致后，用含 .NET 8 runtime 的 host 执行它。
- 打包依赖 Windows SDK 的 `mt.exe`、`makeappx.exe`，本机之前缓存于 `artifacts/uiaccess-toolchain`。优先检查工具是否可用，必要时仅在当前进程内设置 SDK 查找路径。
- 以当前 `Build-Msix.ps1` 为准：它发布原始 `App.xaml` 文本资源、复制资源索引并打包；旧 README 中关于打包自动替换 XBF 的描述可能滞后。不要未经验证恢复历史 XBF 流程或修改生成代码。
- `--smoke-test`、`--touch-smoke`、`--capture-ui`、`--v086-smoke`、`--v087-smoke`、`--v088-smoke` 等入口可在 `App.cs` 查询。测试输出目录通过 `TOUCHTOYS_TEST_OUTPUT_DIR` 设置，常见报告为 `smoke-test.json`、`touch-smoke.txt`、`v08x-targeted-test.json`。
- 冒烟脚本可能结束运行中的 TouchToys、清空输出目录，并使用不适用于签名 UIAccess EXE 的直接启动方式。执行前读脚本。勿在日常使用的 Windows 设备直接运行 `Install-CI.ps1`（该脚本会更改证书及开发部署设置，且含 Windows PowerShell 5.1 路径）。

## 5. UIAccess、签名和真实设备验证

**生产包与 CI 包不能混为一谈。**

- 生产 EXE 清单使用 `asInvoker` + `uiAccess=true`，MSIX 声明 `runFullTrust`、`uiAccess`、`unvirtualizedResources`。必须保留真实需要的 UIAccess 功能，不能为通过测试随意关闭。
- CI 通过独立清单移除 UIAccess，并在构建过程中嵌入 `uiAccess=false`；上传的是未签名 MSIX。CI 绿色不能证明真实 UIAccess、触摸转发或开机启动正常。
- 曾发现 .NET SDK 生成的 EXE 清单覆盖了原始 UIAccess 请求；`Build-Msix.ps1` 已增加 `mt.exe` 重新嵌入所选清单的步骤。修改打包流程后，检查最终 EXE 的内嵌清单，不要只读源文件。
- 签名设备测试应验证 Authenticode、MSIX 包清单、实际已安装版本、进程权限令牌及功能结果。UIAccess 进程直接 `Start-Process` 可能返回 Win32 740；已有应用激活接口路径可作为验证参考。不要修改系统安全策略来掩盖启动错误。
- 本机已验证过签名开发测试包的 `TokenUIAccess=1`、跨进程合成 2/3/4 指触控转发（9 down / 9 up）和 v086/v087/v088 定向测试。这些是历史的合成测试，不等价于物理手指、所有高权限窗口或 ARM64 实机验证。
- 实机环境为 Surface Pro 7（Windows 10 22H2，x64，历史记录）；设备测试前核对实际环境。物理多指手势、摄像头、部分 Shell 集成与 ARM64 真机行为仍需按功能验收。

## 6. 当前基线与已经处理的问题

2026-11-28 检查：`main` 与本地 `origin/main` 指向 `e6e04ae`，仓库此前为干净工作树；生产包版本为 **0.8.54.8**。这些不是永久固定值，接手后重新核实。

仓库：https://github.com/qqq694637644/TouchToys-Reconstructed

| 历史记录 | 内容 |
| --- | --- |
| `4a6600f`、`68c346b` | 默认环形菜单标签与回归测试修复 |
| `3ab06e7`、`3bb88a3` | Windows 10/11 图标字体解析、缺失字体/字形兼容及设置迁移 |
| `042b02e` / PR #1 | 生产 MSIX UIAccess 清单嵌入、启动注册、跨进程 relay 测试修复 |
| `e6e04ae` / PR #2 | WinUI 3 主 Application 与 startupTask 运行模型一致化，构建时校验，CI 改为 pwsh |
| 回归证据 | `artifacts/startup-runtime-behavior-regression-machinehost.log`：26 passed, 0 failed（历史结果） |

PR #1、#2 已合并；历史 CI 中 Windows 2022、Windows 2025 的回归及 x64、ARM64 打包均通过。新改动必须重新测试，不要复用旧 PASS 作为当前验收结果。

## 7. 自启动故障的交接结论（不要重复折腾）

用户最终决定：**不继续重构 MSIX/UIAccess 自启动架构，采用现有计划任务解决当前电脑的自动启动。** 除非用户重新明确提出要求，否则不要再次拆分进程、替换签名方案或删除已有任务。

- 源码中的 `StartupRegistration.cs` 对 MSIX 使用 Windows `StartupTask`（TaskId：`TouchToysStartup`），非打包版本使用 HKCU Run；设置与托盘统一调用异步接口。默认清单 Enabled=false 与用户实际启用状态不是一回事。
- 原生 StartupTask 曾显示 Enabled，却未在重启后可靠启动。ETW/事件日志与 UIAccess、MSIX 兼容性相关，但没有充分证据确定唯一根因。`0x800702E4`（事件 207）可能紧随成功进程创建事件 201，不应单独认定致命失败。历史检查快速启动为关闭；不要归因于快速启动或计划任务冲突而无新证据。
- **已接受的本机方案**：现有 `TouchToys-BatteryTracker-LogonRecovery` 登录计划任务（本机配置，不属于此 Git 项目），同时处理 TouchToys 与第三方 Battery Tracker，延迟约 45 秒，已运行则跳过。2026-11-21 真正重启后日志明确记录两款应用 STARTED；2026-11-28 读取任务为 Ready、上次结果 0。不要把这项成功误报为原生 StartupTask 修复成功。
- 本机排查入口：`%LOCALAPPDATA%\TouchToys\StartupRecovery\StartupRecovery.log`、`Get-ScheduledTaskInfo`、`Get-CimInstance Win32_Process`，以及 `Microsoft-Windows-AppModel-Runtime/Admin` 和 `Microsoft-Windows-TaskScheduler/Operational`。对照时间和进程创建记录判断由哪条路径启动。
- 平台相关参考：[WindowsAppSDK #1669](https://github.com/microsoft/WindowsAppSDK/issues/1669)。该 issue 只能作为技术背景，不足以单独证明本机具体故障。勿篡改第三方 Battery Tracker 的签名包。

## 8. Git 工作流、风险边界和交付标准

- 先查看现有工作树及当前分支，保留用户或其他代理的未提交修改。开发任务使用独立任务分支；仅在用户要求提交、推送、PR 或合并时执行对应操作。合并前确认 PR head 和 CI，禁止绕过检查或强推覆盖未知提交。
- 所有修改先做实际 diff 检查；按影响范围运行最小充分测试。UI 改动需检查实际界面；打包改动需验证最终产物；硬件相关改动需区别自动化与人工实机验证。
- 真实 Windows 设备是用户日常使用的电脑。安装/卸载、证书信任、启动项、注册表、服务、电源配置、用户设置、系统更新及重启等操作必须在当前任务的明确授权范围内。不要使用不必要的系统级变更作为排查捷径。
- 不提交或输出 PFX、私钥、凭据、未授权的原始包、日志中的敏感用户数据及生成产物。不要把历史日志的结果写成新测试已经通过。
- 完成时报告：修改了什么、验证了什么、证据位置、未验证的范围和阻塞。只有重新检查真实远端状态后才报告 PR 合并或 CI 成功。
- 新增长期项目约定时及时更新本文件；较长的技术设计、事故细节及复现证据放在 `docs/`，本文件保持可快速读完的入口。发现旧文档与实际代码不一致时，以代码为准并标明差异。
