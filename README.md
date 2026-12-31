# lisansas 的 Scoop Bucket

[![CI](https://github.com/lisansas/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/lisansas/scoop-bucket/actions/workflows/ci.yml)
[![Excavator](https://github.com/lisansas/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/lisansas/scoop-bucket/actions/workflows/excavator.yml)

个人维护的 [Scoop](https://scoop.sh) bucket，用来分发 main / extras 里没有的 Windows 软件。

## 清单

| 名称 | 说明 | 上游 |
| --- | --- | --- |
| `luker` | 面向高级用户的 LLM 前端，兼容 SillyTavern 的角色扮演聊天平台：记忆图谱、多智能体编排、Workbench 工作台与请求检查器，自带桌面端。 | [funnycups/Luker](https://github.com/funnycups/Luker) |
| `tauritavern` | 用 Tauri + Rust 重写的 SillyTavern：流式渲染与分词大幅提速，支持 Chat Completion 与 Text Completion。 | [Darkatse/TauriTavern](https://github.com/Darkatse/TauriTavern) |
| `winshun` | 免费开源的 Windows 快速搜索启动器：拼音秒搜文件、Word/Excel/PDF 全文搜索、剪贴板历史、任务栏搜索框、插件与 MCP 服务器。 | [LingCore/WinShun](https://github.com/LingCore/WinShun) |
| `yomifolio` | 自托管的漫画/画集库服务器：扫描 ZIP/CBZ、RAR/CBR，内置网页阅读器与离线缓存，支持 OPDS、Mihon API、KOReader 同步。 | [Nieole/yomifolio](https://github.com/Nieole/yomifolio) |

`luker`、`tauritavern`、`winshun`、`yomifolio` 都是**便携式安装**，用户数据全在 `%SCOOP%\persist\<app>` 下，`scoop update` 覆盖程序目录不会丢，卸载时默认也保留（`scoop uninstall -p` 才会一并删除）：

| 应用 | 便携方式 |
| --- | --- |
| `luker` | 安装时设环境变量 `LUKER_DESKTOP_DEFAULT_USER_DATA=$dir\profile`，应用根目录（`config.yaml`、`data`、`plugins`、`extensions`）落到 persist；同时设 `LUKER_DISABLEUPDATECHECK=true`，避免应用内更新另装一份。 |
| `tauritavern` | `post_install` 在程序目录写 `portable.flag`，应用进入便携模式，`data`、`logs`、`.data-archive` 都留在程序目录并被 persist 接管。 |
| `winshun` | 直接 `persist` 它的 `data` 目录。 |
| `yomifolio` | `config.yaml` 和 `data\` 固定在 `persist\yomifolio`；安装时生成 `yomifolio.cmd` 包装器，先把工作目录切到 persist 再启动 exe，开始菜单快捷方式和 `yomifolio` 命令都走它；另设 `YOMIFOLIO_CONFIG` / `YOMIFOLIO_DATA_DIR` 兜底。 |

`yomifolio` 是服务端程序，装一个可执行文件 + 一个命令包装器，并在开始菜单的 Scoop Apps 下创建 `Yomifolio` 快捷方式；数据库、缓存和 `config.yaml` 都在 `scoop\persist\yomifolio`，升级不用管工作目录。

## 安装与升级

```pwsh
scoop bucket add lisansas https://github.com/lisansas/scoop-bucket
scoop install lisansas/winshun    # 换成 lisansas/luker、lisansas/tauritavern、lisansas/yomifolio 也一样

# 之后升级
scoop update
scoop update winshun
```

bucket 别名可以随便取，例如 `scoop bucket add mine https://github.com/lisansas/scoop-bucket`，把上面命令里的 `lisansas` 换成自己的别名即可。

### 注意事项

- `winshun`：键盘拦截、NTFS 索引等功能需要管理员权限；升级前先退出 WinShun，文件被占用时覆盖会失败；软件内的增量更新只下载变化的部分，Scoop 走的是完整便携包，两边数据格式一致。
- `luker`：应用内更新检查已由环境变量关掉，统一用 `scoop update luker`；之前在 `%APPDATA%\Luker` 有旧数据的不会自动迁移，可在 用户设置 → 账户 → 存储 里改数据目录。
- `tauritavern`：应用内更新只提示下载、不会自行安装；想在启动时不再弹提示，可在版本设置里关掉更新弹窗。
- `yomifolio`：服务端程序，默认监听 `0.0.0.0:8080` 且没有 HTTPS，初始化管理员之前不要把端口暴露到公网；只想本机访问可在 `config.yaml` 里设 `server.host: 127.0.0.1`；数据在 `scoop\persist\yomifolio`。

## 维护方式

- [Excavator](https://github.com/ScoopInstaller/GithubActions) 每 4 小时跑一次 `checkver` / `autoupdate`，上游发版后自动提交 `<app>: Update to version x.y.z`。
- 每次 push 都会跑 [CI](https://github.com/lisansas/scoop-bucket/actions/workflows/ci.yml)，检查 manifest 语法、URL 可达性和描述等。
- 手动更新某个 manifest：在 `bucket/` 目录执行 `..\bin\checkver.ps1 <app> -Update`，再 `..\bin\checkhashes.ps1 <app>`。

## License

Manifest 以 [Unlicense](LICENSE) 发布，各软件本身的授权见其上游项目。
