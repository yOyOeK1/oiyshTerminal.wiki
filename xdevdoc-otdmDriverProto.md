# otdmDriverProto.py indepth explenation / documentation - coder edition
### otdmDriverProto
 [To index](./yss-js-functions#index)
# Table of Contents

* [otdmDriverProto](#otdmDriverProto)
  * [otdmDriverProto](#otdmDriverProto.otdmDriverProto)
    * [keyWord](#otdmDriverProto.otdmDriverProto.keyWord)
    * [iKey](#otdmDriverProto.otdmDriverProto.iKey)
    * [iUid](#otdmDriverProto.otdmDriverProto.iUid)
    * [isPackitso](#otdmDriverProto.otdmDriverProto.isPackitso)
    * [\_\_init\_\_](#otdmDriverProto.otdmDriverProto.__init__)
    * [getHelp](#otdmDriverProto.otdmDriverProto.getHelp)
    * [getHost](#otdmDriverProto.otdmDriverProto.getHost)
    * [getPort](#otdmDriverProto.otdmDriverProto.getPort)
    * [getSuffix](#otdmDriverProto.otdmDriverProto.getSuffix)
    * [getApiPath](#otdmDriverProto.otdmDriverProto.getApiPath)
    * [getHeaders](#otdmDriverProto.otdmDriverProto.getHeaders)
    * [GETAll](#otdmDriverProto.otdmDriverProto.GETAll)
    * [GET](#otdmDriverProto.otdmDriverProto.GET)
    * [POST](#otdmDriverProto.otdmDriverProto.POST)
    * [DELETE](#otdmDriverProto.otdmDriverProto.DELETE)

<a id="otdmDriverProto"></a>

# otdmDriverProto

<a id="otdmDriverProto.otdmDriverProto"></a>

## otdmDriverProto Objects

```python
class otdmDriverProto()
```

This is a programer documentation for otdmDriverProto. If you want to your owne Driver
 this is a place to be. It's python code explenation of what is in back of the idea and functions.
 This one is running in shell layer in python3. More about otdmTools info is comming....

 ## Plan in this is
 To make tasks simple. Making work will be only by saing what to do but how to make it is
 Handle by selected corect DriverProto. It know if this work is on http API or file system or
 mysql database using some selections. Not important :)
 If you have driverProto for it it is in otdm-
  - [x] You can use your driverProto from yss / bash / otdm- instance
  - [x] one line tasks any ware
  - [ ] will do for using in packitso .deb builder

 By implementing your DriverProto you can extend options and join the family otdm-

 ## Example
 ```bash
 $ otdmTools.py -dfs '/tmp' -oFile '--'
 ```
 *argument dfs if is same as your keyWord your driver will be execute to do the task. `-oFile` store data to output file if -- to stdout.*

 ```bash
 $ otdmTools.py -dfs '/tmp/abc123' -act MKDIR -oFile '--'
 ```
 *`-act` is not GET|POST|DELETE it will try your argument in try So you can put your own function handler and argument vector is pass from otdmTool.py*

 ```bash
 $ tm=`tempfile`;otdmTools.py -forceHost 192.168.43.220 -dnrfByUid "*" \
 -oFile ${tm} >> /dev/null
 cat ${tm} | jq '.[].id'
 ```
 *force different host then in .otdm/config.json / use Node-RED driver proto / GETAll () to `tm` file then jq `.id` from result*

 ```bash
 $ tm=`tempfile`
 outTemp='{"name":.name,"path":.fullPath}'
 otdmTools.py -dfs "/tmp" -oFile ${tm} >> /dev/null
 cat ${tm} | jq '.[] | select( .isFile == false ) | '${outTemp}
```
*Returns only directory from /tmp in array of dicts `{"name":.name,"path":.fullPath}`*
```javascript
.....
    "path": "//tmp/jsdoc-api"
 }
 {
   "name": "pyjsdoc",
   "path": "//tmp/pyjsdoc"
 }
.....
```

 **ver:** 0.2.2


 It's for inhereting and overriting some of it's function / method.

 **There is a name restriction** for new files `otdmDriver`YOURNAME`.py`
 Adding `otdmDriver`YOURNAME`Proto.py` in name will make skip your file in
 plugin init step.

 All your driversProto should to extand by otdmDriverProto

 *nice cmd:  ```python import pdb; pdb.set_trace()```*

<a id="otdmDriverProto.otdmDriverProto.keyWord"></a>

#### keyWord

**keyWord**: string - @overwriteIt important to invoce from arguments from console.

<a id="otdmDriverProto.otdmDriverProto.iKey"></a>

#### iKey

**iKey**: string - @overwriteIt if want to use driver in packitso

<a id="otdmDriverProto.otdmDriverProto.iUid"></a>

#### iUid

**iUid**: string - @overwriteIt if want to use driver int packitso

<a id="otdmDriverProto.otdmDriverProto.isPackitso"></a>

#### isPackitso

**isPackitso**: bool - @overwriteIt important to use in packitso only if ready

<a id="otdmDriverProto.otdmDriverProto.__init__"></a>

#### \_\_init\_\_

```python
def __init__(args, conf, name, suffix)
```

__Arguments__

- __args__: dict - with argumens to parse and look for your inputs
- __conf__: dict - from otdmTools.py instance .otdm/config.json is comming
- __name__: string - to identyfy in .otdm/config.json
- __suffix__: string | dict - to pass some args in instance

<a id="otdmDriverProto.otdmDriverProto.getHelp"></a>

#### getHelp

```python
def getHelp(implemented=0)
```

@overwriteIt - to set your own help as extra. After the default `$ otdmTools.py -h '1'`

<a id="otdmDriverProto.otdmDriverProto.getHost"></a>

#### getHost

```python
def getHost()
```

@overwriteIt - use rest as curl instance for http api HOST:getPort/getSuffix/getApiPath
__Returns__

[string] - host defined from config and iff set handles -forceHost (then call super)

<a id="otdmDriverProto.otdmDriverProto.getPort"></a>

#### getPort

```python
def getPort()
```

@overwriteIt - use rest as curl instance for http api getHost:PORT/getSuffix/getApiPath
__Returns__

[string] - port defined from config

<a id="otdmDriverProto.otdmDriverProto.getSuffix"></a>

#### getSuffix

```python
def getSuffix()
```

@overwriteIt - use rest as curl instance for http api getHost:getPort/suffix/getApiPath
__Returns__

[string] - suffix defined from self.suffix set on super()

<a id="otdmDriverProto.otdmDriverProto.getApiPath"></a>

#### getApiPath

```python
def getApiPath()
```

@overwriteIt - use rest as curl instance for http api getHost:getPort/getSuffix/path
__Returns__

[string] - suffix defined from config

<a id="otdmDriverProto.otdmDriverProto.getHeaders"></a>

#### getHeaders

```python
def getHeaders()
```

@overwriteIt - if want to make http api with this header or overwriteit

<a id="otdmDriverProto.otdmDriverProto.GETAll"></a>

#### GETAll

```python
def GETAll()
```

@overwriteIt - to hendle request of all something like all
__Returns__

[list] - of data some form

<a id="otdmDriverProto.otdmDriverProto.GET"></a>

#### GET

```python
def GET(d)
```

@overwriteIt - to hendle request of single work read
__Arguments__

- __d__: object - to identyfy your work to get it
__Returns__

[list] - data some form file storable json preffered

<a id="otdmDriverProto.otdmDriverProto.POST"></a>

#### POST

```python
def POST(d)
```

@overwriteIt - to hendle request of single work write / make / execute / do taks
__Arguments__

- __d__: object - to put in work as data input to work
__Returns__

[json] - to raport status

<a id="otdmDriverProto.otdmDriverProto.DELETE"></a>

#### DELETE

```python
def DELETE(d)
```

@overwriteIt - to hendle request of deleting / removing / dropping / eresing something like all
__Returns__

[list] - to raport status

