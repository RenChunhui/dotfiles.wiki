<div align="center">
  <img src="https://brew.sh/assets/img/homebrew-256x256.png" alt="Homebrew">
</div>

> 国内安装 Homebrew 特别慢或者根本无法安装，最好的办法当然是使用代理，但并非每个人都具备，下面介绍使用国内镜像源的办法安装。

* **第一步**: 将安装文件 [install.sh](https://raw.githubusercontent.com/Homebrew/install/master/install.sh) 下载至本地。我以放在 `~` 目录为例。
``` sh
$ curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh >> ~/brew_install
```
* **第二步**: 编辑 `brew_install` 文件，找到 `BREW_REPO="https://github.com/Homebrew/brew"` 这一行，我在编写 wiki 的时候是第 33 行。修改成自己选择的镜像源。
``` sh
# 清华大学源
BREW_REPO="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/brew.git"

# 中科大源
BREW_REPO="https://mirrors.ustc.edu.cn/brew.git"

# 阿里源
BREW_REPO="https://mirrors.aliyun.com/homebrew/brew.git"
```
* **第三步**: 运行脚本

> 目前 Homebrew 官网已将安装脚本由原 Ruby 改成 Shell 格式，百度上大多都已过时。

``` sh
$ /bin/bash ~/brew_instal
```

* **第四步**: 下载与替换 `homebrew-core` 源与 `homebrew-cask` 源。

> 当遇到一直卡在 `clone homebrew-core` 时，不用犹豫，直接中止。

``` sh
# 清华大学源
$ git clone https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-core.git /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core --depth=1
$ git clone https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-cask.git /usr/local/Homebrew/Library/Taps/homebrew/homebrew-cask --depth=1
$ git -C "$(brew --repo homebrew/core)" remote set-url origin https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-core.git
$ git -C "$(brew --repo homebrew/cask)" remote set-url origin https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-cask.git

# 中科大源
$ git clone https://mirrors.ustc.edu.cn/homebrew-core.git/ /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core --depth=1
$ git clone https://mirrors.ustc.edu.cn/homebrew-cask.git/ /usr/local/Homebrew/Library/Taps/homebrew/homebrew-cask --depth=1
$ git -C "$(brew --repo homebrew/core)" remote set-url origin https://mirrors.ustc.edu.cn/homebrew-core.git/
$ git -C "$(brew --repo homebrew/cask)" remote set-url origin https://mirrors.ustc.edu.cn/homebrew-cask.git/

# 阿里源
$ git clone https://mirrors.aliyun.com/homebrew/homebrew-core.git/ /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core --depth=1
$ git clone https://mirrors.aliyun.com/homebrew/homebrew-cask.git/ /usr/local/Homebrew/Library/Taps/homebrew/homebrew-cask --depth=1
$ git -C "$(brew --repo homebrew/core)" remote set-url origin https://mirrors.aliyun.com/homebrew/homebrew-core.git/
$ git -C "$(brew --repo homebrew/cask)" remote set-url origin https://mirrors.aliyun.com/homebrew/homebrew-cask.git/
```

* **第五步**: 设置 Homebrew 二进制预编译包镜像。
``` sh
# 清华大学
$ export HOMEBREW_BOTTLE_DOMAIN=https://mirrors.tuna.tsinghua.edu.cn/homebrew-bottles

# 中科大源
export HOMEBREW_BOTTLE_DOMAIN=https://mirrors.ustc.edu.cn/homebrew-bottles

# 阿里源
export HOMEBREW_BOTTLE_DOMAIN=https://mirrors.aliyun.com/homebrew/homebrew-bottles
```
* **结束**