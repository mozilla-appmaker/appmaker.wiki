So you want to make a component?
That's great, we want to work with you! In this guide you'll learn  what components are, how they are built, how to make your own and finally how to submit your finished component to Appmaker.

## Part 1 - What is a Component

Components are the basic building blocks of Appmaker apps. Things like headings, buttons or counters are all components -- small, distincts units of functionality or UI that can be linked together to create a complex app.

### How do components communicate?
Components can broadcast and listen on colored channels. A component can have any  number of named broadcast or listener methods, which a component author can configure in the Appmaker designer. Broadcast and listener methods  can also be configured to be on by default.

In the Appmaker app designer view, the Broadcasts are configured on the  right-hand side of each component, the Listeners on the left.

### An example
In  this example, the Button component broadcasts a "Click" message when  clicked or tapped, and the Counter listens to it with it's CountUp method, increasing the counter.

LINK LINK LINK

###How are Components Built?
Components are built with HTML, CSS & Javascript using a framework called 
[Polymer](http://www.polymer-project.org/polymer.html).

Let's look at the Counter component to get started.
[Counter Component Repo](https://github.com/mozilla-appmaker/component-counter)

The bulk of the functionality is in the component.html file
[component.html](https://github.com/mozilla-appmaker/component-counter/blob/gh-pages/component.html)

### Component Name
The component name is set in three places. 

**The component tag**

``
<polymer-element name="ceci-counter" extends="ceci-element" attributes="unit increment value>
``

**The ceci-definition**

``
<script type="text/json" id="ceci-definition">
``

**The Polymer definition**

``
Polymer("ceci-counter", {
``


### Broadcasts
A component can have no or many broadcast methods. Here's Counter component's `count` broadcast. It sends out the value of the current. Defining a broadcast method this way exposes it in the UI inside of the Appmaker designer. Component authors can turn on the `count` broadcast by assigning it a channel color.

```
"broadcasts": {
  "count": {
    "label": "Count",
    "description": "Occurs when counter increases or decreases.",
    "default": true
  }
}
```

* "label" - The name that shows up in the broadcast menu.
* "description" - Describes this broadcast.
* "default" - If set to true, this broadcast is enabled by default in the Appmaker designer.

To use the `count` broadcast, you have to call it inside of the code of the component like this.

```
some actual code that fires it!
```

So for example, when the counter counts up in the `countUp` method, it calls this broadcast. 

```
countUp: function() {
  this.value = Number(this.value) + Number(this.increment, 10);
  add some code here to broadcast 'count' luke
}
```

### Listeners

