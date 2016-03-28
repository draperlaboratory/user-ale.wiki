> [Wiki](Home) ▸ **Examples**

## Dropdown Menu
![](https://raw.githubusercontent.com/draperlaboratory/user-ale/gh-pages/img/examples/dropdown.png)

Here, we can see that the user is clicking _Moscow, Russia_ in a Drop-down List.  We log this by noting the following:
* the elementType is 'dropdownlist' (see [here](Elements) for a complete list)
* the elementSub is 'dropdownitem'
* the activity is 'perform' (see [here](Logging-Scheme#activity) for a complete list)
* the action is 'click'

It is also important we add some additional information such some tags that describe what is being done.  In this case this dropdown sets some query parameters, so we assign the tags: 'query' and 'parameters'.  We can also put in the meta field what was clicked, in this case 'Moscow, Russia'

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
    tags: ['query', 'parameters'],
    meta: 'Moscow, Russia'
  };
  ale.log(msg);
})    
```

## Accordian
![](https://raw.githubusercontent.com/draperlaboratory/user-ale/gh-pages/img/examples/accordian.png)

Here, we can see that the user is clicking the Accordian Title to expand that accordian panel.  We log this by noting the following:
* the elementType is 'accordian' (see [here](Elements) for a complete list)
* the elementSub is 'title'
* the activity is 'perform' (see [here](Logging-Scheme#activity) for a complete list)
* the action is 'click'

It is also important to note that a sequence of cascading actions then take place, such as the expanding of this accordian panel, and possibly the collapsing of the first accordian panel.  To log this activity with User-ALE, we need to also log 2 subsequent system actions.

So together we log 3 messages, the user action describing, what the user actually did, and systems actions that describe the cascading effect. 

```javascript
$('.accordian-title').click(function () {
  var msg = {
    activity: 'perform',
    action: 'click',
    elementId: this.getAttribute('id'),
    elementType: 'accordian',
    elementSub: 'title',
    elementGroup: 'query_group',   
    source: 'user',
  };
  ale.log(msg);

  //Log panel expanding
  var msg = {
    activity: 'open',
    action: 'expand',
    elementId: 'accordian-4',
    elementType: 'accordian',
    elementSub: 'panel',
    elementGroup: 'query_group',   
    source: 'system',
    meta: 'panel4'
  };
  ale.log(msg);

  //Log panel collapsing
  var msg = {
    activity: 'close',
    action: 'collapse',
    elementId: 'accordian-1',
    elementType: 'accordian',
    elementSub: 'panel',
    elementGroup: 'query_group',   
    source: 'system',
    meta: 'panel1'
  };
  ale.log(msg);
})    
```

## Maps

###Dragging
![](https://raw.githubusercontent.com/draperlaboratory/user-ale/gh-pages/img/examples/panmap.png)

Here, we can see that the user is panning the map.  We log this by noting the following:
* the elementType is 'map' (see [here](Elements) for a complete list)
* in this case, there is no elementSub, and so we don't need to provide that
* the activity is 'alter' (see [here](Logging-Scheme#activity) for a complete list)
* the action is 'drag'

We can also put in the meta field where the user dragged to.

```javascript
$('#map').drag(function () {
  var msg = {
    activity: 'alter',
    action: 'click',
    elementId: 'map',
    elementType: 'map',
    elementGroup: 'map_group',   
    source: 'user',
    meta: '42.3601, -71.0589'
  };
  ale.log(msg);
})    
```

### Hovering
![](https://raw.githubusercontent.com/draperlaboratory/user-ale/gh-pages/img/examples/hovermap.png)

Here, we can see that the user is hovering over an element on the map to get more information.  We log this by noting the following:
* the elementType is 'map' (see [here](Elements) for a complete list)
* the elementSub is 'datanode'
* the activity is 'inspect' (see [here](Logging-Scheme#activity) for a complete list)
* the action is 'hover'

We can also put in the meta field information on the element.

```javascript
$('.data-node').hover(function () {
  var msg = {
    activity: 'inspect',
    action: 'hover',
    elementId: 'map',
    elementType: 'map',
    elementSub: 'datanode',
    elementGroup: 'map_group',   
    source: 'user',
    meta: '42.3601, -71.0589 - 22 hits'
  };
  ale.log(msg);
})    
```