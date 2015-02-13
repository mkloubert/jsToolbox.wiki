# $jsTB.funcs.isArray(obj) function

Checks if an object is an array or not.

## Syntax

```javascript
$jsTB.funcs.isArray(obj);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| obj  | Object  | The object to check.  |

## Result

Is array or not.

## Examples

```javascript
var obj1 = ['TM', 'MK'];
var obj2 = 'TM+MK';
var obj3 = null;

// (true)
var res1 = $jsTB.funcs.isArray(obj1);
// (false)
var res2 = $jsTB.funcs.isArray(obj2);
// (false)
var res3 = $jsTB.funcs.isArray(obj3);
```


