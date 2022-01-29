Grafana is a service to analyze data in some way. It's a set of tools to easy create what you want to see next to another.

We will start in termux terminal or ssh to it. Command

_$ pkp install proot-distro_

it will install proot - we need it to have even more linux enviroment. We will get debian :) we will do it by next command

_$ proot-distro install debian_

it will make all steps to install proot with debian. Let's login to it by using command.

_$ proot-distro login debian_

you need to notice that prompt changed from ~$ | to root@localhost:~# |

we are in debian now. First let's update it by using command

_@proot-debian$ apt update_

_@proot-debian$ apt upgrade_

_@proot-debian$ apt install wget libfontconfig1_  

now you can check what is the newest version of grafana at grafana.com I will use 8.3.4 for debian for armhf 

you can check what you need for your need by entering command

_@proot-debian@ uname -a_

look for arm

for me it's 

`Linux localhost 5.4.0-faked #1 SMP PREEMPT Fri Aug 14 14:03:29 KST 2020 armv7l GNU/Linux`

so I can see arm7vl and when I was installing wget and libfontconfig1 there was a lot of armhf. It's for me hint that I need armv7 or armhf

at https://grafana.com/grafana/download?platform=arm you can find debian ubuntu armv7

for me it's https://dl.grafana.com/enterprise/release/grafana-enterprise_8.3.4_armhf.deb I will download it by using 

_@proot-debian$ wget "https://dl.grafana.com/enterprise/release/grafana-enterprise_8.3.4_armhf.deb"_

it will download it. And then to install it you need to run 

_@proot-debian$ dpkg -i ./grafana-enterprise_8.3.4_armhf.deb_

we need to set some config file by using command

_@proot-debian$ nano /etc/grafana/grafana.ini_

find line ";data = ..." set it to 

`data = /usr/share/grafana`

find ";protocal = ..." set it to 

`protocol = http`

find ";http_port = ..." set it to 

`http_port = 3000`

find ";domain = ...." set it to

`domain = localhost`

CDN...




