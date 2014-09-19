# Information for Developers

The appmaker project consists of three parts:

1. `ceci`, an implementation of [Custom Elements](https://w3c.github.io/webcomponents/spec/custom/), based on [Polymer](http://www.polymer-project.org/), defined in the `./public/ceci` directory.
2. A collection of predefined elements (called "bricks" or "components" in most technical discussions relating to appmaker) located in the `./public/bundles/components` directory
3. An app-making single-page designer webapp, with front-end code located in the `./public/designer` directory, and backend code located in the usual places for an [express app](http://expressjs.com).


---

# The Appmaker Designer

The Appmaker designer is a collection of custom elements and scripts that allow people to build their own `ceci-app` web apps using a "designer" view.

The designer comes with its own implementations of the `ceci-element` and `ceci-card` Custom Elements, which allows it to let you use any ceci element from the Appmaker component list with all the functions necessary to do designer building of an app, without having all that designer-specific code living in the base `ceci` framework.

The designer consists of several logical "blocks" for the UI, and several invisible blocks for datahandling.

![http://i.imgur.com/Tg6V3PP.jpg](http://i.imgur.com/Tg6V3PP.jpg)