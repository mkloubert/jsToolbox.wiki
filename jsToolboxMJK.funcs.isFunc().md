# $jsTB.funcs.isFunc(obj) function

Checks if an object is a function or not.

## Syntax

```javascript
$jsTB.funcs.isFunc(obj);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| obj  | Object  | The object to check.  |

## Result

Is function or not.

## Examples

```javascript
var obj1 = function() {
};
var obj2 = 'TM+MK';
var obj3 = null;

// (true)
var res1 = $jsTB.funcs.isFunc(obj1);
// (false)
var res2 = $jsTB.funcs.isFunc(obj2);
// (false)
var res3 = $jsTB.funcs.isFunc(obj3);
```


