
otdm-node-red-installer

Installer for Node-red on debianish operating systems. It will install nodejs and
all stuff needed by basic oiyshTerminal installation.

---
          

## Depends:

nodejs-lts
nodejs
[otdm-tools](./otdm-tools.md)
wget

---
        

### Automatic information from  otdm-node-red-installer .deb/control

Package:otdm-node-red-installer

Version: 0.1.42

Section: base

Priority: optional

Architecture: all

Depends: nodejs-lts | nodejs, otdm-tools, wget

Recommends: proot, npm

Maintainer: Bartlomiej Ceglik <yoyoek@wp.pl>

Homepage: https://github.com/yOyOeK1/oiyshTerminal

Description: It will install Node-red stuff around oiyshTerminal

## CHANGELOG

dpkg (0.1)
  [ B.Ceglik ]
  * for termux fix restarting service steps
  * installer for termux
  * installs and setup Node-red on debianish operating systems
  -- B.Ceglik <yoyoek@wp.pl  23-02-06
