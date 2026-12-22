# 安装、授权与升级指南

本文说明小纸鹤官方命令行工具 **`xzh`** 与标准技能包 **`xiaozhihe-cli`** 的安装方式、多客户端挂载行为、OAuth 2.1 浏览器授权流程以及同步升级方法。

- 线上安装说明（供 AI Agent 直接读取）：[`https://www.xiaozhihe.com/cli/install.md`](https://www.xiaozhihe.com/cli/install.md)
- 线上版本清单：[`https://www.xiaozhihe.com/cli/latest.json`](https://www.xiaozhihe.com/cli/latest.json)

---

## 一、运行环境与分发方式

- **制品形态**：单文件零依赖预编译二进制程序，不要求本机预装 Python、Node.js 或 Go。
- **支持平台**：
  - macOS：`arm64`（Apple Silicon）、`amd64`（Intel）
  - Linux：`amd64`、`arm64`
  - Windows：`amd64`
- **下载源与完整性校验**：所有安装脚本、二进制包与技能归档均仅从官方站点 [`https://www.xiaozhihe.com/cli/install.md`](https://www.xiaozhihe.com/cli/install.md) 及 [`latest.json`](https://www.xiaozhihe.com/cli/latest.json) 指向的官方发行路径分发。安装脚本会自动拉取对应版本的 `checksums.txt`，在本地完成 SHA-256 哈希核验后才会安装运行。
- **前置条件**：终端与用于确认授权的浏览器必须在**同一台电脑**上。

---

## 二、首次安装

### 1. 交由本机 AI Agent 自动安装（推荐）

将以下指令直接发送给支持终端执行的本机 AI Agent：

```text
请按 https://www.xiaozhihe.com/cli/install.md 的说明，安装并配置小纸鹤官方命令行工具（xzh）与技能包，然后发起登录授权。
```

### 2. 手动在终端安装

**macOS / Linux：**

```sh
xzh_http_code=$(curl -q -fsS 'https://www.xiaozhihe.com/cli/install.sh' -o install-xzh.sh -w '%{http_code}') && [ "$xzh_http_code" = 200 ] && sh install-xzh.sh
```

**Windows（PowerShell）：**

```powershell
$script = Join-Path $env:TEMP ("install-xzh-" + [guid]::NewGuid() + ".ps1")
try {
    Invoke-WebRequest 'https://www.xiaozhihe.com/cli/install.ps1' -UseBasicParsing -MaximumRedirection 0 -ErrorAction Stop -OutFile $script
    & $script
} finally {
    if (Test-Path -LiteralPath $script) { Remove-Item -LiteralPath $script }
}
```

### 3. 安装落盘位置

| 平台 | 程序路径 | 技能包主目录 |
|---|---|---|
| macOS / Linux | `~/.local/bin/xzh` | `~/.agents/skills/xiaozhihe-cli/` |
| Windows | `%USERPROFILE%\.local\bin\xzh.exe`（自动写入用户级 `PATH`） | `%USERPROFILE%\.agents\skills\xiaozhihe-cli\` |

如果新开终端前提示找不到 `xzh`，可以直接使用上述完整路径（Windows PowerShell 使用调用运算符 `& "$env:USERPROFILE\.local\bin\xzh.exe"`）。

---

## 三、多客户端零副作用挂载

小纸鹤 GEO 坚持**工具中立**，完整技能固定安装在规范主目录 `~/.agents/skills/xiaozhihe-cli/`，并遵循四项零副作用原则：

1. **只挂载本机已安装的客户端**：当检测到以下 5 家客户端的根配置目录**已经存在**时，安装器会自动将其 `skills/xiaozhihe-cli` 指向主目录（Windows 无符号链接权限时使用随升级自动刷新的托管副本）；未安装的客户端绝不创建空目录：
   - 腾讯 WorkBuddy（`~/.workbuddy`）
   - 千问办公（`~/.qwenworkcn`）
   - Claude Code（`~/.claude`）
   - Codex（`~/.codex`）
   - Cursor（`~/.cursor`）
2. **保护用户自建同名技能**：如果目标路径下已存在你手动创建的同名文件或目录（而非小纸鹤托管的软链或托管副本），安装器会保留原文件并输出提示，绝不强行覆盖。
3. **可选关闭自动挂载**：安装前设置环境变量 `XZH_NO_SYMLINK=1`，可只安装程序与主目录，不挂载任何客户端目录。
4. **私有沙箱与其他客户端兜底**：安装脚本绝不触碰桌面端私有数据库目录（如豆包办公等私有沙箱）。如果所使用的客户端不在上述自动挂载清单中，请通过该客户端自带的技能导入入口，将 `~/.agents/skills/xiaozhihe-cli/` 完整目录导入。

> **生效提示**：首次安装或升级技能包后，请开启一个**新对话**，以便 Agent 加载最新的技能触发规则。

---

## 四、OAuth 2.1 浏览器授权与设备管理

### 1. 发起首次连接

```sh
xzh auth login --json
```

如需自定义控制台里显示的设备名称（最多 80 字），可附加 `--device`：

```sh
xzh auth login --device "市场部工作本" --json
```

授权流程分 4 步：

1. 终端在本地回环地址 `127.0.0.1` 上启动临时一次性回调监听，生成 PKCE S256 校验参数与核对码（如 `XZH-8492`），并自动打开本机默认浏览器。
2. 若当前浏览器尚未登录小纸鹤账号，会先进入登录页，登录后自动回到独立授权页。
3. 在浏览器核对**设备名称、核对码、当前账号与所属组织**（若你加入多个有效组织，可在页面下拉选择本次授权的组织），点击 **「允许连接」**。
4. 授权回执返回后，凭据自动存入本机操作系统安全存储。等待期间请保持终端进程运行，不要重复发起 `login` 或将授权链接转发给他人。

### 2. 核验连接与可见品牌

```sh
xzh auth status --json
xzh me --json
xzh brand list --json
```

### 3. 撤销设备连接

可通过以下任一方式立即中止某台电脑的访问权限：

- **在本机终端执行**：`xzh auth logout --json`
- **在网页控制台远程撤销**：登录小纸鹤控制台，从左下角账号菜单进入 **「连接 Agent」**，在已连接设备列表中找到对应设备并点击 **「撤销」**。

---

## 五、同步升级与版本兼容

### 1. 检查与执行升级

```sh
# 仅检查当前本机版本与官方最新版本，不修改本机文件（未登录也可执行）
xzh upgrade --check --json

# 同步升级命令行程序与多文件技能包（校验 SHA-256，保留原 OAuth 授权）
xzh upgrade --json

# 升级完成后核对原连接，同时向控制台设备表上报新版本
xzh me --json
```

- **版本号相同也可能有更新。** `xzh upgrade --check --json` 会比对本机程序和官网发行文件的 SHA-256 校验值。即使 `version` 与 `latest_version` 相同，`binary_update_available: true` 仍表示程序文件有差异。执行升级后，`binary_updated` 表示本次是否替换了程序。
- **仅技能包有更新时**，如果程序校验值一致，升级会保留原程序并更新技能包，回执中会返回 `binary_updated: false`。
- **升级提醒。** 连接或业务回执出现 `meta.update_available` 时，告知用户程序与技能包的版本。相同版本组合 24 小时内只提醒一次。只有 `latest_version` 时无需重复提醒。经用户同意再升级，开启新对话后加载新版技能。
- **最低兼容版本拦截**：当本机客户端低于服务端 `min_version`（当前为 `0.3.0`）时，业务命令会返回退出码 `7`（对应版本过旧提示），执行 `xzh upgrade --json` 完成升级后即可恢复。

---

## 六、常见排障速查

| 现象或退出码 | 常见原因 | 建议处理 |
|---|---|---|
| 提示 `command not found: xzh` | 当前终端尚未刷新 `PATH` | 改用完整路径 `~/.local/bin/xzh`（Windows 用 `& "$env:USERPROFILE\.local\bin\xzh.exe"`），或重开终端 |
| 退出码 `3` | 尚未登录、授权过期或已在网页撤销 | 重新执行 `xzh auth login --json` 并在本机浏览器确认 |
| 退出码 `4` | 当前账号角色为只读成员、无权访问该品牌或品牌已归档 | 运行 `xzh me --json` 与 `xzh brand list --json` 核对组织、角色与品牌状态 |
| 退出码 `7` | 客户端版本低于服务端最低兼容版本 | 运行 `xzh upgrade --json` 升级，随后用 `xzh me --json` 核对连接 |
| 校验失败或提示已有自定义技能 | 网络下载中断，或目标客户端已存在非托管同名技能目录 | 网络问题请重试；自定义技能目录按提示手动保留或清理后再重试 |
