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

Ok now save changes by pressing CTRL-x and y and confirm by entre. Let's test it. 

### testing grafana

Assuming that we are still in proot-distro of debian we need to change directory to grafana home directory.

_@proot-debian$ cd /usr/share/grafana_

_@proot-debian$ grafana-server_

you should see a lot of logs info logs on a screen. When it quiets down 
open web browser and go to http://192.168.43.241:3000 your ip address can be different. You should be welcomed witch grafana login screen. :)

ok

now we need to make it starting by it self. To kill process CTRL-c in the terminal were we enterd grafana-server command. Ender command

_@proot-debian$ cd_

to go to home directory

_@proot-debian$ nano ./sGrafana.sh

enter this into file

`#!/bin/bash

cd /usr/share/grafana

grafana-server
`

to save CTRL-x and y and enter to confirm. next permissions to execute this as a script is.

_@proot-debian$ chmod +x ./sGrafana.sh_

file is now executable. 

exit proot-debian by writing 

_@proot-debian$ exit_

you will get logout and prompt will go back to ~$ | 
you are in termux terminal. Now add grafana as a service in termux. 
command.

_$ nano ./startGrafana.sh_

`
#!/data/data/com.termux/files/usr/bin/sh

proot-distro login debian -- /root/sGrafana.sh
`

and CTRL-X and y and confirm with enter to exit.

Change permissions by executing.

_$ chmod +x ./startGrafana.sh_

So now we have a script in termux terminal to start proot-debian and after login to it it will start grafana. Nice!

Wee need to add all of this to services.

_$ cd $PREFIX/var/service/_

_$ mkdir grafana_

_$ mkdir -p ./grafana/log_

_$ ln -sf $PREFIX/share/termux-services/svlogger $PREFIX/var/service/grafana/log/run_

_$ nano ./grafana/run_

in file we need to add

`#!/data/data/com.termux/files/usr/bin/sh

exec /data/data/com.termux/files/home/startGrafana.sh 2>&1
`

to save CTRL-x and y and enter to confirm. Commands 

_$ chmod +x ./grafana/run_

to make it executable :) 


_$ sv up grafana_

_$ sv-enable grafana_

Restart termux and check if all is ok by going to web browser and adress http://192.168.43.241:3000

