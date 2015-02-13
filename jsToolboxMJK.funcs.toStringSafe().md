# $jsTB.funcs.toStringSafe(obj) method

Returns an object as string that is NOT `NULL`.

## Syntax

```javascript
$jsTB.funcs.toStringSafe(obj);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| obj  | Object  | The object to convert.  |

## Result

The object as string.

## Examples

```javascript
// '5979'
var res1 = $jsTB.funcs.toStringSafe(5979);
// ''
var res2 = $jsTB.funcs.toStringSafe('');
// ''
var res3 = $jsTB.funcs.toStringSafe(null);
// 'false'
var res4 = $jsTB.funcs.toStringSafe(false);
```