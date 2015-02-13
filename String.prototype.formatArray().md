# String.prototype.formatArray([args]) method

Handles the string as format string and returns the formatted version.

The behaviour is similar to the [String.Format()](https://msdn.microsoft.com/en-us/library/System.String.Format%28v=vs.110%29.aspx) method of the [.NET-Framework](https://en.wikipedia.org/wiki/.NET_Framework).

## Syntax

```javascript
String.prototype.formatArray([args]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| args  | Array  | [OPTIONAL] The arguments for the format string.  |

## Result

The formatted string.

## Examples

```javascript
// 'TM+MK'
var res1 = '{0}+{1}'.formatArray(['TM', 'MK']);
// '1+2+3=6'
var res2 = '{1}+{3}+{0}={2}'.formatArray([3, 1, 6, 2]);
```