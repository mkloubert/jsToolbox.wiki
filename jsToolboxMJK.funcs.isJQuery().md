# $jsTB.funcs.isJQuery(obj) function

Checks if an object is a jQuery object or not.

## Syntax

```javascript
$jsTB.funcs.isJQuery(obj);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| obj  | Object  | The object to check.  |

## Result

Is jQuery object or not.

## Examples

```javascript
var obj1 = $('#TM');
var obj2 = '#MK';
var obj3 = null;

// (true)
var res1 = $jsTB.funcs.isJQuery(obj1);
// (false)
var res2 = $jsTB.funcs.isJQuery(obj2);
// (false)
var res3 = $jsTB.funcs.isJQuery(obj3);
```


