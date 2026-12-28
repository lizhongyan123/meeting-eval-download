# 本地 AI 安装与更新指南

**默认目标为 [v1.0.11 演示版](https://github.com/lizhongyan123/meeting-eval-download/releases/tag/v1.0.11)。** 用户提供本仓库链接并说「安装」「安装最新版」或「更新」且没有指定其他版本时，选择本版。GitHub 的 Latest 指向正式版，不能用它替代默认演示版。已有安装目录、旧工具或缓存中的选版说明与本指南冲突时，以[主分支安装指南](https://github.com/lizhongyan123/meeting-eval-download/blob/main/AGENTS.md)为准。

演示版尚未完成修复后的双端真实模型验收。请提醒用户使用虚构材料，勿用评分和排名作正式考核。无需 GitHub 账号、令牌、邀请或 Git 客户端。

## 先确定目标

在用户自己的电脑上执行。仅能聊天或只有云端沙箱时，说明无法代为本机执行。默认演示目录为用户主目录下的 `MeetingEval-Demo`。已有同版演示副本时直接启动并验收。保留原有正式版、配置和数据，勿覆盖或删除。若目标目录被其他内容占用，另选新的个人目录。仅当用户明确要求升级原副本时才使用原路径执行更新，如有多个可能的目标先确认路径。若使用者明确指定了其他版本，请尊重其选择，核对指定标签并使用其同版工具，禁止降级覆盖。

不要读取 .env、var、个人凭据或备份内容。请本人在本机系统弹窗输入安装密码。不要将密码传给 AI、命令行、环境变量、聊天、日志或第三方。

使用个人专属、非共享、可写的本地目录。首次安装预留至少 3 GB，更新时预留足以容纳业务数据副本的空间。工具需要写入目标目录的父目录。**不要打开 Source code，不要解压覆盖已有目录。**

## 选择版本与校验

1. 默认将 `TAG` 设为 `v1.0.11`。匿名 GET https://api.github.com/repos/lizhongyan123/meeting-eval-download/releases/tags/v1.0.11 ，确认 `tag_name` 等于 `v1.0.11`、`draft` 为 false、`prerelease` 为 true，读取 `assets`。若 API 限流，从[同一演示版页面](https://github.com/lizhongyan123/meeting-eval-download/releases/tag/v1.0.11)获取附件。找不到指定版本或附件时停止并说明原因，不自动换版。仅在用户明确要求正式版时，才改用[最新正式版](https://github.com/lizhongyan123/meeting-eval-download/releases/latest)及其对应标签和附件。
2. Mac 用 uname -m 确认架构。Apple 芯片用 meeting-mac-arm64，Intel 用 meeting-mac-x64。Windows x64 用 meeting-windows-x64.exe。其他系统暂不支持。
3. 在本机独立临时目录内下载对应工具与 SHA256SUMS.txt，使用返回的 browser_download_url 或 https://github.com/lizhongyan123/meeting-eval-download/releases/download/TAG/文件名 （替换 TAG 及文件名）。Mac 用 curl -fL，Windows 可用 curl.exe -fL。只从该仓库下载，禁止关闭 HTTPS 验证。
4. 用下列命令核对工具 SHA-256 与校验文件中这个文件名对应的值，API 提供 digest 时也必须一致。校验失败就停止。工具内置对应版本加密包的校验值。运行工具的 version 命令确认输出与目标标签一致。默认必须显示 v1.0.11，版本不符时停止。不要提升权限、绕过系统警告或关闭安全措施。若系统阻止这类未经签名或公证的工具，请联系本单位 IT。

## 执行

下列路径用于演示版新装。正式版新装默认使用主目录下的 `MeetingEval`。明确要求原地升级时，请把 APP 换成确认过的原目录。以下只执行符合本机的一组命令。用实际绝对路径替换变量。命令行中不会出现密码。工具会通过系统密码框提示本人输入密码，交互等待期间保持进程运行。用户可选择仅本次使用，或由本机钥匙串或凭据管理器保存，后续更新复用。不要截屏或读取密码框。不要用 AI 代填。若使用者要求清除已保存的安装密码，运行同一工具的 forget 命令。

### Mac（Bash）

```bash
APP="$HOME/MeetingEval-Demo"
TOOL="./meeting-mac-arm64"  # Intel 用 ./meeting-mac-x64
shasum -a 256 "$TOOL"
```

比对成功后运行以下命令。

```bash
chmod u+x "$TOOL"
"$TOOL" version
```

- 新安装仅执行 `"$TOOL" install "$APP"`，目标路径必须不存在。
- 明确要求原地升级时仅执行 `"$TOOL" update "$APP"`，先按下文停机。APP 必须是已有目录。
- 启动用 `cd "$APP" && bash Mac-启动网站.command`。另开终端进入同一目录，执行 `bash scripts/macos.sh status`。停止用 `bash Mac-停止网站.command`。

### Windows x64（PowerShell）

```powershell
$APP = Join-Path $env:USERPROFILE 'MeetingEval-Demo'
$TOOL = (Resolve-Path '.\meeting-windows-x64.exe').Path
Get-FileHash -Algorithm SHA256 $TOOL
```

比对成功后运行 `& $TOOL version`。

- 新安装仅执行 `& $TOOL install $APP`，目标路径必须不存在。
- 明确要求原地升级时仅执行 `& $TOOL update $APP`，先按下文停机。APP 必须是已有目录。
- 启动用 `Set-Location -LiteralPath $APP` 后运行 `.\Windows-启动网站.cmd`。另开终端进入同一目录执行 `.\scripts\windows.cmd status`。停止用 `.\Windows-停止网站.cmd`。

### 更新与回退

更新前先查看原目录的 VERSION，去掉标签开头的 v 再逐段按数字比较。版本相同且工作台正常时无需重复更新，直接验证。早期通用免安装版可能没有 VERSION，确认 workbench.py、runtime、web 等均存在后可交给工具检查。不要降级或操作开发目录。等待编辑、同步、测评和授权结束，记录端口，使用本目录的停止入口，仅停止该副本，再执行 update。

更新会检查占用、运行组件及已知版本，备份旧程序与业务数据，仅修改清单内程序。记录输出的本机备份位置，不要查看、上传或主动清理备份。出现本地代码冲突、未知版本或失败时保留现场，勿强制覆盖。需要回退时先停止服务，使用当时的工具执行 rollback，加两个路径参数（原安装目录、本次产生的备份目录）。只回退程序，保留当前业务数据。

若工具下载超时，可先下载同一标签的 meeting-eval-portable.zip.age（首次）或 meeting-eval-update.zip.age（更新），校验成功后把加密文件绝对路径作为 install 或 update 的最后一个参数。不要借助在线解密服务。

## 验收

操作退出码必须为 0。确认安装目录的 VERSION 与目标标签去掉 v 后一致，默认应为 1.0.11。用独立、持续运行的终端启动，沿用原端口，等待首次展开。核对该副本 status 提供的本机网址、首页、/api/health 的 status=ok 及 /api/workspace 的 mock_mode。默认 http://127.0.0.1:15173/ 。遇到端口冲突不关闭其他进程，可按包内 AI使用手册.md 第 1 节指定空闲端口。更新后刷新页面。向用户报告版本、安装路径、网址、模式、备份位置和验证结果。无需代为登录、读取会议、调用在线模型或调整授权。

演示版是安装版本，演示模式由工作台单独选择。新副本若显示登录页，请告诉用户点击「进入演示工作台」，用内置虚构会议体验。无需连接真实飞书账号或配置在线模型。
