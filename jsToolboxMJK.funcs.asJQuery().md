# $jsTB.funcs.asJQuery(obj) method

Returns an object as jQuery selector.


## Syntax

```javascript
$jsTB.funcs.asJQuery(obj);
```


## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| obj  | Object  | The object to convert.  |


## Result

The object as selector or the object itself if it is already a jQuery object.


## Examples

```javascript
var obj1 = $('#TM');
var obj2 = '#MK';

// obj1 itself
var jq1 = $jsTB.funcs.asJQuery(obj1);

// $('#MK');
var jq2 = $jsTB.funcs.asJQuery(obj2);
```