# Config VM Fusion SSH
Window - Virtual Machine Library - right click your machine - connect to SSH - set username and password, then remember the IP address - Save public key of your client into `~/.ssh/authorized_keys` of your VM.

Now you can connect your VM via this command:
```
ssh <username>@<IP>
```

# Run VM Fusion in background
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

# Docker
## Install and setup
1. Update source list
```
sudo chmod 666 /etc/apt/sources.list
```
Comment or remove lines that include cdrom in file `/etc/apt/sources.list`

2. Install
```
curl -L https://releases.rancher.com/install-docker/18.09.sh | sh
```

3. Add your user to the "docker" group then reboot
```
sudo usermod -aG docker <your_vm_username>
sudo reboot
```

4. Login
```
docker login --username=<your_docker_username> --password=<your_password>
```

Take a try with following cmd:
```
docker ps
```

## Uninstall and cleanup
Step 1
```
dpkg -l | grep -i docker
```
To identify what installed package you have:

Step 2
```
sudo apt-get purge -y docker-engine docker docker.io docker-ce  
sudo apt-get autoremove -y --purge docker-engine docker docker.io docker-ce  
```
The above commands will not remove images, containers, volumes, or user created configuration files on your host. If you wish to delete all images, containers, and volumes run the following commands:
```
sudo rm -rf /var/lib/docker
sudo rm /etc/apparmor.d/docker
sudo groupdel docker
sudo rm -rf /var/run/docker.sock
```

# Install python
```
sudo apt install python-pip
sudo apt install python2.7
```

# Install kubectl
```
sudo apt-get update && sudo apt-get install -y apt-transport-https
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee -a /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubectl
```

# zsh
## Install
```
sudo apt install zsh -y
sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"

```
## zsh plugins
#### Install following plugins
```
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-completions ~/.oh-my-zsh/custom/plugins/zsh-completions
git clone https://github.com/johanhaleby/kubetail.git ~/.oh-my-zsh/custom/plugins/kubetail
```
#### Install autojump
```
git clone git://github.com/wting/autojump.git
cd autojump
./install.py or ./uninstall.py

```
Add line `[ -s /home/shuo/.autojump/etc/profile.d/autojump.sh ]] && source /home/shuo/.autojump/etc/profile.d/autojump.sh` above line `plugins=(git)` in `~/.zshrc`

#### Activate the plugins in ~/.zshrc:
Modify line `plugins=(git)` to `plugins=(git zsh-syntax-highlighting zsh-autosuggestions zsh-completions kubetail)` in `~/.zshrc`

## Theme
```
cd ~/.oh-my-zsh/custom/themes
wget https://raw.githubusercontent.com/TimothyYe/mydotfiles/master/lambda-mod.zsh-theme
```
Modify line `ZSH_THEME=` to `ZSH_THEME="lambda-mod"` in `~/.zshrc`

## Import `.profile`
Add line `[[ -e ~/.profile ]] && emulate sh -c 'source ~/.profile'` above line `plugins=(git ` in `~/.zshrc`

## Alias
Add following lines at the end of `~/.zshrc`:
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

# Git
## Config your git
```
git config --global -e
```
Add following lines into the config files
```
[credential]
    helper = store
[user]
    name = <Your Name>
    email = <Your Email>
[alias]
    br = branch
    ca = commit -a
    ci = commit
    co = checkout
    st = status
    oln = log --pretty=oneline --since='2 days ago' --color --graph --abbrev-commit
    olg = log -p -1 --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%ci) %C(bold blue) <%an>%Creset' --abbrev-commit
    lg = log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%ci) %C(bold blue) <%an>%Creset' --abbrev-commit
    amend = !git log -n 1 --pretty=tformat:%s%n%n%b | git commit -F - --amend
    zip = !git archive --format zip master --output
    zipHead = !git archive --format=zip HEAD --output
    rmd = !git ls-files -d  -z | xargs -0 git rm
    df = diff
    lb = log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold cyan)%aD%C(reset) %C(bold green)(%ar)%C(reset)%C(bold yellow)%d%C(reset)%n''         %C(white)%s%C(reset) %C(dim white)- %an%C(reset)' --all
```
## Set login info 
```
echo "https:{<username>}:{<password>}@github.com" > ~/.git-credentials
```
## Add ssh key in your online github Settings.

# GRPC
```
go get -u -v google.golang.org/grpc

mkdir protoc-3.7.1
cd protoc-3.7.1
wget https://github.com/protocolbuffers/protobuf/releases/download/v3.7.1/protoc-3.7.1-linux-x86_64.zip
unzip protoc*.zip
sudo mv bin/protoc /usr/local/bin/
cd ..
rm -rf protoc-3.7.1

go get -u github.com/golang/protobuf/protoc-gen-go

```
