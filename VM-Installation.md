## Install ubuntu on virtualbox

Download the latest stable version of ubuntu and install it on virtualbox :
`https://ubuntu.com/download/desktop/thank-you?version=20.04.4&architecture=amd64`

## Port settings

Open port 4242(HOST PORT) and 22(GUEST PORT) ssh on virtualbox.

Maybe 4242 will be already taken by an other process, you can modify it by 2424.

## Enable virtualization on the ubuntu machine

`VBoxManage modifyvm VM_NAME_ON_VIRTUAL_BOX --nested-hw-virt on`

## Dependancies for the VM

When the VM is installed. Launch those commands:

```
sudo apt-get upgrade
sudo apt-get update
sudo apt-get install openssh-server
sudo service ssh start
sudo apt-get install vim zsh # optional
```

## Ssh connection to the vm

Generate a key on the main machine and copy paste it into ~/.ssh/authorized_keys on the created vm.

First of all generate a key if you don't have already one on the main machine:

`ssh-keygen`

Then copy it and place it into the authorized_keys of the vm:

```
echo "PUT_THE_GENERATE_KEY_HERE" > ~/.ssh/authorized_keys
chmod 640 ~/.ssh/authorized_keys
sudo service ssh restart
```

## Modify the ssh config files of the vm

Add a line to the /etc/hosts.allow file:
`ALL: ALL`

