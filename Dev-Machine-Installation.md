# Config SSH
Window - Virtual Machine Library - right click your machine - connect to SSH - set username and password, then remember the IP address - Save public key of your client into ~/.ssh/authorized_keys
```
ssh <username>@<IP>
```

# Run VM in background
VM Fusion - Preference - General - confirm before closing
Then try to close you VM - Run in background

# Install common tools
sudo apt-get install software-properties-common

# Install vim 
```
sudo add-apt-repository ppa:jonathonf/vim
sudo apt update
sudo apt install vim
```
## Set vim clipboard
```
sudo apt-get install vim-gtk
vim ~/.vimrc
```
Add one line `set clipboard=unnamed`

# Install docker
```
sudo chmod 666 /etc/apt/sources.list
```
Comment or remove lines that include cdrom in file `/etc/apt/sources.list`
```
curl -L https://releases.rancher.com/install-docker/18.09.sh | sh
```

# zsh
## zsh and oh-my-zsh
```
sudo apt install zsh -y
sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"

```
## zsh plugins
```
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-completions ~/.oh-my-zsh/custom/plugins/zsh-completions
git clone https://github.com/johanhaleby/kubetail.git ~/.oh-my-zsh/custom/plugins/kubetail
```

```
git clone git://github.com/wting/autojump.git
cd autojump
./install.py or ./uninstall.py
```
Add line `[ -s /home/shuo/.autojump/etc/profile.d/autojump.sh ]] && source /home/shuo/.autojump/etc/profile.d/autojump.sh`

### Activate the plugins in ~/.zshrc:
Modify line `plugins=( ...... zsh-syntax-highlighting zsh-autosuggestions)`

## Theme
```
cd ~/.oh-my-zsh/custom/themes
wget https://raw.githubusercontent.com/TimothyYe/mydotfiles/master/lambda-mod.zsh-theme
```
Modify line `ZSH_THEME="lambda-mod"`

## Import `.profile`
Add line `[[ -e ~/.profile ]] && emulate sh -c 'source ~/.profile'`

## Alias
```
alias zshconfig="mate ~/.zshrc"
alias ohmyzsh="mate ~/.oh-my-zsh"
alias g="git"
alias k="kubectl"
alias kl="kubectl -n=longhorn-system"
alias kt="kubetail"
alias ktl="kubetail -n longhorn-system"
alias qi="qemu-img"
```

# Install Go
Install the latest version of go
```
sudo add-apt-repository ppa:longsleep/golang-backports
sudo apt-get update
sudo apt-get install golang-go
```
You should add the gopath bin directory to your path. Add the following to your .profile or .bashrc or other shell file
```
export GOPATH=$HOME/go
export PATH=$PATH:$GOPATH/bin
```