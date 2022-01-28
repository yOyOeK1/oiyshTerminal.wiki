First of all we need some stuff :)
termux is a first thing to install. It will provide us witch linux shell where we can run apps, scripts, ..... It's nice if you have android > 7.0 then you can get newest version of termux from f-droid. Why f-droid not play store. hymmm rules and regulations ? Me by you can do do many things with it :P

* termux  assuming that you have android >= 7.0 
go to termux.com Get some reading or jump to f-droid and get latest com.termux. When I'm writing it 0.118 is the newest version available. ~97Mb 
install it on the device (android based).
you will get a termux icon and after starting it you will be welcomed with black window and text / terminal.

For now we will use phone...
in termux terminal you will have ~$ |

~ - is your current directory ~ mean home directory

$ - is there

and blinking currsor sine 
 

first update upgrade and sshd to start using laptop or pc with keyboard and mouse not the screen. But you will be able to write all steps direcly in termux terminal.

_pkg update_ 

will update termux installd things to up to date versions.

_pkg install termux-services openssh mc wget_

will install termux-services app it will maintain services and other apps what we will have running in background providing us with some services sshd, mqtt, mysql, bash scripts, python scripts, ..... more info on subject https://wiki.termux.com/wiki/Termux-services

openssh (optional) I don't whant to write a lot of things on phone so in my case is to have a way to make editing and have access to termux terminal from my laptop
It need file editing 

_nano ../usr/var/service/sshd/run_
you will have a starting sentence of sshd I'm adding 
-p 2222
to have port 2222 for sshd
CTRL + x
y
entre
restart termux

mc nice file manager

wget for downloading things from internet.

_passwd_

to set password for your oiyshTerminal - ssh client password login

_sv-enable sshd_

_sv up sshd_

restart termux

### testing sshd
in android setting -> wifi -> advanced or settings -> about phone -> status
you will find wifi ip address in my case it's 192.168.43.241 yours can be different 

in termux terminal execute command
_ps -aux | grep sshd_

you shoud have a list of process's running with sshd sentence. one of those should be .../sshd -p 2222 -D -e -R .....


`#!/data/data/com.termux/files/usr/bin/sh
exec sshd -p 2222 -D -e 2>&1`

If so ! GOOD

now on laptop or pc use ssh client to log to your phone / tablet to check if it's working.

I'm using linux so in my case it's operation of opening terminal and command

_ssh -p 2222 192.168.43.241_

It's first login I'm prompt with a authontication steps for public ssh [Yes]
 and prompt for password. 
If all is ok you will see same content of terminal as on the phone/tablet. !




### restarting termux
from termux terminal on device CTRL - d then setting in android -> apps -> find termux "force stop"



Termux is install'd it's a beginning...
