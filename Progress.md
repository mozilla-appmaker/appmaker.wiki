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

