So you want to make a component?
That's great, we want to work with you! In this guide you'll learn about components, how they are built, how to make your own and finally how to submit your finished component to Appmaker.

## Part 1 - What is a Component

Components are the basic building blocks of Appmaker apps. Things like headings, buttons or counters are all components -- small, distincts units of functionality or UI that can be linked together to create a complex app.

### How do components communicate?
Components can broadcast and listen on colored channels. A component can have any  number of named broadcast or listener methods, which a component author can configure in the Appmaker designer. Broadcast and listener methods  can also be configured to be on by default.

In the Appmaker app designer view, the Broadcasts are configured on the  right-hand side of each component, the Listeners on the left.

### An example
In  this example, the Button component broadcasts a "Click" message when  clicked or tapped, and the Counter listens to it with it's CountUp method, increasing the counter.

LINK LINK LINK

## Part 2 - How Components are Built
Components are built with HTML, CSS & Javascript using a framework called 
[Polymer](http://www.polymer-project.org/polymer.html).

Let's look at the Counter component to get started.
[https://github.com/mozilla-appmaker/component-counter](https://github.com/mozilla-appmaker/component-counter)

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
Broadcasts send out data like numbers, strings, arrays, JSON objects etc.

```
"broadcasts": {
  "count": {
  "label": "Count",
  "description": "Occurs when counter increases or decreases.",
  "default": true
}
```

To trigger this broadcast, you have to call t
