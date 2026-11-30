# lisansas 的 Scoop Bucket

[![CI](https://github.com/lisansas/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/lisansas/scoop-bucket/actions/workflows/ci.yml)
[![Excavator](https://github.com/lisansas/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/lisansas/scoop-bucket/actions/workflows/excavator.yml)

个人维护的 [Scoop](https://scoop.sh) bucket，用来分发 main / extras 里没有的 Windows 软件。

## 清单

| 名称 | 说明 | 上游 |
| --- | --- | --- |
| `winshun` | 免费开源的 Windows 快速搜索启动器：拼音秒搜文件、Word/Excel/PDF 全文搜索、剪贴板历史、任务栏搜索框、插件与 MCP 服务器。 | [LingCore/WinShun](https://github.com/LingCore/WinShun) |

## 安装与升级

```pwsh
scoop bucket add lisansas https://github.com/lisansas/scoop-bucket
scoop install lisansas/winshun

# 之后升级
scoop update
scoop update winshun
```

bucket 别名可以随便取，例如 `scoop bucket add mine https://github.com/lisansas/scoop-bucket`，把下面命令里的 `lisansas` 换成自己的别名即可。

### winshun 的注意事项

- 键盘拦截、NTFS 索引等功能需要管理员权限。
- 用户数据放在 `scoop\persist\winshun\data`，升级不会丢。
- 升级前建议先退出 WinShun，文件被占用时覆盖会失败。
- 软件内的增量更新只下载变化的部分，Scoop 走的是完整便携包，两者数据格式一致。

## 维护方式

- [Excavator](https://github.com/ScoopInstaller/GithubActions) 每 4 小时跑一次 `checkver` / `autoupdate`，上游发版后会自动提交 `winshun: Update to version x.y.z`。
- 每次 push 都会跑 [CI](https://github.com/lisansas/scoop-bucket/actions/workflows/ci.yml)，检查 manifest 语法、URL 可达性和描述等。
- 手动更新线上版本：在 `bucket/` 目录执行 `.\..\bin\checkver.ps1 winshun -Update`，再 `.\..\bin\checkhashes.ps1 winshun`。

## License

Manifest 以 [Unlicense](LICENSE) 发布，各软件本身的授权见其上游项目。
