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
TODO

## Making it customizable
TODO

## The end result
```
<element name="app-hello">
  <template>
    <link rel="stylesheet" href="{{ASSET_HOST}}/assets/style/app-button.css"></link>
    <div>
      <button>Hello app!</button>
    </div>
  </template>
  <friends>app-button</friends>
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