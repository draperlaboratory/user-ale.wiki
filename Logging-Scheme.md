> [Wiki](Home) ▸ **Logging Scheme**

In order to properly model the behavior of the user, a user or system action needs to be composed of several fields.

##Example Log Message
```javascript
var msg = {
  activity: 'alter',
  action: 'slide',
  element: {
    id: this.getAttribute('id'),
    type: 'slider',
    group: 'query_group',
    sub: 'handle'
  },
  source: 'user',
  tags: ['query', 'parameter']
};
log(msg);
})
```
##Activity:
A highlevel description of what is being done
- add - (e.g. **add** a layer to map, **add** a row to a table)
- remove - (e.g. **remove** a node from a graph)
- select - (e.g. click a row in a table, click a point on a map)
- deselect - (e.g. )
- enter - (e.g. )
- leave - (e.g. )
- inspect - (e.g. )
- alter - (e.g. resize a column in a table)
- hide - (e.g. minimize a window)
- show - (e.g. )
- open - (e.g. )
- close - (e.g. )
- perform - (e.g. )

##Action
More specific description of what is being done (partial list):
- click
- drag
- mouseover
- mouseout
- slide
- zoom
- pan

##Element
This contains information about what element is being logged
###Element ID
The DOM ID (or other unique ID)
###Element Type

Examples (or see [complete list](https://github.com/draperlaboratory/user-ale/wiki/Elements)):
- accordian
- button
- canvas
- checkbox
- combobox

###Element Group
Groupname this element belongs to (element groups shall be enumerated during instantiation of userale).
 
A tool is usually split into 3 - 10(ish) groups, each having a common theme; this helps give context to user and system actions.

###Sub Element (optional)
A more specific part of the element described earlier.  Examples include Layer of a Map, Handle of a Slider, Edge of a Graph, or Label of a textbox