# Dotfiles

A collection of files with dots.

## Fonts

Install all fonts from the [fonts](https://github.com/samialfhaily/dotfiles/tree/main/.zsh/fonts) folder then open Terminal → Preferences → Profiles → Text, click Change under Font and select MesloLGS NF family.

## Environment

Install Homebrew

```zsh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Clone the repository

```zsh
git clone --recursive --bare git@github.com:samialfhaily/dotfiles.git ~/.dotfiles
```

Checkout repository

```zsh
alias dotfiles='/usr/bin/git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME'
dotfiles config --local status.showUntrackedFiles no
dotfiles checkout
dotfiles submodule update
```

Install dependencies

```zsh
brew bundle --file .brew/Brewfile
```

---
Reference: https://www.ackama.com/what-we-think/the-best-way-to-store-your-dotfiles-a-bare-git-repository-explained/