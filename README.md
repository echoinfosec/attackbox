# Attack Box

To help learn Ansible, I decided to build my security virtual machine using infrastructure as code. I've enjoyed automating the occasionally tedious process of getting everything set up just right, and will continue to update this repository as I find things to add and improvements to make. It uses Ubuntu on VirtualBox, and has been tested on a Linux host. 

## Installation

### Prerequisites

- [Vagrant](https://developer.hashicorp.com/vagrant/docs/installation)
- [Ansible](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html)

### Directions

Clone this directory, then run:

```bash
attackbox/vagrant$ vagrant up
```

If the screen is black or flickers, try toggling the "Enable 3D Acceleration" setting, then rebooting. 

## Vagrant

### Guest Additions

Vagrant will attempt to install VirtualBox Guest Additions from the path `~/.config/VirtualBox/VBoxGuestAdditions_6.1.50.iso`. This can be changed in `vagrant/Vagrantfile`. 

### Shared Folder

The shared folder can be used to move files between the guest and host OS. For the host side, Vagrant looks for a folder named `shared` on the user's desktop. On the guest, it's at `/mnt/shared`. This can be changed in `vagrant/Vagrantfile`. 

## User

The default credentials are `operator:operator`, and can be changed in `ansible/playbook.yaml`. This user has sudo privileges, and is only allowed to login over SSH with a public key. 

### Password

To generate a hash, use the `openssl` utility. Example:

```bash
echo Password123 | openssl passwd -6 -stdin
```

### Configs

- The `tmux.conf` and `vimrc` configs can be modified in the `ansible/roles/primary_user` role's `files` folder
- The `gdbinit` config is in the `ansible/roles/tools-exploit-re` role's `files` folder

## Tools

- Tools are installed in `/opt`
- Most Python packages are installed via `pipx`. A few packages commonly used in shiv scripts are installed in virtual environments at `./pyenv`

## VPN

The `openvpn` role has a folder called `files` for `*.ovpn` files. These will be copied onto the guest in `/root/vpn/`. 
