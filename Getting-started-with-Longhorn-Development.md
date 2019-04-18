# Setting up for Longhorn development
This page will go over setting up your environment for development work on the current version of longhorn. Since longhorn involves in system programming, it should be tested in Linux environment. If you want to use IDE GoLand in your MacOS, you may need to set up a remote linux server.


# Installations
## Config GoLand + remote server
### Sync your code with remote server
1. Click Tools -> Deployment ->  Configuration -> “+” button

    1. Choose SFTP

    2. In Connection 
        1. Host: IP address of the remote server
        2. User Name: user name of the remote host
        3. Authentication: choose Key pair, find your private key path (usually `~/.ssh/id_rsa`)
        4. Root path: click Autodetect

    3. In Mappings
        1. Local path: your repo path
        2. Deployment path: the corresponding repo path on your remote host

2. Click Tools -> Deployment -> Options
    Upload changed files automatically to the default server: choose Always or On explicit save action

Warning: Since the local repo and the remote repo are different local repos from git perspective, please keep git commit operations in the same local repo.

### Run go fmt on explict save
  Click GoLand -> Preference -> Tools -> File Wathcers -> "+" button -> choose "go fmt"


## Trash
  Trash is a dependency management tool written by Rancher for use with rancher. You'll only need this to update your dependencies. See more info here:
  [Trash - Go ./vendor manager](https://github.com/rancher/trash)

  `go get -u github.com/rancher/trash`

  Warning: Please run trash in **case sensitive file system**, otherwise you may encounter "Permission denied" issues. By default, the filesystem of **Mac OS is case insensitive**.


## Install docker

  `curl -L https://releases.rancher.com/install-docker/18.09.sh | sh`

  You can choose other version here:

  [install-docker supported by rancher](https://github.com/rancher/install-docker)

  Then add user in 'docker' group:

  `sudo usermod -aG docker $USER`


## Install Go
Install the latest version of go

  `sudo add-apt-repository ppa:longsleep/golang-backports`

  `sudo apt-get update`

  `sudo apt-get install golang-go`

You should add the gopath bin directory to your path. Add the following to your `.profile` or `.bashrc` or other shell file

  `export GOPATH=$HOME/go`

  `export PATH=$PATH:$GOPATH/bin`


## Install open-iscsi package

  `sudo apt install -y open-iscsi`


## Install jq package

  `sudo apt-get install jq`


## Install pip and then python 2.7

  `sudo apt install python-pip`

  `sudo apt install python2.7`



# Development
## Components
For backend, Longhorn is consists of [longhorn-manager](https://github.com/rancher/longhorn-manager), [longhorn-engine](https://github.com/rancher/longhorn-engine) and [backupstore](https://github.com/rancher/backupstore), along with [longhorn-tests](https://github.com/rancher/longhorn-tests) as integration tests.

## How to update dependencies (libs in `/vendor`)
You will see `vendor.conf` in the project root directory. This `.conf` file contains all libs with specific version the project needs. You can type `trash` command to update dependencies.

## How to debug my commit
Because all things are containerized, you should package your project as docker image and upload them to your DockerHub. 