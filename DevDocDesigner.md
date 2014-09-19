# Information for Developers

The appmaker project consists of three parts:

1. `ceci`, an implementation of [Custom Elements](https://w3c.github.io/webcomponents/spec/custom/), based on [Polymer](http://www.polymer-project.org/), defined in the `./public/ceci` directory.
2. A collection of predefined elements (called "bricks" or "components" in most technical discussions relating to appmaker) located in the `./public/bundles/components` directory
3. An app-making single-page designer webapp, with front-end code located in the `./public/designer` directory, and backend code located in the usual places for an [express app](http://expressjs.com).


---

# The Appmaker Designer

The Appmaker designer (`./public/designer`) is a collection of custom elements and scripts that allow people to build their own `ceci-app` web apps using a "designer" view.

The designer comes with its own implementations of the `ceci-element` and `ceci-card` Custom Elements, which allows it to let you use any ceci element from the Appmaker component list with all the functions necessary to do designer building of an app, without having all that designer-specific code living in the base `ceci` framework.

## basic overview

![The basic appmaker overview](http://i.imgur.com/Tg6V3PP.jpg)

The designer consists of several logical "blocks" for the UI, and several invisible blocks for datahandling. Each block is explained on its own, below.

## User state

![http://i.imgur.com/UJXyO28.jpg](http://i.imgur.com/UJXyO28.jpg)

The top section of the designer houses the "user state", as `./public/designer/components/user-state.html`, and controls all the menu actions the user can take, as well as wrapping the language picker and the authentication click-throughs.

It's a single file that is part HTML, part JS, and probably the most complex file in the entire designer. It ties all the front-end user actions to an "invisible" client-side middleware `./public/designer/js/application.js` library.

Actions in `user-state.html` translate to operations in `application.js`, so for instance an application rename goes through user-state for the user-input side of the rename, and then falls through to application.js for the server-interfacing that is required to effect a full rename.  

## Component tray

![http://i.imgur.com/waKqQ7W.jpg](http://i.imgur.com/waKqQ7W.jpg)

## Editables

![http://i.imgur.com/7xPAuqO.jpg](http://i.imgur.com/7xPAuqO.jpg)

## The app container

![http://i.imgur.com/Kp2ldD7.jpg](http://i.imgur.com/Kp2ldD7.jpg)

## The card list

![http://i.imgur.com/57c0kUR.jpg](http://i.imgur.com/57c0kUR.jpg)



