# jsToolboxMJK.page.addElement(name, selector [, opts]) method

Adds a selector entry to `$jsTB.page.elements`.

## Syntax

```javascript
$jsTB.page.addElement(name, selector [, opts]);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| name  | String  | The name of the element selector.  |
| selector  | mixed  | The selector.  |
| opts  | Object  | [OPTIONAL] Additional options.  |

## Result

The page property value (`$jsTB.page`).

## Examples

### Example 1

```html
<ul id="TM">
  <li class="MK"></li>
  <li class="YS"></li>
  <li class="MK"></li>
</ul>
```

```javascript
// add 'mkElements' entry
// to '$jsTB.page.elements'
$jsTB.page.addElement('mkElements', '#TM .MK');

$jsTB.page.elements
          .mkElements.text('23979');
```

#### Output

```html
<ul id="TM">
  <li class="MK">23979</li>
  <li class="YS"></li>
  <li class="MK">23979</li>
</ul>
```