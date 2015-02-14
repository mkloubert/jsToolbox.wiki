# $jsTB.page.elements property

Stores page specific elements / selectors.

## Syntax

```javascript
$jsTB.page.elements;
```

## Examples

## Example 1

```html
<div id="myDiv">
  <div></div>
  <p></p>
  <div></div>
</div>
```

```javascript
// best way to add a selector
// to '$jsTB.page.elements'
$jsTB.page.addElement('myChildDivs', '#myDiv div');

// 2
alert($jsTB.page.elements
                .myChildDivs.length);
```
