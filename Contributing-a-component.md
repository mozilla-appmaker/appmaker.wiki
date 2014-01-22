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

## Part 2 - How are components built
Components are built with HTML, CSS & Javascript using a framework called 
[Polymer](http://www.polymer-project.org/polymer.html).

To get started we'll be looking at the Counter component.
[https://github.com/mozilla-appmaker/component-counter](https://github.com/mozilla-appmaker/component-counter)

We'll break down this code step by step for you!







To contribute a new component, you should fork and clone the appmaker-components repository:

## Checkout the appmaker-components server source:
```bash
git clone https://github.com/mozilla/appmaker-components
```

## Our hello-user component
Our component will be called "app-hello-user" and will be a button that emits an event when clicked and displays an alert box.

First create a new file called 'app-hello-user.html' in the ``components`` directory.

## A first version
Let's fill in a very basic version of our new component:

```
<element name="app-hello-user">
  <description>
    A small button that, when clicked, pops up a message to the user.
  </description>

  <thumbnail>   
    <img src="https://mlpchan.net/space/src/1353311500805.png" height="60%">
  </thumbnail>

  <friends>app-counter</friends>

  <template>
    <link rel="stylesheet" href="{{ASSET_HOST}}/assets/style/app-button.css" />
    <div>
      <button>Hello app!</button>
    </div>
  </template>

  <script type="text/ceci">
    Ceci(this, {
      init: function (params) {
      }
    });
  </script>
</element>
```
In the code above, we defined the "app-hello-user" component. 
First of all, we put in a short description.

We also give it a cute image from the Interwebz as a preview thumbnail to be displayed in the toolbox of the Appmaker interface.

The next element is a list of components that may be interesting to add after adding ours - in this case it may be fun to count the number of clicks we get.

The ``<template>`` element contains the HTML that makes up our component - in our case it's the button stylesheet, a div and finally the button itself.

Finally, in the ``<script>`` part we fire up Ceci, the library behind the components and messaging.
We pass in the reference to our component element (``this``) and pass an options object.

The options object contains a function that is called once our component is initialized - we don't need to prepare anything just yet.

Now we have a boring button that does nothing. Let's spice that up by filling in the script:

```
    Ceci(this, {
      init: function (params) {
        var button = this.querySelector('button');
        button.onclick = function(event) {
          alert('Hello user!');
        };
      }
    });
```
With this bit of code we got a reference to the ``button`` element inside our template and added a function that gets called on click, displaying "Hello user!" in a popup.

## Emitting events
To allow multiple components to play together, AppMaker has the concept of "Broadcast channels" and "Events".
For example somebody may want to count the number of times the user clicked our button, but we're not sending any events so far. We should help our users out by broadcasting an event:

```
    Ceci(this, {
      init: function (params) {
        var button = this.querySelector('button');
        var self = this;
        button.onclick = function(event) {
          alert('Hello user!');
          self.broadcast('User said hello');
        };
      },
      broadcast: function (e) {
        this.emit(e);
      }
    });
```

We added a reference to the element in ``self`` (because ``this`` is bound on a function level)) and called our new ``broadcast`` method that emits the event.

When you try the component now, every click emits an "User said hello" event on one channel.

## Receiving events

```
    Ceci(this, {
      init: function (params) {
        var button = this.querySelector('button');
        var self = this;
        button.onclick = function(event) {
          alert('Hello user!');
          self.broadcast('User said hello');
        };
      },
      defaultListener: 'changeMessage',
      listeners: {
        changeMessage: function(event, channel) {
          alert('Event received');
        }
      },
      broadcast: function (e) {
        this.emit(e);
      }
    });
```
Now our component is able to show a message, when an event was received. But our component is still pretty rigid - others can't easily customize it. Yet. Let's make the message customizable now.

## Making it customizable

```
    Ceci(this, {
      init: function (params) {
        var button = this.querySelector('button');
        var self = this;
        self.message = 'Hello user!';
        button.onclick = function(event) {
          alert(self.message);
          self.broadcast('User said hello');
        };
        this.setAttribute('message', this.getAttribute("message") || 'Hello user!');
      },
      editable: {
        'message': {
          type: "text",
          description: "The message the user sees after clicking our button",
          postset: function(v) {
            setMessage(v);
          }
        }
      },
      defaultListener: 'changeMessage',
      listeners: {
        changeMessage: function(event, channel) {
          this.setMessage(event.value);
        }
      },
      setMessage: function (val) {
        this.message = val || this.getAttribute('message');
      },
      broadcast: function (e) {
        this.emit(e);
      }
    });
```
So we added a ``message`` property to our component element for the alert to display, as well as a ``setMessage`` function to manipulate it. 

To make the customizable option available for the AppMaker users, we added an ``editable`` property to our options and changed the ``changeMessage`` listener to take a string from an event and use it as the message.

## The end result

And that's it. We created a component that displays a button to show a message popup on click. The displayed message can be configured in the AppMaker interface as well as changed via events and a click sends an event out to be processed by other components as well.

```
<element name="app-hello-user">
  <template>
    <link rel="stylesheet" href="{{ASSET_HOST}}/assets/style/app-button.css"></link>
    <div>
      <button>Hello app!</button>
    </div>
  </template>
  <friends>app-counter</friends>
  <thumbnail>   
    <img src="https://mlpchan.net/space/src/1353311500805.png" height="60%">
  </thumbnail>
  <description>
    Hello user!
  </description>
  <script type="text/ceci">
    Ceci(this, {
      init: function (params) {
        this.message = 'Hello user!';
        var button = this.querySelector('button');
        var self = this;
        button.onclick = function (e) {
          alert(self.message);
          self.broadcast('User said hello');
        }
        this.setAttribute('buttonLabel', this.getAttribute("buttonLabel") || 'Hello app!');
        this.setAttribute('message', this.getAttribute("message") || 'Hello user!');
      },
      editable: {
        buttonLabel: {
          type: "text",
          description: "A text for your label to show up in your app",
          postset: function(v) {
            this.setLabel(v);
          }
        },
        'message': {
          type: "text",
          description: "The message the user sees after clicking our button",
          postset: function(v) {
            setMessage(v);
          }
        },
      },
      setLabel: function (val) {
        this.querySelector('button').innerHTML = val;
      },
      setMessage: function (val) {
        this.message = val || this.getAttribute('message');
      },
      broadcast: function (e) {
        this.emit(e)
      }
    });
  </script>
</element>

```