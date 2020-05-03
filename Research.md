# Overview
## ZSH
### Startup files
The following list shows which files are read by zsh. The files are read, in order, from top to bottom, if the _when_ condition applies. For instance, if the current Z shell is **not** a login shell, all the _login_ files wont get read. A file is not read if it does not exist.

|                  File | When
|                     -:|-
| `/etc/zshenv`         | always
| `$ZDOTDIR/.zshenv`    | always*
| `/etc/zprofile`       | login
| `$ZDOTDIR/.zprofile`  | login
| `/etc/zshrc`          | interactive
| `$ZDOTDIR/.zshrc`     | interactive
| `/etc/zlogin`         | login
| `$ZDOTDIR/.zlogin`    | login
| `$ZDOTDIR/.zlogout`   | login
| `/etc/zlogout`        | login

## tmux
## Neovim
## ANSI Codes
