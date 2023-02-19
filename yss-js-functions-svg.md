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

