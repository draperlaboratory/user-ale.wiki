**User-ALE** or the User Activity Logging Engine, is a logging mechanism used to quantitatively assess the behavioral and cognitive state of a data analyst while interacting with Big Data Exploitation Systems (BDES).

In order to quantitatively measure the cognitive state of the user and to develop data-driven models of the analysts workflow state, tool developers can log the interactions analysts have with their tools.  

# Getting Started
## Installing

Download the latest version of the User-ALE Library and webworker here:

* [User-ALE Library](https://raw.githubusercontent.com/draperlaboratory/user-ale/master/userale.js)
* [Webworker](https://raw.githubusercontent.com/draperlaboratory/user-ale/master/userale-worker.js)

Include User-ALE into your page:

```html
<script src="js/userale.js" charset="utf-8"></script>
```

## Using
Instantiate **User-ALE**:

```javascript
var ale = new userale({
    loggingUrl: 'http://192.16.1.100', //The url of the User-ALE logging server.
    toolName: 'testTool', //The name of your tool
    toolVersion: '0.1', //The semantic version of your tool
    elementGroups: [ //A list of element groups used in your tool (see below)
      'map_group',
      'input_group',
      'top',
      'dropdown_group',
      'button_group',
      'query_group'
    ],
    workerUrl: 'js/userale-worker.js', //The location of the User-ALE webworker file
    debug: true, //Whether to log messages to console
    sendLogs: false //Whether or not to send logs to the server (useful during testing)
});
```

###Element Groups
Your average tool can naturally be segmented into groups where the elements in each group are all geared towards the same task.  **User-ALE** needs to know about these groups.

For example, the following figure shows an example tool with 4 main groups:
* A Query group that allows the user to adjust some query parameters
* A Chart group that shows a timeline and donut chart
* A Table group that has some tabular data
* A Map group that shows some geospatial data
![](https://raw.githubusercontent.com/draperlaboratory/user-ale/gh-pages/img/Letter.png)

These element groups could be passed into **User-ALE** like so:
```javascript
var ale = new userale({
    ...
    elementGroups: [ //A list of element groups used in your tool (see below)
      'top',
      'map_group',
      'query_group',
      'chart_group',
      'table_group',
    ],
    ...
});
```

The group `top` is used to handle all actions on the main window, such as scrolling, etc.

Register **userale**
```javascript
ale.register();
```

Log a **user action**, by logging the [activity](Logging-Scheme#activity), the [action](Logging-Scheme#action), the element ID the user is interacting with, the [element type] (Logging-Scheme#element-type), the element group (a string defined during instantiation), the source of 'user', and list of tags to help define some other meaningful words, such as if this action deals with a 'query' or is altering 'visual' elements:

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

Log a **system** action (a system action is any action that is a consequence of a user action, and that **changes the pixels on the screen**).  In this case the user is interacting with the slider, but this action could have variety of consequences, such as altering a label, zooming in on a map, etc.  As the developer you can choose to log these immediately following the user action, or in different parts of your code, but ensure that source is marked **system**:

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
    ale.log(msg);


    var msg = {
      activity: 'alter',      
      elementType: 'slider',
      elementGroup: 'query_group',
      elementSub: 'label',
      source: 'system',
      tags: ['query']
    };
    ale.log(msg);
  })
```

If for some reason it is impossible to determine whether the source of the action was directly from the user, or from the system, please mark the source as **UNK**.


## Quick Startup Demo
We have provided the logging server and an example client as a Vagrant image so that you may play with logging locally. It is located under [demo](https://raw.githubusercontent.com/draperlaboratory/user-ale/master/demo).

### Install Dependencies

- Install Vagrant
	- https://www.vagrantup.com
- Install VirtualBox
	- https://www.virtualbox.org/wiki/Downloads

### If behind a proxy, modify Vagrantfile
- Modifiy the vagantfile to point to your proxy. 
- Don't forget to add "http://" as leaving that off may break apt-get in the vagrant vm
- Example: config.proxy.http="http://1.2.3.4:5678"
- If your host system is also the proxy (e.g. CNTLM): setting the proxy as http://127.0.0.1:3128 or localhost may confuse the Vagrant VM and prevent net access

### Startup Vagrant ELK and Developer

This will provision the base box which is an Ubuntu 14.04 machine. The ELK server is running on http://192.16.1.100 while the developer box is running on http://192.16.1.10

    vagrant up elk
    vagrant up developer

### Go to Kibana Dashboard here: http://192.16.1.100:5601

### Send logs by going here: http://192.16.1.10/test