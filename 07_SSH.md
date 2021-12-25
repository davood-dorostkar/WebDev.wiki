## Install SSH
> This is not required if you setup in vscode.

For Linux:
```
sudo apt update
sudo apt upgrade
sudo apt install openssh-server
sudo systemctl enable ssh
sudo systemctl start ssh
```
For [windows](https://docs.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse) 

## Check SSH
```
ssh -V
sudo systemctl status ssh
```

## Install in VScode
install extension: `Remote - SSH`

## Connect to a host
default port is `22`
```
ssh username@ipAddress
```
to change port:
```
ssh username@ipAddress -p port
``` 
## Connect without Auth
1. go to folder `C:\Users\username\.ssh`

2. make a pirvate/ public key pair:
```
ssh-keygen -t rsa -b 4096
```
`id_rsa` is private, `id_rsa.pub` is public

3. go to server in `~/.ssh`

4. if the file `authorized_keys` exists go to 5, otherwise rename the file `id_rsa.pub` to `authorized_keys`

5. copy the contents of your public key to the end of it

6. add these to your ssh config file in local system (~/.ssh/config):
```
  PreferredAuthentications publickey
  IdentityFile "C:\Users\username\.ssh\id_rsa"
```

> You can also access the config file in vscode with : `ctrl+shift+p` then:

![](https://github.com/davood-dorostkar/WebDev/blob/main/images/ssh-config-command.JPG)

The config file seeems like:

![](https://github.com/davood-dorostkar/WebDev/blob/main/images/ssh-config.jpg)

start the ssh in vscode:

![](https://github.com/davood-dorostkar/WebDev/blob/main/images/ssh-start.jpg)

## Set multiple hosts
![](https://github.com/davood-dorostkar/WebDev/blob/main/images/ssh-multiple.png)