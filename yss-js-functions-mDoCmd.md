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
