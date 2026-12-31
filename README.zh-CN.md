<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="Zousan 图标">
</p>

<h1 align="center">Zousan</h1>

<p align="center">快速、原生的 PostgreSQL 客户端，支持 macOS、Windows 和 Linux。<br>浏览和编辑表、编写 SQL、查看执行计划、向 AI 提问，并用安全规则守护生产数据库。</p>

<p align="center">
  <a href="https://zousan.app/"><b>官网</b></a> ·
  <a href="https://github.com/shawnzxx/zousan-releases/releases/latest"><b>下载最新版本</b></a>
</p>

<p align="center"><a href="README.md">English</a> | <b>简体中文</b></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/hero-dark.png">
  <img src="screenshots/hero-light.png" alt="Zousan 主窗口：侧边栏是服务器中的表，表格中是 customers 表，下方的行检查器显示所选行的各个字段" width="100%">
</picture>

## 快速预览

<p align="center">
  <img src="screenshots/demo.gif" alt="功能演示：浏览表、运行查询、查看可视化执行计划、让 AI 写 SQL、快速打开" width="100%">
</p>

| 编写 SQL，立即看到结果 | 看清查询为什么慢 |
| --- | --- |
| ![SQL 编辑器中的查询及其结果](screenshots/sql.png) | ![可视化执行计划，标出了最慢的步骤](screenshots/plan.png) |
| **用自然语言问 AI** | **⌘P 随处跳转** |
| ![AI 面板给出 SQL 并预览结果行](screenshots/ai.png) | ![快速打开随输入找到表](screenshots/quick-open.png) |

## 功能

- **原生、快速。** 真正的桌面应用，而不是套在窗口里的网页。大结果集边到达边显示，大表的深层分页和第一页一样快。
- **按你的方式连接。** 为服务器保存名称和颜色，或直接粘贴 `postgres://` URL。支持校验证书的 TLS、使用密钥或证书的 SSH 隧道，以及为短期令牌准备的连接前脚本（Pre-Connect Script）。密码保存在系统钥匙串中。连接断开后会自动重连。
- **浏览和编辑表。** 筛选、排序、翻页。顺着外键跳到被引用的行，再跳回来。以字段或 JSON 查看一行，暂存修改，准备好后一起保存。结构（Structure）和 DDL 视图展示表的组成。
- **好用的 SQL 编辑器。** 表名和列名补全、格式化、注释，运行前就标出错误。每次运行都记入历史，可搜索、可加星标。支持打开和保存 `.sql` 文件。
- **可视化执行计划。** Explain 和 Explain Analyze 以树形展示执行计划。每个步骤显示耗时和行数，并用一句话标出性能热点。
- **先问你，再行动的 AI。** 按 ⌘K，用自然语言询问你的数据。AI 能写 SQL、解释错误和执行计划，还能修复执行失败的语句。在你确认之前，不会有任何内容写入编辑器，AI 给出的 SQL 也不会运行。开启 **Send sample data to the AI** 后，它可能先用只读查询核对结果，查询会列在回答里，且从不在 Production Protection 服务器上执行。*Preview* 会在一个必定回滚的事务中试运行修改。支持 Claude Code、Codex、Gemini CLI、Ollama、OpenAI、Anthropic、DeepSeek、OpenRouter 以及任何兼容 OpenAI 的服务。
- **生产环境的安全规则。** 为每个服务器设置执行规则（Execution Rule）：**只读**（Read-only）拦截所有写入，**二次确认**（Double-confirm）在保存或运行前展示整批改动。DROP、TRUNCATE 和不带 WHERE 的 DELETE 会先询问你。你可以禁止任意服务器的结构和数据发送给 AI。
- **键盘优先。** 快速打开（⌘P）可跳转到任意表、视图、查询或服务器。命令面板（⇧⌘P）列出所有命令及其快捷键。
- **导入和导出。** 将行或查询结果导出为 CSV、JSON 或 SQL INSERT 语句，也可以把 CSV 导入为新行。
- **服务器活动。** 查看谁在连接、正在运行什么、哪个会话阻塞了哪个会话。可以在列表中取消查询或结束会话。
- **自动更新。** 应用会检查新版本，并且只下载变化的部分。

## 系统要求

- **macOS：** Apple 芯片或 Intel。
- **Windows：** x64 或 ARM64。
- **Linux：** x64 或 ARM64，需要安装 WebKitGTK。
- **PostgreSQL：** 任何你的电脑能直接或通过 SSH 访问的服务器。

## 下载和安装

你可以用一条命令安装 Zousan，也可以下载安装包。

### 一条命令安装

**macOS 和 Linux：**

```sh
curl -fsSL https://github.com/shawnzxx/zousan-releases/releases/latest/download/install.sh | sh
```

在 macOS 上，这条命令会把应用安装到 `/Applications`；没有写入权限时，安装到 `~/Applications`。在 Linux 上，它会把应用安装到 `~/.local`，并添加到应用菜单。不需要管理员权限。

**Windows（PowerShell）：**

```powershell
irm https://github.com/shawnzxx/zousan-releases/releases/latest/download/install.ps1 | iex
```

这条命令会为当前用户把应用安装到 `%LOCALAPPDATA%\Programs\Zousan`。

### 手动下载

从[最新版本](https://github.com/shawnzxx/zousan-releases/releases/latest)下载适合你电脑的文件。

| 系统 | 文件 |
| --- | --- |
| macOS（Apple 芯片） | `zousan-<version>-arm64.dmg` |
| macOS（Intel） | `zousan-<version>-amd64.dmg` |
| Windows（x64） | `zousan-setup-<version>-amd64.exe` |
| Windows（ARM64） | `zousan-setup-<version>-arm64.exe` |
| Linux（x64），Debian 或 Ubuntu | `zousan_<version>_amd64.deb` |
| Linux（ARM64），Debian 或 Ubuntu | `zousan_<version>_arm64.deb` |
| Linux，其他发行版 | `zousan-<version>-linux-<arch>.tar.gz` |

每个版本中的 `SHA256SUMS` 列出了所有文件的校验和。

> **注意：** macOS 应用已签名并经过 Apple 公证。Windows 安装程序暂时没有代码签名，Windows SmartScreen 可能会发出警告。请选择**更多信息**，然后选择**仍要运行**。

## 更新

Zousan 运行时会检查更新。你也可以在设置中选择 **Check for Updates…**。新版本准备好后，应用只下载变化的部分，点击 **Relaunch Now** 即可启动新版本。

## 隐私

- 密码保存在系统钥匙串中，从不写入应用自己的文件。
- 在你设置之前，AI 处于关闭状态。AI 只能看到表名和列名，看不到你的数据行，除非你打开 **Send sample data to the AI**。
- 开启了 **Don't send this Server's schema or data to AI** 的服务器，永远不会暴露给 AI 或 AI 代理。

## 反馈

发现了问题，或者有新想法？请[提交 issue](https://github.com/shawnzxx/zousan-releases/issues)。
