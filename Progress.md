# Heartbeat α (א一)

![New Appmaker branding](https://s3.amazonaws.com/cubbyhole.robothaus.org/appmaker-content/appmaker_logo.png)

* Tracking: https://github.com/mozilla-appmaker/appmaker/issues?milestone=28&state=open
* Workweek: https://github.com/mozilla-appmaker/appmaker/issues?milestone=32&state=open

## Goals
* Make the CRUD + install + share experience smooth for users in the designer
* Create teaching material for MozCamp Beta India and Technovation workshops
* Create and publish 5 starter apps
* Complete Webmaker platform integration (Login, publishing to MakeAPI)
* Align Webmaker.org presence (and testing) & branding
* Support non-`en_US` component locales in Bricks


### Features / Enhancements
<img align="right" alt="Luke's \"Jazz Hands\" App" src="https://s3.amazonaws.com/cubbyhole.robothaus.org/appmaker-content/Screenshot+2014-06-17+10.14.27.png">
* Created [5 new sample apps](https://vine.co/v/MjxBZWrZuHp)!
* Enabled localization for install.ejs.
* Enabled fake, local S3 functionality with noxmox.
* Cleaned up sample.env for easier contributor startup.
* Allowed clicking on phone title to rename app.
* Simplified install, manifest and app urls.
* Added "Run in Browser" option to app install pages.
* Added QR Codes for quickly using and installing apps on phones.
* Captured backspace key to prevent leaving the page when designing an app.
* Enhanced default server security features (IEXSS, XFO, HSTS).
* Updated MakeAPI-client.
* Added spinner for when user is waiting for app to install on a phone.
* Wrote documentation for [data collections](https://github.com/mozilla-appmaker/appmaker/wiki/Collections). 
* Tested Webmaker Referral ID system integration.
* Created 1st Run Experience storyboards.
* Created 1st Run Experience user personas.
* Drafted plan for Appmaker on Webmaker.org.
* Drafted plan for new Appmaker landing page on webmaker.org/appmaker.
* Created a default image for Bricks without a thumbnail.
* Created a [MozCamp event start page](https://appmaker-integration.herokuapp.com/start.html) featuring contribution paths and starter apps.
* Created a [MozCamp session teaching kit](https://secretrobotron.makes.org/thimble/LTYyMjMyOTg1Ng==/mozcamp-appmaker-session-teaching-kit-template) (draft).
* Created a [component-editing tutorial](https://thimble.webmaker.org/en-US/project/60763/edit) for MozCamp.
* Created a ["Future of Appmaker" survey](https://docs.google.com/forms/d/1JaOU610SCp7nK_cjC9ByUdWTzUtGgMKfGhQdUKfRKSY/viewform) for MozCamp and Mobile Opportunity research.
* New branding finalized.

### Bug Fixes
* Fixed CSS in Text Input Brick.
* Fixed CSS in Header Brick.
* Made saved app list scrollable.
* Cleaned up CSS on publish and install pages.
* Used better edit url, user name, and app name in MakeAPI publishing.
* Fixed Page/Card visibility and functionality (missing tabs).
* Improved and fixed general designer HTML/CSS.
* Prevented empty channel menus from appearing.
* Provided better UX for switched-off channels.
* Changed placekitten image load to be secure in Image Brick.
* Fixed multiple low-level Polymer/CustomElements browser-compatibility and update problems.
* Fixed error from clicking 'cancel' on the Rename App prompt.
* Enabled email on integration server.
* Fixed handle in Camera Brick.
* Fixed source URL display in Camera Brick.
* Fixed Firefox compatibility problems in Camera Brick.
* Circumvented some require.js loading issues.

### Bricks published
* 

### Events held and planned
* 
<img style="width: 200px;" align="right" alt="Brett, Scott, and Luke working on an app concept in Vancouver at an Appmaker workweek" src="https://s3.amazonaws.com/cubbyhole.robothaus.org/appmaker-content/20140609_152126%281%29.jpg">
<br clear="all"/>


### Followups
* 

# Heartbeat 0 (ø零)

Tracking: https://github.com/mozilla-appmaker/appmaker/issues?milestone=26&state=open

## Goals
* Start webmaker platform integration
* Land component data support
* Implement metrics and feedback support
* Build UNICEF/PayPal support
* Add more component communication channels
* Create new template apps (whimsy components and game app template)

### Features / Enhancements
* Data UI, collections, schema management, and events system implemented
* Webmaker login integrated
* README updated with webmaker login environment instructions for developers
* Able to publish apps and remix them with user (non-core) components
* MakeAPI integration verified
* New branding kit started
![Branding Kit](https://dl.dropboxusercontent.com/u/7054348/logo_brickphone_condensed.jpg)
* Windows development problems addressed
* Designer recognizes Thimble makes as components
* More channels are available for connecting components
* Mobile ideation/design/hacking Teaching Kits created: https://jess.makes.org/thimble/MTMyMzM2ODQ0OA==/mobile-design-kit
* Counter app tutorial Thimble make created: http://secretrobotron.makes.org/thimble/MTEyMTM4NjQ5Ng==/lets-make-a-counter-app_
![Appmaker Counter tutorial side-by-side](https://cloud.githubusercontent.com/assets/403231/3118408/36dfe8b6-e73c-11e3-98c0-bd462ce694f7.jpg)

### Bug Fixes
* Fixed "WebmakerAuthClient is not a constructor" startup crash
* Component dragging handles appear in Chrome (Stable/Canary)
* Unused element attributes on the channel menu removed
* Editables designer panel recognizes boolean strings as boolean values
* Menus close without having to click on the dropdown button again
* Cross-browser accomodation for native/shimmed Shadow DOM and CustomElements
* Ceci elements use specific css files to circumvent new Polymer CSS restrictions
* Editable colour values persist after colour-picker closes
* Better recovery support for broken user (non-core) component urls

### Components published
* Canvas: https://github.com/secretrobotron/component-canvas
* Label (UNICEF): https://github.com/secretrobotron/component-label
* PayPal Mobile Express (UNICEF): https://github.com/secretrobotron/component-paypalexpress
* SoccerAid (UNICEF): https://github.com/secretrobotron/component-socceraid

### Events held and planned
* UNICEF SoccerAid user-testing and co-design workshop (May 17, London, UK)
 * Result in executive summary format: https://github.com/mozilla-appmaker/appmaker/issues/1325
![UNICEF Workshop: somber like Breakfast Club](https://dl.dropboxusercontent.com/u/7054348/UNICEF-workshop.jpg)
* MozCamp Beta (June 20, Bangalore, India)
 * Session description Thimble make created: https://amira.makes.org/thimble/LTU4OTIzNDE3Ng==/mozcamp-appmaker-session-teaching-kit-template

### Followups
* Better MakeAPI integration (author/remixurl/editurl support)
* Remove requirejs since async loading impacts ceci element heirarchy
* Make listener and broadcast menus localizable
* New branding is underway
* Webmaker.org integration planning is underway
* First-run experience drafts started
* Make Drive & Nimble component editing planning
* Appmaker Brick hacking Thimble template 

