**User-ALE** or the User Activity Logging Engine, is a logging mechanism used to quantitatively assess the behavioral and cognitive state of a data analyst while interacting with Big Data Exploitation Systems (BDES).

In order to quantitatively measure the cognitive state of the user and to develop data-driven models of the analysts workflow state, tool developers can log the interactions analysts have with their tools.  

# Getting Started
## Installing

Download the latest version of the JS Library and webworker here:

* [JS Library](https://raw.githubusercontent.com/draperlaboratory/user-ale/master/helper-libs/javascript/userale.js)
* [Webworker](https://raw.githubusercontent.com/draperlaboratory/user-ale/master/helper-libs/javascript/userale-worker.js)

Include User-ALE into your page:

```html
<script src="js/userale.js" charset="utf-8"></script>
```

## Using
Instantiate **userale**:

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
User-ALE parameters:
**loggingUrl:** The url of the User-ALE logging server.
**toolName:** The name of your tool
**toolName:** The name of your tool
**toolName:** The name of your tool


In order to implement User-ALE into your product, it first needs to know a few things about your tool. Your average tool can naturally be segmented into groups where the elements in each group are all geared towards the same task.  User-ALE needs to know about these groups.

For example, the following figure shows an example tool with 4 main groups:
* A Query group that allows the user to adjust some query parameters
* A Chart group that shows a timeline and donut chart
* A Table group that has some tabular data
* A Map group that shows some geospatial data
![](https://raw.githubusercontent.com/draperlaboratory/user-ale/gh-pages/img/Letter.png)

## JavaScript Helper library
Instantiate **userale**, defining all the groups of the application (typical applications have between 3-20)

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


## ELK Stack Getting Started
We also provide the logging server as a Vagrant image so that you may play with logging locally.  

### Install Dependencies

- Install Vagrant
	(This may require downloading the newest version from their website rather than trusting apt-get)
- Install VirtualBox

### If behind a proxy, modify Vagrantfile
- Modifiy the vagantfile to point to your proxy. 
- Don't forget to add "http://" as leaving that off may break apt-get in the vagrant vm
- Example: config.proxy.http="http://1.2.3.4:5678"
- If your host system is also the proxy (e.g. CNTLM): setting the proxy as http://127.0.0.1:3128 or localhost may confuse the Vagrant VM and prevent net access

### Start Vagrant

This will provision the base box which is an Ubuntu 14.04 machine. The Kibana/ELK server is running on http://192.168.86.100 while the developer box is running on http://192.168.86.10

    vagrant up

### Go to Kibana Dashboard at http://192.168.1.100/kibana

### Send logs by going here: http://192.168.1.10/test