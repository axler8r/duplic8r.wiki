# Overview #
## ZSH ##
### Startup files ###
The following list shows which files are read by zsh. The files are read, in order, from top to bottom, if the _when_ condition applies. For instance, if the current Z shell is **not** a login shell, all the _login_ files wont get read. A file is not read if it does not exist. If `$ZDOTDIR` is unset, it defaults to `$HOME`.

|                  File | When
|                     -:|-
| `/etc/zshenv`         | always
| `$ZDOTDIR/.zshenv`    | always*
| `/etc/zprofile`       | once at login
| `$ZDOTDIR/.zprofile`  | once at login
| `/etc/zshrc`          | for each interactive shell
| `$ZDOTDIR/.zshrc`     | for each interactive shell
| `/etc/zlogin`         | once at login
| `$ZDOTDIR/.zlogin`    | once at login
| `$ZDOTDIR/.zlogout`   | once at login
| `/etc/zlogout`        | once at logout

### What to use the files for ###
|                  File | What for?
|                     -:|-
| `/etc/zshenv`         | **DON'T**, leave it for sysadmins
| `$ZDOTDIR/.zshenv`    | set paths here
| `/etc/zprofile`       | **DON'T**, leave it for sysadmins
| `$ZDOTDIR/.zprofile`  | prefer `$ZDOTDIR/.zshenv`
| `/etc/zshrc`          | **DON'T**, leave it for sysadmins
| `$ZDOTDIR/.zshrc`     | set options, aliases and functions here
| `/etc/zlogin`         | **DON'T**, leave it for sysadmins
| `$ZDOTDIR/.zlogin`    | set up terminal, **if needed**
| `$ZDOTDIR/.zlogout`   | tare down terminal, **if needed**
| `/etc/zlogout`        | **DON'T**, leave it for sysadmins

Z shell on FreeBSD:
1. `pkg install zsh zsh-autosuggestions zsh-syntaxh-highlighting`
1. add `source /usr/local/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh` to `$ZZDOTDIR/.zshrc`
1. add `source /usr/local/share/zsh-autosuggestions/zsh-autosuggestions.zsh` to `$ZDOTDIR/.zshrc`

## tmux
## Neovim
## ANSI Codes
