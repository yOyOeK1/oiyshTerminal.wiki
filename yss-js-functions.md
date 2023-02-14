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
<dt><a href="#cl">cl(msg)</a></dt>
<dd><p>function to  console.log ing.... try to use this one to
    silence down interface</p>
</dd>
<dt><a href="#moveOnPath">moveOnPath(objToMove, objPath, posNormal)</a> ⇒ <code>nothing</code></dt>
<dd><p>function to  move object over path in .svg object by name</p>
</dd>
<dt><a href="#putText">putText(objName, text, align, chars)</a> ⇒ <code>nothing</code></dt>
<dd><p>function to  put text in .svg object by name</p>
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

<a name="cl"></a>

## cl(msg)
function to  console.log ing.... try to use this one to
	silence down interface

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| msg | <code>string</code> | The msg to console.log |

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

