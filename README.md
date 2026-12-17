# dotsfile

用 [chezmoi](https://www.chezmoi.io/) 管理 Linux 和 macOS 上的 Zsh、Starship、tmux 和 Git 配置。Starship 使用 Catppuccin Mocha 配色，用户名和路径用圆弧连接，进入 Git 仓库后单独显示分支。

## 新机器安装

先安装 Git、curl 和 chezmoi，确保能访问 GitHub。终端字体请选择 [Nerd Font](https://www.nerdfonts.com/)，例如 JetBrainsMono Nerd Font。通过 SSH 连接时，在本地终端选择字体即可。

> 这是个人配置，包含工作网络代理、Git 提交身份和 Wget 设置。首次安装前请备份已有配置。非工作环境请先查看下方的本机设置。

```sh
chezmoi init --apply songtang209/dotsfile
```

- 普通用户会复用已有的 Homebrew。若未安装，脚本会下载固定版本的[官方安装程序](https://github.com/Homebrew/install)，核对 SHA-256 后以非交互方式运行。请先满足 [Homebrew 安装条件](https://docs.brew.sh/Installation)。需要交互授权时，请手动安装 Homebrew 后重新运行 `chezmoi apply`。
- 脚本按 [Brewfile](Brewfile) 安装通用工具，不主动升级已安装的包。root 跳过 Homebrew 步骤，需使用系统包管理器或由普通用户准备依赖。
- 脚本安装 Oh My Zsh、自动建议、语法高亮、TPM 和 [tmux 配置](dot_tmux.conf) 中列出的插件。已有目录会保留。安装后打开 Zsh 即可，脚本不会修改默认登录 Shell。

只应用配置文件、跳过安装脚本时，使用下面的命令。

```sh
chezmoi init --apply --exclude=scripts songtang209/dotsfile
```

## 本机设置

Zsh 最后会加载 `~/.zshrc.local`。个人密钥、仅本机使用的函数和代理覆盖项放在这里，不要将该文件添加到仓库。非工作网络可以在其中取消预设代理。

```sh
unset http_proxy https_proxy HTTP_PROXY HTTPS_PROXY no_proxy NO_PROXY
```

工作机器配置好内部 npm 源和访问权限后，单独安装工作工具。

```sh
brew bundle --file="$(chezmoi source-path)/Brewfile.work" --no-upgrade
```

## 同步与验证

```sh
chezmoi update
chezmoi status
```

[安装脚本](.chezmoiscripts) 由 chezmoi 在首次应用及相关内容变化时运行。更新 `Brewfile` 会重新检查通用依赖，更新 `dot_tmux.conf` 会重新检查插件。只想检查当前配置差异时可以运行 `chezmoi diff`。

- 提示符统一使用 `~/.config/starship.toml`。从预览版迁移时，删除旧的 `STARSHIP_CONFIG` 设置，再运行 `unset STARSHIP_CONFIG` 并打开新终端。
- 在 Zsh 中使用 `reload` 重新加载配置。未安装 eza 时，`ls`、`ll` 和 `la` 使用系统自带的 ls。
- 在 tmux 中按 `Ctrl+b` 再按 `r` 重新加载配置。按 `Ctrl+b` 再按 `I` 可通过 TPM 补装缺少的插件。
