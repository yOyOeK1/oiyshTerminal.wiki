# Index


[- mApp. for fast touche GUI - jQuery Mobile in yss](#mApp-for-fast-touche-GUI---jQuery-Mobile-in-yss)


[- mDoCmd. for communication with tools and bash from any layer ( stdout / stdin )](#mDoCmd-for-communication-with-tools-and-bash-from-any-layer--stdout--stdin-)


[- mMath and string helper](#mMath-and-string-helper)


[- for .svg mOperation helper](#for-svg-mOperation-helper)


[- otdmDriverProto.py indepth explenation / documentation - coder edition](#otdmDriverProtopy-indepth-explenation--documentation---coder-edition)


[- otdmDriverWebCmdSubProcess.py indepth explenation / documentation - coder edition](#otdmDriverWebCmdSubProcesspy-indepth-explenation--documentation---coder-edition)


[- pager. for doing some magic.. with your yss](#pager-for-doing-some-magic-with-your-yss)


[- for Three.js sites to help with animation taskers](#for-Threejs-sites-to-help-with-animation-taskers)


[- for Three.js sites give console renderer and other ingo use on screen ? key](#for-Threejs-sites-give-console-renderer-and-other-ingo-use-on-screen--key)


[- for Three.js sites puts text / OSD](#for-Threejs-sites-puts-text--OSD)


[- for Three.js sites invert / red black / postprocessor](#for-Threejs-sites-invert--red-black--postprocessor)


[- t4y. for Three.js sites with .obj .stl .gbl files](#t4y-for-Threejs-sites-with-obj-stl-gbl-files)


[- example ( Make your site ) - yss site .svg base data from mqtt](#example--Make-your-site----yss-site-svg-base-data-from-mqtt)



---

# mApp. for fast touche GUI - jQuery Mobile in yss
### mApp
 [To index](./yss-js-functions#index)
<a name="mApp"></a>

## mApp
mApp is a helper from oiyshTerminal family - Main class

This one is helping with holding mobile look of your site. Powerd by jQuery Mobile is nice for fingers gui. Fast Big Buttons is what I need when I'm writing. I don't wast to do back button! This class is doing all for you. In area of simple gui for mobile.
**use in**: [yss-otdm](https://github.com/yOyOeK1/oiyshTerminal/wiki/otdm-yss-otdme), [yss-packitso](https://github.com/yOyOeK1/oiyshTerminal/wiki/otdm-yss-packitso), [yss-multisvg](https://github.com/yOyOeK1/oiyshTerminal/wiki/otdm-yss-multisvg)

**Kind**: global class  

* [mApp](#mApp)
    * [.appFrame](#mApp+appFrame) ⇒ <code>string</code>
    * [.makeNiceList](#mApp+makeNiceList) ⇒ <code>string</code>
    * [.lvElement](#mApp+lvElement) ⇒ <code>string</code>
    * [.lvBuild](#mApp+lvBuild) ⇒ <code>string</code>

<a name="mApp+appFrame"></a>

### mApp.appFrame ⇒ <code>string</code>
function returns Basic Frame of a page. if needed back or goTo button is there to use

**Kind**: instance namespace of [<code>mApp</code>](#mApp)  
**Returns**: <code>string</code> - to put it for example as `$('#htmlDyno').html( returnStr )`;  

| Param | Type | Description |
| --- | --- | --- |
| args | <code>json</code> | to set up thinks in frame. |

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| args | <code>json</code> | The default values for frame arguments |
| args.goTo | <code>string</code> | if set then past to `pager.goToByHash(goTo)` to move without reloading |
| args.backButton | <code>string</code> | if set then past to `onclick="backButton"` |
| args.title | <code>string</code> | to put page header title |
| args.content | <code>string</code> | to put your content in frame |

**Example**  
```javascript
 $("#htmlDyno").html( mApp2.appFrame({
   "content":"Hello world",
   "goTo": "pager.goToByHash('pageByName=test functions')"
 }) );
 ```
*will put in htmlDymo div html element App Frame with Hello world in it.
 bonus go to button to go to test functions page.*

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/ySS_calibration/screenShots/ss_mApp_frame.png)
<a name="mApp+makeNiceList"></a>

### mApp.makeNiceList ⇒ <code>string</code>
wraps data with rule `key: <b>val</b></br>` fast !!

**Kind**: instance namespace of [<code>mApp</code>](#mApp)  
**Returns**: <code>string</code> - ready to put in your div or other place  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>dict</code> | expect dict of keys: vals |

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| data | <code>dict</code> |  |
| data['key' | <code>string</code> | key is a name to use as description of a value |
| data.key | <code>string</code> | value to display strong |

<a name="mApp+lvElement"></a>

### mApp.lvElement ⇒ <code>string</code>
to make your stuff in lightning speed wrap your data to nice stuff.

**Kind**: instance namespace of [<code>mApp</code>](#mApp)  
**Returns**: <code>string</code> - to put it for example as `$('#htmlDyno').html( returnStr )`;  

| Param | Type | Description |
| --- | --- | --- |
| head | <code>string</code> | set head of list view item |
| content | <code>string</code> \| <code>json</code> | if {string} then put as content of item |
| link | <code>string</code> | [''=DefultValue] - not set link at all or if set put `<a href="#" noclick="link"...` over all item |

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| content | <code>object</code> | set more custome things like |
| content.img | <code>string</code> | url for image to put on left of item |
| content.content | <code>string</code> \| <code>dict</code> | put it as content or if {dict} set do automaticly a list of parameters in item. it will make `key: <strong>value</strong>` |
| content.tip | <code>string</code> \| <code>dict</code> | set head  tip cloud in right top corner of item |
| content.class | <code>string</code> | set extra class at `<h2 class="..` try `ui-body-b` |
| content.content | <code>object</code> | if is dict then do expect that is a {"key":1,"index":23} |
| content.content | <code>dict</code> | if dictionary then use rule `key: <strong>val</strong><br>` |
| content.tip | <code>dict</code> | if dictionary then use rule `key: <strong>val</strong><br>` |

**Example**  
```javascript
 tr+= this.app.lvBuild({
  "header": "files in directory:",
  "headerTip": items.length,
  "items": items
 });
```
A fast way to get consistance look

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/ySS_calibration/screenShots/ss_mAppLvBuilderImages.png)
 ![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/ySS_calibration/screenShots/ss_mAppLvBuilderData.png)
<a name="mApp+lvBuild"></a>

### mApp.lvBuild ⇒ <code>string</code>
Build in easy way list view customizable and fast touch freandly!

**Kind**: instance namespace of [<code>mApp</code>](#mApp)  
**Returns**: <code>string</code> - to put it for example as `$('#htmlDyno').html( returnStr )`;  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>string</code> \| <code>json</code> | if {string} directly element in frame of list view |

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| data | <code>object</code> | if {json} set up thinks in list view to build |
| data.header | <code>string</code> | sets header of list view |
| data.headerTip | <code>string</code> | sets header tip / noti info |
| data.items | <code>string</code> \| <code>array</code> \| <code>json</code> | array of Objects `mApp.lvElement` to list view |
| data.searchOn | <code>bool</code> | [true=DefaultValue] |

# mDoCmd. for communication with tools and bash from any layer ( stdout / stdin )
### mDoCmd
 [To index](./yss-js-functions#index)
<a name="mDoCmd"></a>

## mDoCmd
Class mDoCmd is a helper from oiyshTerminal family - Main class

**Kind**: global class  

* [mDoCmd](#mDoCmd)
    * [new mDoCmd()](#new_mDoCmd_new)
    * [.cmdWork](#mDoCmd+cmdWork)
    * [.pH](#mDoCmd+pH)
    * [.cmdStdOut](#mDoCmd+cmdStdOut)
    * [.otdmArgs(args, callBack)](#mDoCmd+otdmArgs)
    * [.doCmd(cmd, updateObj, callBack)](#mDoCmd+doCmd)
    * [.doSh(cmd, updateObj, cbFunc)](#mDoCmd+doSh)
    * [.doShExitCodeChk(cmd, updateObj, cbFuncOk, cbFuncErr, rAsJson)](#mDoCmd+doShExitCodeChk)
    * [.cbOnCmdGetReturnDONE(data)](#mDoCmd+cbOnCmdGetReturnDONE)
    * [.onWSMessageCallBackWork_onStatusDONE(r)](#mDoCmd+onWSMessageCallBackWork_onStatusDONE)
    * [.otdmCallBackWebCmdSubProcess()](#mDoCmd+otdmCallBackWebCmdSubProcess)

<a name="new_mDoCmd_new"></a>

### new mDoCmd()
you can make a instace of it to use it to run cmd communication support.
 It can do command, update on stdout/in , callbacks,....
 mqtt and otdm-nrf-yss are making a bridge from bash or otdmTool.py to
 mqtt. Then using function from this class you can interact with process or
 only make some bash work.

 **Check** otdmTool.py site [otdmDriverWebCmdSubProcess - documentation](./xdevdoc-otdmDriverProto-web-cmd-sub-process)

<a name="mDoCmd+cmdWork"></a>

### mDoCmd.cmdWork
To know if still running. true (running..)

**Kind**: instance property of [<code>mDoCmd</code>](#mDoCmd)  
<a name="mDoCmd+pH"></a>

### mDoCmd.pH
To identify current command communication topic

**Kind**: instance property of [<code>mDoCmd</code>](#mDoCmd)  
<a name="mDoCmd+cmdStdOut"></a>

### mDoCmd.cmdStdOut
To collect data stdout from cmd from shell

**Kind**: instance property of [<code>mDoCmd</code>](#mDoCmd)  
<a name="mDoCmd+otdmArgs"></a>

### mDoCmd.otdmArgs(args, callBack)
Methode run to command from **otdmTools** and get result - call back on finish.

**Kind**: instance method of [<code>mDoCmd</code>](#mDoCmd)  

| Param | Type | Description |
| --- | --- | --- |
| args | <code>json</code> | json structure of arguments pass same way as you use `otdmTools.py` Argument is a key and value is value. |
| callBack | <code>object</code> | can be not set - then only dump to cl( ... ) will pass `data`, `result` as arguments |

**Example**  
```javascript
 this.mDoCmd.otdmArgs({
  "dfs": "/tmp/abc",
  "act": "MKDIR"
  },(data,res)=>{cl("ok");});
 ```
 *will console.log out "ok" on done.*
**Example**  
```javascript
this.mDoCmd.otdmArgs({
  "dfs": "/tmp"
  },(data,res)=>{cl(data);});
```
*will console.log out list of files and directories*
<a name="mDoCmd+doCmd"></a>

### mDoCmd.doCmd(cmd, updateObj, callBack)
Methode to run command from **bash layer** and get live conection with stdin / stdout. It use `pH` as a key in creating new mqtt topic to establish trafic. Running process. So you can intercact with thread.

**Kind**: instance method of [<code>mDoCmd</code>](#mDoCmd)  

| Param | Type | Description |
| --- | --- | --- |
| cmd | <code>array</code> | array example:["ls","/tmp"] structure of arguments pass same way as you use `otdmTools.py` Argument is a key and value is value. |
| updateObj | <code>string</code> | id of html element will update status of app stdout |
| callBack | <code>object</code> | can be not set - then only dump to cl( ... ). Will pass data, result arguments if callBack is set then pass (`data` ,`result`) arguments |

<a name="mDoCmd+doSh"></a>

### mDoCmd.doSh(cmd, updateObj, cbFunc)
Methode to run command from **bash layer** and get live conection with stdin / stdout. It use `pH` as a key in creating new mqtt topic to establish trafic. Running process. So you can intercact with thread.

**Kind**: instance method of [<code>mDoCmd</code>](#mDoCmd)  

| Param | Type | Description |
| --- | --- | --- |
| cmd | <code>string</code> | example: "df -h | grep sda" |
| updateObj | <code>string</code> | id of html element will update status of app stdout |
| cbFunc | <code>object</code> | can be not set - then only dump to cl( ... ). Will pass data, result arguments if callBack is set then pass (`data` ,`result`) arguments |

<a name="mDoCmd+doShExitCodeChk"></a>

### mDoCmd.doShExitCodeChk(cmd, updateObj, cbFuncOk, cbFuncErr, rAsJson)
Methode to run command from **bash layer** and get live conection with stdin / stdout. It use `pH` as a key in creating new mqtt topic to establish trafic. Running process. So you can intercact with thread. Plast it do exitCode check for you.

**Kind**: instance method of [<code>mDoCmd</code>](#mDoCmd)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| cmd | <code>string</code> |  | example: "df -h | grep sda" |
| updateObj | <code>string</code> |  | id of html element will update status of app stdout |
| cbFuncOk | <code>object</code> |  | calledback on OK `exitCode:0` can be not set - then only dump to cl( ... ). Will pass data, result arguments if callBack is set then pass (`data` ,`result`) arguments |
| cbFuncErr | <code>object</code> |  | calledback on Error `exitCode:!0` can be not set - then only dump to cl( ... ). Will pass data, result arguments if callBack is set then pass (`data` ,`result`) arguments |
| rAsJson | <code>bool</code> | <code>true</code> | true:default if true return in json if false as it came |

<a name="mDoCmd+cbOnCmdGetReturnDONE"></a>

### mDoCmd.cbOnCmdGetReturnDONE(data)
Default callback methode for `.otdmArgs` methode on DONE. Will only spit to console.log the result.

**Kind**: instance method of [<code>mDoCmd</code>](#mDoCmd)  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>json/string</code> | json / string tipically if all is ok then get json. |

<a name="mDoCmd+onWSMessageCallBackWork_onStatusDONE"></a>

### mDoCmd.onWSMessageCallBackWork\_onStatusDONE(r)
Methode to update worker live connection is it DONE. Put it in your site **onMassageCallBack** if you want to update status or run next one. If running not starting text.

**Kind**: instance method of [<code>mDoCmd</code>](#mDoCmd)  

| Param | Type | Description |
| --- | --- | --- |
| r | <code>json</code> | incomming msg from websocket server. it will look for owne topic with `pH` as key. if done will come sets end of `cmdWork` to false. |

<a name="mDoCmd+otdmCallBackWebCmdSubProcess"></a>

### mDoCmd.otdmCallBackWebCmdSubProcess()
Default callback methode for `.doCmd` methode. Will only spit to console.log the result.

**Kind**: instance method of [<code>mDoCmd</code>](#mDoCmd)  
# mMath and string helper
### mMath
 [To index](./yss-js-functions#index)
## Functions

<dl>
<dt><a href="#toDegrees">toDegrees(rad)</a> ⇒ <code>number</code></dt>
<dd><p>function to  radian to convert to degrees</p>
</dd>
<dt><a href="#toRad">toRad(angle)</a> ⇒ <code>number</code></dt>
<dd><p>function to  degrees to convert to radians</p>
</dd>
<dt><a href="#degToHdg">degToHdg(deg)</a> ⇒ <code>String</code></dt>
<dd><p>function to  get degrees to &quot;001&quot; 3 char str</p>
</dd>
<dt><a href="#mMapVal">mMapVal(val, minI, maxI, minO, maxO, inLimits)</a> ⇒ <code>number</code></dt>
<dd><p>function to  making map in range</p>
</dd>
<dt><a href="#storeIt">storeIt(key, val, forMs, inLimits)</a></dt>
<dd><p>function to store data for later...</p>
</dd>
<dt><a href="#avgIt">avgIt(key, forMs, toMs)</a> ⇒ <code>number</code></dt>
<dd><p>function to avg it - to avg key value in storage</p>
</dd>
</dl>

<a name="toDegrees"></a>

## toDegrees(rad) ⇒ <code>number</code>
function to  radian to convert to degrees

**Kind**: global function  
**Returns**: <code>number</code> - - The degrees  

| Param | Type | Description |
| --- | --- | --- |
| rad | <code>number</code> | The radian to convert to degrees |

<a name="toRad"></a>

## toRad(angle) ⇒ <code>number</code>
function to  degrees to convert to radians

**Kind**: global function  
**Returns**: <code>number</code> - - The radian  

| Param | Type | Description |
| --- | --- | --- |
| angle | <code>number</code> | The degrees to convert to radian |

<a name="degToHdg"></a>

## degToHdg(deg) ⇒ <code>String</code>
function to  get degrees to "001" 3 char str

**Kind**: global function  
**Returns**: <code>String</code> - - The 3 char degrees "001"  

| Param | Type | Description |
| --- | --- | --- |
| deg | <code>number</code> | The degrees |

<a name="mMapVal"></a>

## mMapVal(val, minI, maxI, minO, maxO, inLimits) ⇒ <code>number</code>
function to  making map in range

**Kind**: global function  
**Returns**: <code>number</code> - - The value with map set ..  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| val | <code>number</code> |  | The value to convert |
| minI | <code>number</code> |  | The minimum on input |
| maxI | <code>number</code> |  | The maximum on input |
| minO | <code>number</code> |  | The minimum on output |
| maxO | <code>number</code> |  | The maximum on output |
| inLimits | <code>bool</code> | <code>false</code> | = (def: false) - The maximum on output |

<a name="storeIt"></a>

## storeIt(key, val, forMs, inLimits)
function to store data for later...

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| key | <code>number</code> | The key to identyfy this value |
| val | <code>number</code> | The value to store |
| forMs | <code>number</code> | The store for how many ms. |
| inLimits | <code>bool</code> | = (def: false) - The maximum on output |

<a name="avgIt"></a>

## avgIt(key, forMs, toMs) ⇒ <code>number</code>
function to avg it - to avg key value in storage

**Kind**: global function  
**Returns**: <code>number</code> - - The avg of key value ..  

| Param | Type | Description |
| --- | --- | --- |
| key | <code>number</code> | The key to identyfy the value in storage |
| forMs | <code>number</code> | The ms of sample to avg |
| toMs | <code>number</code> | The ms o point |

# for .svg mOperation helper
### mOperation
 [To index](./yss-js-functions#index)
## Functions

<dl>
<dt><a href="#cl">cl(msg)</a></dt>
<dd><p>function to  console.log ing.... try to use this one to
    silence down interface</p>
</dd>
<dt><a href="#rotateSvgSetRC">rotateSvgSetRC(objName, objNameRc, ang)</a> ⇒ <code>nothing</code></dt>
<dd><p>function to  rotate object over center of other object in .svg object by name</p>
</dd>
<dt><a href="#rotateSvg">rotateSvg(objName, haveRotateCenter, ang)</a> ⇒ <code>nothing</code></dt>
<dd><p>function to  rotate object over center point in .svg object by name</p>
</dd>
<dt><a href="#moveOnPath">moveOnPath(objToMove, objPath, posNormal)</a> ⇒ <code>nothing</code></dt>
<dd><p>function to  move object over path in .svg object by name</p>
</dd>
<dt><a href="#putText">putText(objName, text, align, chars)</a> ⇒ <code>nothing</code></dt>
<dd><p>function to  put text in .svg object by name</p>
</dd>
</dl>

<a name="cl"></a>

## cl(msg)
function to  console.log ing.... try to use this one to
	silence down interface

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| msg | <code>string</code> | The msg to console.log |

<a name="rotateSvgSetRC"></a>

## rotateSvgSetRC(objName, objNameRc, ang) ⇒ <code>nothing</code>
function to  rotate object over center of other object in .svg object by name

**Kind**: global function  
**Returns**: <code>nothing</code> - - Set rotation of object over obejct in .svg on screen  

| Param | Type | Description |
| --- | --- | --- |
| objName | <code>string</code> | The object name in .svg |
| objNameRc | <code>stirng</code> | The object2 name to rotate over it center |
| ang | <code>number</code> | The angle in deg |

<a name="rotateSvg"></a>

## rotateSvg(objName, haveRotateCenter, ang) ⇒ <code>nothing</code>
function to  rotate object over center point in .svg object by name

**Kind**: global function  
**Returns**: <code>nothing</code> - - Set rotation of object over obejct in .svg on screen  

| Param | Type | Description |
| --- | --- | --- |
| objName | <code>string</code> | The object name in .svg |
| haveRotateCenter | <code>bool</code> | if true then look for [object name]RC (rotation center) |
| ang | <code>number</code> | The angle in deg |

<a name="moveOnPath"></a>

## moveOnPath(objToMove, objPath, posNormal) ⇒ <code>nothing</code>
function to  move object over path in .svg object by name

**Kind**: global function  
**Returns**: <code>nothing</code> - - Set position of object on the path in .svg on screen  

| Param | Type | Description |
| --- | --- | --- |
| objToMove | <code>string</code> | The object name in .svg to move |
| objPath | <code>string</code> | The object name in .svg to path over |
| posNormal | <code>number</code> | The position on the path 0...1 |

<a name="putText"></a>

## putText(objName, text, align, chars) ⇒ <code>nothing</code>
function to  put text in .svg object by name

**Kind**: global function  
**Returns**: <code>nothing</code> - - Set text to .svg on screen  

| Param | Type | Description |
| --- | --- | --- |
| objName | <code>string</code> | The object name in .svg |
| text | <code>string</code> | The text to put in .svg |
| align | <code>string</code> | The aligment definition [c|r|] |
| chars | <code>number</code> | The to limit length |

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

# otdmDriverWebCmdSubProcess.py indepth explenation / documentation - coder edition
### otdmDriverWebCmdSubProcess
 [To index](./yss-js-functions#index)
# Table of Contents

* [otdmDriverWebCmdSubProcess](#otdmDriverWebCmdSubProcess)
  * [otdmDriverWebCmdSubProcess](#otdmDriverWebCmdSubProcess.otdmDriverWebCmdSubProcess)
    * [keyWord](#otdmDriverWebCmdSubProcess.otdmDriverWebCmdSubProcess.keyWord)

<a id="otdmDriverWebCmdSubProcess"></a>

# otdmDriverWebCmdSubProcess

<a id="otdmDriverWebCmdSubProcess.otdmDriverWebCmdSubProcess"></a>

## otdmDriverWebCmdSubProcess Objects

```python
class otdmDriverWebCmdSubProcess(otdmSubProc, otdmDriverProto)
```

to access it use:
`$ otdmTools.py -webCmdSubProcess ......`

Web cmd sub precess driverProto brings bash and pips to a game of oiyshTerminal and otdm-tools.
It's to run somethin externaly on different instance of otdm-tools or localy but event starting it
can be a web page javascript funcion invoque. Or as a element in any of your dayly tasks.

Brings bash layer to web page or Node-red.

For me updating system repository

### Extra args for this driver
`-stdout` [string] if set then result of command returns to stdout -> `-oFile` of subrocess two not only mqtt
```bash
$ curl 'http://localhost:1880/yss/?otdmQ:\{"webCmdSubProcess":"\[ls,/tmp,|,grep,313\]","pH":"66","stdhttp":"yes"\}'
```
*to get `ls` with `313` words in it, from host localhost. Return [array] of elements. Last element is [int] = -1 (end of process)*

## Example

```bash
$ otdmTools.py -pH "pH84946_91997" -oFile "/tmp/ee.json" -webCmdSubProcess \
'[cat,/data/data/com.termux/files/home/.otdm/config.json,|,jq,"keys in conf: "+keys[],-r]'
```
Return on mqtt subP/pH84946_91997/line
```bash
0:keys in conf: grafana
1:keys in conf: mqtt
2:keys in conf: mysql
3:keys in conf: node-red
4:keys in conf: otdm
```
*This will `can` file in `bash pipe` it to `jq` parse it in `jq` add prefix. Result is send to mqtt at subP/pH84946_91997*

```bash
$ otdmTools.py -webCmdSubProcess "[mplayer,/myMusic.mp3]" -pH "pH93419_" -oFile "--"
```
This will start mqtt topic
- subP/pH93419_/status - will public starting or done
- subP/pH93419_/line - will give line by line from command
- subP/pH93419_/in - it's a stdin of command so in this example sending p will pause :)

**Check:** helper on javascript site [mDoCmd - documentation](./yss-js-functions-mDoCmd)

or
```bash
# to file result not the subprocess status, cmd running in shell
$ otdmTools.py -pH "pH84" -oFile "/tmp/res11.json" -webCmdSubProcess '[sh,-c,echo "abc" | grep "ab333"; echo $?]' -stdout 1

```

<a id="otdmDriverWebCmdSubProcess.otdmDriverWebCmdSubProcess.keyWord"></a>

#### keyWord

**keyWord**  **webCmdSubProcess**

# pager. for doing some magic.. with your yss
### sPager
 [To index](./yss-js-functions#index)
<a name="sPager"></a>

## sPager
Class sPager is a helper from oiyshTerminal family - Main class
But we should refer to instance `pager` Nice!

This one is helping managing sites. Having menu shaders and work with Screens manager. This is only a documentation to help you how to use it to do somethin you want!

**Kind**: global class  

* [sPager](#sPager)
    * [.setPage(pageNo)](#sPager+setPage)
    * [.goToByHash(url)](#sPager+goToByHash) ⇒ <code>string</code>

<a name="sPager+setPage"></a>

### sPager.setPage(pageNo)
Methode - **not recomendet** shortest way to set now a different site but not the best. Check `.goToByHash()`

**Kind**: instance method of [<code>sPager</code>](#sPager)  

| Param | Type | Description |
| --- | --- | --- |
| pageNo | <code>integer</code> | will sec curent site from `this.pages[pageNo]` to set now |

<a name="sPager+goToByHash"></a>

### sPager.goToByHash(url) ⇒ <code>string</code>
**Kind**: instance method of [<code>sPager</code>](#sPager)  
**Returns**: <code>string</code> - correct string to use in `onclick="returnValue"` to sustain back in browser. Passing arguments and not reload ish  

| Param | Type | Description |
| --- | --- | --- |
| url | <code>string</code> | in zone of yss |

**Example**  
```javascript
// clean way to change a page and ads timestamp
// at end as updater to reduce chaching
pager.goToByHash('pageByName=pack it so');
```

---
# for Three.js sites to help with animation taskers
### t4y_ani
 [To index](#)
<a name="T4y_ani"></a>

## T4y\_ani
Three.js for yss - animation helper and tasker
is accessable by t4y global object. It's a instance of it to use.

**Kind**: global class  
<a name="T4y_ani+doAni"></a>

### t4y_ani.doAni(itd, whatToDo)
methode to animate object in scene

**Kind**: instance method of [<code>T4y\_ani</code>](#T4y_ani)  

| Param | Type | Description |
| --- | --- | --- |
| itd | <code>object</code> | The object t4y.otsce.getObjectByName("nameOfObjectInScane") |
| whatToDo | <code>json</code> | can make: { 'rotateY': mag } |


---
# for Three.js sites give console renderer and other ingo use on screen ? key
### t4y_console
 [To index](#)
<a name="T4y_console"></a>

## T4y\_console
Three.js for yss - console.log infos
by hitting "h" on Three.js site it will responce as terminal in
console.
is accessable by t4y global object. It's a instance of it to use.

**Kind**: global class  

---
# for Three.js sites puts text / OSD
### t4y_putText
 [To index](#)
<a name="T4y_putText"></a>

## T4y\_putText
Three.js for yss - put text
is accessable by t4y global object. It's a instance of it to use.

**Kind**: global class  
<a name="T4y_putText+putText"></a>

### t4y_putText.putText(msg, args)
methode to put text on screen

**Kind**: instance method of [<code>T4y\_putText</code>](#T4y_putText)  

| Param | Type | Description |
| --- | --- | --- |
| msg | <code>string</code> | The msg to put |
| args | <code>json</code> | The arguments example:    { name :"HDGText", - name of object in scren        color: 0xf0a32a,        size: 5,        replace: "HDGText",        handle: 'cb',        x:-20,        y:2,        z: -43,        ry:-20,        extrude: .5    } |


---
# for Three.js sites invert / red black / postprocessor
### t4y_shader
 [To index](#)
<a name="T4y_shader"></a>

## T4y\_shader
Three.js for yss - postprocessor actions.
can invert / red black all things on scren and is compatible with
yss shader.
is accessable by t4y global object. It's a instance of it to use.

**Kind**: global class  
# t4y. for Three.js sites with .obj .stl .gbl files
### three4yss
 [To index](./yss-js-functions#index)
<a name="Three4Yss"></a>

## Three4Yss
Three.js for yss - Main class
is accessable by t4y global object. It's a instance of it to use.

**Kind**: global class  
<a name="Three4Yss+getHtmlAfterLoad"></a>

### three4Yss.getHtmlAfterLoad(glbFileModel, extras)
methode to init your scene frome file.

**Kind**: instance method of [<code>Three4Yss</code>](#Three4Yss)  

| Param | Type | Description |
| --- | --- | --- |
| glbFileModel | <code>string</code> | The path to .glb file |
| extras | <code>json</code> | extsas to pass: {      //'camPos': [12.530088021598306, 62.72307047093599, 26.921712853935578],      //'camRot': [-0.945604247598529, 0.16391450066952107, 0.22234511182624667],      'controls': false,      'lightPos': [0,80,-80],      'camDeb': false    } |

# example ( Make your site ) - yss site .svg base data from mqtt
### yssPageExample
 [To index](./yss-js-functions#index)
<a name="s_basicSailPage"></a>

## s\_basicSailPage
It is init on start by pager.
Example yss site with description how to do it your self.
This class need to be in directory of your project.

This is minimum of overwriting to set up your page. or grab blank :)

**Kind**: global class  
**See**: [this code on - GitHub](https://github.com/yOyOeK1/oiyshTerminal/tree/main/ySS_calibration/sites/basic_sail)  

* [s_basicSailPage](#s_basicSailPage)
    * [new s_basicSailPage()](#new_s_basicSailPage_new)
    * [.getName](#s_basicSailPage+getName) ⇒
    * [.getDefaultBackgroundColor](#s_basicSailPage+getDefaultBackgroundColor) ⇒
    * [.getHtml](#s_basicSailPage+getHtml) ⇒
    * [.svgDyno](#s_basicSailPage+svgDyno) ⇒
    * [.looperIter()](#s_basicSailPage+looperIter)
    * [.getHtmlAfterLoad()](#s_basicSailPage+getHtmlAfterLoad)
    * [.svgDynoAfterLoad()](#s_basicSailPage+svgDynoAfterLoad)
    * [.onMessageCallBack(r)](#s_basicSailPage+onMessageCallBack)

<a name="new_s_basicSailPage_new"></a>

### new s\_basicSailPage()
overtire with your constructions...

<a name="s_basicSailPage+getName"></a>

### s_basicSailPage.getName ⇒
**Kind**: instance property of [<code>s\_basicSailPage</code>](#s_basicSailPage)  
**Returns**: [string] - name of your site

overtire function and set your site title  
<a name="s_basicSailPage+getDefaultBackgroundColor"></a>

### s_basicSailPage.getDefaultBackgroundColor ⇒
**Kind**: instance property of [<code>s\_basicSailPage</code>](#s_basicSailPage)  
**Returns**: [string] - html hex color definition of your background

overtire function and set default background color of your site  
<a name="s_basicSailPage+getHtml"></a>

### s_basicSailPage.getHtml ⇒
**Kind**: instance property of [<code>s\_basicSailPage</code>](#s_basicSailPage)  
**Returns**: [string] - to put in htmlDyno

overtire function
need to return html of your site  
<a name="s_basicSailPage+svgDyno"></a>

### s_basicSailPage.svgDyno ⇒
**Kind**: instance property of [<code>s\_basicSailPage</code>](#s_basicSailPage)  
**Returns**: [xmlObject] - xml object

overtire functon and set
need to return xml object of .svg or nothing  
<a name="s_basicSailPage+looperIter"></a>

### s_basicSailPage.looperIter()
overtire methode and set
looper if you need one

**Kind**: instance method of [<code>s\_basicSailPage</code>](#s_basicSailPage)  
<a name="s_basicSailPage+getHtmlAfterLoad"></a>

### s_basicSailPage.getHtmlAfterLoad()
overtire methode and set
will be called after .getHtml

**Kind**: instance method of [<code>s\_basicSailPage</code>](#s_basicSailPage)  
<a name="s_basicSailPage+svgDynoAfterLoad"></a>

### s_basicSailPage.svgDynoAfterLoad()
overtire methode and set
invoke after .svgDyno()

**Kind**: instance method of [<code>s\_basicSailPage</code>](#s_basicSailPage)  
<a name="s_basicSailPage+onMessageCallBack"></a>

### s_basicSailPage.onMessageCallBack(r)
overtire function / methode
call on every msg comming from webSocket /ws/yss
it's a place to put your callbacks

**Kind**: instance method of [<code>s\_basicSailPage</code>](#s_basicSailPage)  

| Param | Type | Description |
| --- | --- | --- |
| r | <code>json</code> | incomming msg to process.  this is a place to put your callbacks.  expocting incomming message to be r = { "topic": "abc/cd", "payload": "11.3" } |


---
**Powered by**: [jsdoc2md](https://github.com/jsdoc2md)
