# Dropdown Menu
![](https://raw.githubusercontent.com/draperlaboratory/user-ale/gh-pages/img/examples/dropdown.png)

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