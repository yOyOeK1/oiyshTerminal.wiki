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

