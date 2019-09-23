
# *  How to setup Gitbash (Git CLI) in local Laptop:

## 1. Software Installation 
Install "GitHub Desktop" from Travelers Sofware Center

## 2. Software Configuration

### 2.1. Security setup

The Public and Private keys for GitHub need to be generated with your Travelers email id. The public key needs to be configured with your profile in GitHub. The private key needs to be configured with Gitbash local. The complete guide is here : [GitHub](https://help.github.com/en/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

`Following are some highlighted examples of the steps:`

`////////////////// Inside GitBash command promt`

`$ ssh-keygen -t rsa -b 4096 -C "sbasu5@travelers.com"`

`$ copy ~/.ssh/id_rsa/* ./0-keys`

`///////////////// Copy the public key for pasting into GitHub profile`

`$ clip < ./0-keys/id_rsa.pub`

`///////////////// Add the private key`

`$ eval $(ssh-agent -s)`

`$ ssh-add ./0-keys/id_rsa`

`///////////////// Testing Connection`

`$ ssh -T -v git@github.prodlb.travp.net`

`///////////////// Editing configuration file with vi editor. Alternatively, try notepad`

`$ git config --global --edit`

`-----------------------------------------------------------`

`[user]`

        `name = sbasu5`

        `email = sbasu5@travelers.com`

`[http]`

        `sslcainfo=C:/Sanjib/Worspace_Github/0-keys`

        `sslbackend=schannel`

`-----------------------------------------------------------`

`///////////////// Verify GitBash Configuration`

`$ git config -l --show-origin`
 

### 3. Download the repository 

Following are steps:

`///////////////// Download the repository`

`$ git clone https://github.prodlb.travp.net/bi/cf_bi_maas_router.git`

`///////////////// Verification after clone`

`$ dir -l`

`$ cd cf_bi_maas_router/`

`$ git status`

 # * Git Command Cheat-Sheet
[Git Command lines] (https://github.github.com/training-kit/downloads/github-git-cheat-sheet.pdf)

