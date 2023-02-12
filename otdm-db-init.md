
otdm-db-init

It will install if not installed in the system mariadb or mysql. Then it will
set it up as it's in .otdm/config.json section mysql

---
          

## Depends:

[otdm-tools](./otdm-tools.md)
mariadb-static
mariadb-server
mariadb

---
        

### Automatic information from  otdm-db-init .deb/control

Package:otdm-db-init

Version: 0.1.21

Section: base

Priority: optional

Architecture: all

Depends: otdm-tools, mariadb-static | mariadb-server | mariadb

Recommends: mariadb-client

Maintainer: Bartlomiej Ceglik <yoyoek@wp.pl>

Homepage: https://github.com/yOyOeK1/oiyshTerminal

Description: It will install if not installed then setup mariadb or mysql

  ass it's settup in .otdm/config.json in section .mysql

## CHANGELOG

dpkg (0.1)
  [ B.Ceglik ]
  * installs on termux
  * installs end setup mariadb or mysql service
  -- B.Ceglik <yoyoek@wp.pl  22-12-25
