## Install SSH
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
install extension: Remote - SSH

## Connect to a host
default port is `22`
```
ssh username@ipAddress
```
to change port:
```
ssh username@ipAddress -p port
``` 
