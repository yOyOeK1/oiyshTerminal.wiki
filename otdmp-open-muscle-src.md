## Legend:

- [x] [Info from deb package](#Automatic-information-from-otdmp-open-muscle-src-debcontrol)

- [x] [Dependencies](#Dependencies)

 . - [otdmp-open-muscle-rc](#otdmp-open-muscle-rc)

 . - [status](#status)

 . - [screenshots](#screenshots)

 . - [![](https//github.com/yOyOeK1/oiyshTerminal/raw/main/otdmp-open-muscle-src/data/data/com.termux/files/home/.otdm/p-open-muscle-src/ss_ofFlowUdpToWebSocket.png)](#[]httpsgithubcomyOyOeK1oiyshTerminalrawmainotdmp-open-muscle-srcdatadatacomtermuxfileshomeotdmp-open-muscle-srcss_ofFlowUdpToWebSocketpng)

 . - [notes](#notes)






## Automatic information from otdmp-open-muscle-src .deb/control

Package: otdmp-open-muscle-src

Version: 0.0.2

Section: otdm

Priority: optional

Architecture: all

Depends: otdm-tools, otdm-tools-packitso

#Recommends: python3-pip, python3-apt | python-apt

#Pre-Depends: otdm-installer (>=0.1) | otdm-installer-dummy (>=0.1)

Maintainer: B. Ceglik  <yoyoek@wp.pl>

Tag: oiyshTerminal, otdm, packitso

Description: Open-muscle cooperation src bulk   *This is a automatic build from packitso.json to .deb Thu 16 Mar 2023 07:15:16 PM EST packitsoSh.sh (0.0.7.17)*



## Dependencies:
    
otdm-tools
otdm-tools-packitso
#Pre-Depends:
otdm-installer
(>=0.1)
otdm-installer-dummy
(>=0.1)


---


## otdmp-open-muscle-rc

   Is a cooperation with open-muscle to build telemetry instrument as a proof of koncept if OT can !

Open muscle project is at github: https://github.com/turfptax/openmuscle



Data upcomming from sensor in by udp in format json. Example row

```json
{
    'id': 'OM-Band12', 
    'time': (2023, 3, 12, 22, 23, 59, 6, 71), 
    'data': [1336, 5012, 5161, 4917, 5084, 5092, 5181, 5000, 5044, 4832, 5257, 4869], 
    'ticks': 187680, 
    'rec_time': 46.03442692756653
}


```

*this is nice formated for easy reading. Normally data is one line*





There is a Node-RED flow helper to transfer udp upcoming line by line data to something more usable for yss. Then data is send to Websocket layer to show it on yss. This is open what can be done with the data. By sending it to mqtt it will be stored. But there is a lot of it It will be nice to make custom data set in db.



## status

## screenshots

## ![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/otdmp-open-muscle-src/data/data/com.termux/files/home/.otdm/p-open-muscle-src/ss_ofFlowUdpToWebSocket.png)

*flow helper*



![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/otdmp-open-muscle-src/data/data/com.termux/files/home/.otdm/p-open-muscle-src/ss_firtVersionBarsAreMoving.png)

*first vesion bars are moving*

Revamp of interface 

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/otdmp-open-muscle-src/data/data/com.termux/files/home/.otdm/p-open-muscle-src/ss_interfaceRevamp1.png)



## notes

cat ./datasetTWO.txt | while read -r line; do echo $line; echo $line| nc -u localhost 3145 -w 1; done



---
        

---
## otdm family:


[index](./otdm-index)  [otdmp-open-muscle-src](./otdmp-open-muscle-src)  