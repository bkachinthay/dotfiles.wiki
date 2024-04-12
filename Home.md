(https://www.atlassian.com/git/tutorials/dotfiles)

alias config='/usr/bin/git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME'

git clone --bare https://github.com/bkachinthay/dotfiles.git $HOME/.dotfiles

config checkout
config config --local status.showUntrackedFiles no

exit and reopen terminal

