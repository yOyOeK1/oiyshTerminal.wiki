## Legend:

- [x] [Info from deb package](#Automatic-information-from-otdmp-nrf-http-api-plc-debcontrol)

- [x] [Dependencies](#Dependencies)

 . - [otdmp-nrf-http-api-plc](#otdmp-nrf-http-api-plc)

 . - [is doing it....](#is-doing-it)

 . - [if q {json}](#if-q-{json})

 . - [status](#status)

 . - [screenshots](#screenshots)

 . - [notes](#notes)






## Automatic information from otdmp-nrf-http-api-plc .deb/control

Package: otdmp-nrf-http-api-plc

Version: 0.0.3

Section: otdm

Priority: optional

Architecture: all

Depends: otdm-tools, otdm-tools-packitso, otdmp-nrf-http-api-db

#Recommends: python3-pip, python3-apt | python-apt

#Pre-Depends: otdm-installer (>=0.1) | otdm-installer-dummy (>=0.1)

Maintainer: B. Ceglik  <yoyoek@wp.pl>

Tag: oiyshTerminal, otdm, packitso

Description: Http api to help with plcs in the system. What there is, get some details, statistics. All over http and json as result. Now passing stuff from packitso ...   *This is a automatic build from packitso.json to .deb Wed 15 Mar 2023 12:38:27 PM EST packitsoSh.sh (0.0.7.17)*



## Dependencies:
    
otdm-tools
otdm-tools-packitso
otdmp-nrf-http-api-db
#Pre-Depends:
otdm-installer
(>=0.1)
otdm-installer-dummy
(>=0.1)


---


## otdmp-nrf-http-api-plc

   Is for getting information about your plc's in your system. So if you can do http you can have some interaction / information about this system. This a one place to explore ins and outs lets say ...

## is doing it....

First of all it's working at http://....:1880/plc

Second is that all queries to it need to be send in headers. Example curl to get echo from api...

```bash
curl -H 'q: {"echo": "abc"}' http://192.168.43.220:1880/plc | jq '.'
```

**Returns** {json} 

```json
{
  "msg": "echoBackAPI: abc END ECHO",
  "exitCode": 0
}
```

## if q {json}

"echo" {string} - will echo string back as json

"lsTopics" {string} - any string but key will return topics in system

 "stats" {string:tName} - to get statistics on topic

## status

in progress

- [x] listing db topics
  
  - [x] statistics

- [ ] listing virtual topics

- [ ] topic type information / staticsics ( so description of leaf / sensor )
  
  - [ ] type of msg / string / int / need some post processing / scale?
  
  - [ ] name of it
  
  - [ ] unit name

  

## screenshots

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/otdmp-nrf-http-api-plc/data/data/com.termux/files/home/.otdm/p-nrf-http-api-plc/ss_allGlory.png)

*in all it's glory. On left flow in Node-RED. On right terminal with statistics of one of the topics*

## notes

---
        

---
## otdm family:


[index](./otdm-index)  [otdmp-nrf-http-api-plc](./otdmp-nrf-http-api-plc)  