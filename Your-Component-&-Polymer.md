Appmaker components are built with the help of a framework called [Polymer](http://www.polymer-project.org/). It's a neat framework that helps you built your own custom HTML elements. In this guide, we'll show you the basics of what you need to know about Polymer! We'll be using the Counter Component from the [Getting Started](https://github.com/mozilla-appmaker/start-here/) repo.

You can jump to the [full Polymer docs](http://www.polymer-project.org/docs/polymer/polymer.html), or follow along!

####We'll take a look at...

1. [Working with Attributes](Your-Component-%26-Polymer#working-with-attributes)
2. [Data Binding](Your-Component-%26-Polymer#data-binding)
3. [Web Events](Your-Component-%26-Polymer#web-events)
4. [Selecting Nodes](Your-Component-%26-Polymer#selecting-nodes)
5. [Lifecycle Methods](Your-Component-%26-Polymer#lifecycle-methods)

### Working with Attributes
Polymer has some cool tricks for handling attributes. Our counter element has three attributes: __unit__, __increment__, and __value__.

```
<polymer-element name="ceci-counter" extends="ceci-element" attributes="unit increment value">
```

####Getting or setting an attribute 

To set an attribute value, we can include the default value directly in the element tag like this.

```
<polymer-element name="ceci-counter" extends="ceci-element" attributes="unit increment value" value="5">
```

We can also set it in the Polymer definition...

```
value : 0,
```

Or use the __this.attributeName__ shorthand inside of a method in our element.

```
this.value = 0;
```

We can also use the classic standby...
```
this.setAttribute("value","0")
```

####Tracking changes
When an attribute changes, Polymer will automatically look for and fire an attributeChanged function with the corresponding name. Here's how the counter component handles changes to the __increment__ attribute.

```
incrementChanged: function(oldValue, newValue) {
  this.increment = Number(this.increment) || 0;
}
```

### Data Binding

Polymer allows you bind special template variables in of your element's markup to it's attributes, properties and methods. The counter component uses this data binding to display the __value__ attribute and the __displayUnit__ property, like this...

```
<div class="count-wrapper">
  <span class="count">{{value}}</span>
  <span class="count-label">{{displayUnit}}</span>
</div>
```

So when the count changes, the element will be automatically updated.

### Web Events
Polymer provides a shorthand for binding common events to methods inside an element as well. The following demonstrates using a click handler to fire off a method. Notice that you can use the data binding stuff from above to refer to methods as well!

```
<button on-click="{{clickHandler}}" />
```

```
clickHandler : function(){ console.log("I done been clicked!") }
```

You can use this shorthand for all common web events like: 
* keypress
* mouseenter
* [And many more!](https://developer.mozilla.org/en-US/docs/Web/Reference/Events)

###Selecting Nodes
Polymer has some cool shorthand for selecting nodes with an __id__ attribute. You can select a node with __id="jumbo"__ using...

```
this.$.jumbo
```

For other types of selectors, it's best to use the __shadowRoot__ combined with a querySelector. So, for selecting a node with __class="important"__

```
this.$.shadowRoot.querySelector(".important")
```

### Lifecycle Methods

Polymer has some neat [lifecycle methods](http://www.polymer-project.org/docs/polymer/polymer.html#lifecyclemethods) that you can use in your component.

#### The Ready Method
You'll probably make use of the __ready__ method. The counter sure does, let's take a look...

```
ready: function() {
  this.increment = Number(this.increment) || 1;
  this.value = Number(this.value) || 0;
  this.super();
  this.displayUnit = this.unit;
  this.updateUnit();
}
```

The __ready__ method is a great place to initialize all your properties and attributes.


###The enteredView Method
The counter doesn't use this method, but we've found it to be more useful than the __ready__ method selecting or modifying the element's DOM.