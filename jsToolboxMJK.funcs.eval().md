# $jsTB.funcs.eval(code) method

Invokes code globally.

## Syntax

```javascript
$jsTB.funcs.eval(code);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| code  | String  | The code to invoke.  |

## Result
The result of the invokation.

## Examples

```javascript
$jsTB.funcs.eval('alert("This is done globally.");');

// 5979
var res = $jsTB.funcs.eval('5979;');
```