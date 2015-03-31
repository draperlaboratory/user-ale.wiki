**User-ALE** or the User Activity Logging Engine, is a logging mechanism used to quantitatively assess the behavioral and cognitive state of a data analyst while interacting with Big Data Exploitation Systems (BDES).

In order to quantitatively measure the cognitive state of the user and to develop data-driven models of the analysts workflow state, tool developers can log the interactions analysts have with their tools.  

# Getting Started
## JavaScript Helper library
Instantiate **userale**

```javascript
var ale = new userale({
    loggingUrl: 'http://192.168.86.100',
    toolName: 'testTool',
    toolVersion: '0.1',
    elementGroups: [
      'map_group',
      'input_group',
      'top',
      'dropdown_group',
      'button_group',
      'query_group'
    ],
    workerUrl: 'js/userale-worker.js',
    debug: true,
    sendLogs: false
});
```
Register **userale**
```javascript
ale.register();
```

Log a user action:
```javascript
$('.btn').mouseover(function () {
  var msg = {
        activity: 'inspect',
        action: 'mouseover',
        elementId: this.getAttribute('id'),
        elementType: 'button',
        elementGroup: 'button_group',   
  source: 'user',
  tags: ['submit', 'query']
  };
  ale.log(msg);
})            
```

Log a system action (a system action is any action that is a consequence of a user action, and that **changes the pixels on the screen**):
```javascript
$('.slider')
  .on("slidestart", function (event, ui) {
    var msg = {
      activity: 'alter',
      action: 'slide',     
      elementId: this.getAttribute('id'),
      elementType: 'slider',
      elementGroup: 'query_group',
      elementSub: 'handle'
      source: 'user',
      tags: ['parameter', 'query']
    };
    log(msg);


    var msg = {
      activity: 'alter',      
      elementType: 'slider',
      elementGroup: 'query_group',
      elementSub: 'label',
      source: 'system',
      tags: ['query]
    };
    log(msg);
  })
```

As you can see, we are first logging the *user action* which corresponds to the user interacting with the slider, but this in turn logs a system action that describes how the label of the slider is changing.


## Logging Server
Clone the latest version of User-ALE
    
    git clone https://github.com/draperlaboratory/user-ale.git

Start the development ELK stack:
   
    vagrant up

Check out test page:
- http://192.168.86.10:8080/test

Check out Kibana:
- http://192.168.86.100:9000/kibana
