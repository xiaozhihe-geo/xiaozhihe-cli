# 核验小纸鹤命令行工具 0.7.4

[查看 0.7.4 的 SHA-256 校验清单](../checksums/0.7.4.txt)。清单列出 5 个平台的程序、2 种技能压缩包、技能入口、3 个安装文件和官网校验表本身的文件摘要。

1. 确认[官网版本](https://www.xiaozhihe.com/cli/latest.json)与上方清单相同。先将 [macOS 与 Linux 安装脚本](https://www.xiaozhihe.com/cli/install.sh) 或 [Windows 安装脚本](https://www.xiaozhihe.com/cli/install.ps1) 保存到本机，保留原始字节，不要直接执行。
2. 在下载目录计算 SHA-256（文件摘要），按文件名核对清单中完整的 64 位值，字母大小写不限。核对程序或技能包时，把下面的文件名换成实际下载的文件名。
3. 若版本、文件名或摘要不符，请停止安装并联系 `hello@xiaozhihe.com`。核对通过后，只运行刚核验过的本地文件。

| 系统 | 计算安装脚本的摘要 |
| --- | --- |
| macOS | `shasum -a 256 install.sh` |
| Linux | `sha256sum install.sh` |
| Windows PowerShell | `Get-FileHash .\install.ps1 -Algorithm SHA256` |

安装脚本和 `xzh upgrade` 会对照官网校验表，自动检查下载的程序和技能包。它们不会自动访问本仓库。若要独立核验程序或技能包，请将实际文件的摘要与上方清单逐项对照。单独核验脚本无法覆盖它随后下载的文件。
