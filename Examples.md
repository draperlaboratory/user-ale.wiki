# Dropdown Menu
![](https://raw.githubusercontent.com/draperlaboratory/user-ale/gh-pages/img/examples/dropdown.png)

Here, we can see that the user is clicking _Moscow, Russia_ in a Drop-down List.  We log this by noting the following:
* the elementType is 'dropdownlist' (see [here](Elements) for a complete list)
* the elementSub is 'dropdownitem'
* the activity is 'perform' (see [here](Logging-Scheme#activity) for a complete list)

```javascript
$('.dropdown-item').click(function () {
  var msg = {
    activity: 'perform',
    action: 'click',
    elementId: this.getAttribute('id'),
    elementType: 'dropdownlist',
    elementSub: 'dropdownitem',
    elementGroup: 'query_group',   
    source: 'user',
    tags: ['query'],
    meta: 'Moscow, Russia'
  };
  ale.log(msg);
})    
```