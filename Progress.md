# Heartbeat β (ב二)
<img width="600" src="https://s3.amazonaws.com/cubbyhole.robothaus.org/appmaker-progress/MozCamp+Beta+India/14281742999_971ac3415b_h+copy.jpg">

Tracking: https://github.com/mozilla-appmaker/appmaker/issues?milestone=29&page=1&state=open

## Goals
* Events are scheduled and teaching material is ready for Maker Party
* First run experience leads users from Webmaker.org to making a first app
* Feedback system (getsatisfaction) is integrated
* CRUD+publish front-end design is completed for nimble integration
* Components can be read from nimble.w.o

## Features/Enhancements
<img width="350" src="https://s3.amazonaws.com/cubbyhole.robothaus.org/appmaker-progress/MozCamp+Beta+India/IMG_20140620_155751.jpeg" align="right">
* Updated `webmaker-auth-client` and `webmaker-analytics`.
* Cleaned up channel menu UI and interaction.
* Added logo loading progress bar for published apps before they're ready.
* Cleaned up the remix screen in published apps.
* Inserted new branding in as many places as possible.
* Added Google Analytics environment variable to have GA work on prod and integration.
* Enhanced MakeAPI payload with proper title, author, and webmaker.org profile link.
* Added English localization for Bricks created in last milestone.
* Created [Localize Brick](https://www.npmjs.org/package/localize-brick) module which creates localization files for Bricks that don't have any yet.
* Developed landing page design and copy.
* Added z-index change to bring component to foreground when they're selected.
* Allowed channel menus to close when user clicks elsewhere on the screen.
* Decided on `makes.org` url scheme for apps.
* Added timestamps to user's app and components in database.
* Added better information to installation screen about published apps.
* Added Brick search and categorization.
* <img src="https://appmaker-integration.herokuapp.com/images/favicon.png" align="right"> Added a favicon based on new branding.

<br clear="all">

## Bug Fixes
* Fixed remixurl for apps sent to MakeAPI.
* Fixed z-index problems preventing users from being able to select channels in channel menu.
* Fixed Spacer Brick height bug.
* Transitioned to `localStorage` from of `sessionStorage` for storing app data.
* Fixed channel menu alignment.
* Added functionality to clear editor (right) tray when "New App" is clicked.
* Fixed Header Brick styling (for Chrome).
* Fixed Text Input Brick button text.
* Allowed Bricks to not publish any broadcasts/listeners/attributes.
* Audited and fixed calls to `async`.

## Bricks published
* [component-todo-list](https://github.com/mozilla-appmaker/component-todo/): A Brick which tracks and maintains 
to-do list items.

## Starter apps published
* [Bucket List](http://callous-angle-789.appalot.me/install)
<img width="200" src="https://s3.amazonaws.com/cubbyhole.robothaus.org/appmaker-progress/Starter+Apps/Screenshot+2014-06-27+14.35.09.png" align="right">
@ScottDowne created an app to track items on your bucket list, which uses his [ToDo List Brick](https://github.com/mozilla-appmaker/component-todo/).
 * [Install it here.](http://callous-angle-789.appalot.me/install)
 * [Remix it here.](https://appmaker-integration.herokuapp.com/designer?remix=http%253A%252F%252Fcallous-angle-789.appalot.me%252Fapp)


<br clear="all">

## Events held and planned
### Mozcamp Beta India (June 19th-22nd)
<img width="400" src="https://s3.amazonaws.com/cubbyhole.robothaus.org/appmaker-progress/MozCamp+Beta+India/Screen+Shot+2014-06-21+at+9.18.19+AM.png" align="right">

<img width="400" src="https://s3.amazonaws.com/cubbyhole.robothaus.org/appmaker-progress/MozCamp+Beta+India/20140620_154825.jpeg" align="right">

Indian Mozilla community members assembled in Bangalore to run workshops on contribution to current and future Mozilla projects. Appmaker blazed the trail, welcoming everyone at the first session. (_Check out [this video of @amirad running an Appmaking spectrogram](https://www.youtube.com/watch?v=Kmozn-7Zvxg) activity._)

A few members took the time to summarize their experience, like [Abhishek on his blog](http://abhishekvp.wordpress.com/2014/06/24/mozcamp-india-beta-2014/), and [Amira Dhalla on her blog](http://amiradhalla.com/2014/06/30/appmaking-at-mozcamp-in-bangalore/).

_Executive summary to follow!_
<br clear="all">

### Technovation Workshop (June 17th)
<img width="400" src="https://s3.amazonaws.com/cubbyhole.robothaus.org/appmaker-progress/Technovation+Workshop/BqW2UX8CYAEJfuT.jpg_large.jpg" align="right">

Emily Goligoski and David Ascher ran a workshop with Iridescent's [Technovation Challenge](http://iridescentlearning.org/technovation-challenge/) finalists, in which 40+ girls provided valuable feedback about the Appmaker user experience.

_Executive summary to follow!_

<br clear="all">

## Cool Demos
### Simon Wex's Surmanation "R is for Remix" Music App
<a href="https://www.youtube.com/watch?v=4B-eV8Oc4Ok"><img width="600" src="https://s3.amazonaws.com/cubbyhole.robothaus.org/appmaker-progress/Demos/surman-music-demo-frames.gif"></a>

## Followups
* Need to schedule Maker Party events now that teaching material is available, and we've had some practice.
* First run experience is being built, but needs attention.
* Feedback system plans need discussion. Essential for gathering data through Maker Party, but need to be careful of scope.
* Some nimble implementation is completed, but it's in parts. Need to spend time next milestone to clarify or move out of scope until mid-Maker-Party.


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
* Created a [Appmaker User Testing Thimble make](https://emgollie.makes.org/thimble/LTkyNDUxNjM1Mg==/technovation-appmaker-session-teaching-kit-template) for Technovation workshop (and MozCamp).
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

### Starter apps published
* [Make Music](http://succinct-tub-861.appalot.me/install)
* [Draw with Friends](http://screeching-north-733.appalot.me/install)
* [Track Progress](http://wicked-animal-644.appalot.me/install)
* [Play Hot Potato](http://enchanted-picture-406.appalot.me/install) 
* [Celebrate!](http://frail-test-931.appalot.me/install)

<img width="200" src="https://s3.amazonaws.com/cubbyhole.robothaus.org/appmaker-content/sequencer.jpg">
<img width="200" src="https://s3.amazonaws.com/cubbyhole.robothaus.org/appmaker-content/chat.jpg">
<img width="200" src="https://s3.amazonaws.com/cubbyhole.robothaus.org/appmaker-content/dailygraph.jpg">
<img width="200" src="https://s3.amazonaws.com/cubbyhole.robothaus.org/appmaker-content/hotpotato.jpg">
<img width="200" src="https://s3.amazonaws.com/cubbyhole.robothaus.org/appmaker-content/celebratesounds.jpg">

### Bricks published
* __[component-double-button](https://github.com/mozilla-appmaker/component-double-button)__: A Brick with two side-by-side buttons.
* __[component-chart](https://github.com/mozilla-appmaker/component-chart)__: A Brick for showing stats over time.
* __[component-daily-counter](https://github.com/mozilla-appmaker/component-daily-counter)__: A Brick for counting and storing daily progress.
* __[component-channel-gate](https://github.com/mozilla-appmaker/component-channel-gate)__: A brick for Mozilla Appmaker that takes an incoming signal and routes it to a channel selected by the app user.
* __[component-pad-grid](https://github.com/mozilla-appmaker/component-pad-grid)__: A launch-type pad Brick.
* __[component-notebook](https://github.com/mozilla-appmaker/component-notebook)__: A notebook Brick for storing daily notes.
* __[component-combiner](https://github.com/mozilla-appmaker/component-combiner)__: A Brick which transforms multiple input channels into one output channel.
* __[component-sequencer](https://github.com/mozilla-appmaker/component-sequencer)__: An instrument sequencer Brick.
* __[component-jazzhands](https://github.com/mozilla-appmaker/component-jazzhands)__: Jazzhands!
* __[component-cowbell](https://github.com/mozilla-appmaker/component-cowbell)__: More cowbell.
* __[component-meatspaces-messages](https://github.com/mozilla-appmaker/component-meatspaces-messages)__: A Brick for reading messages from a Meatspaces chat server.
* __[component-microphone-button](https://github.com/mozilla-appmaker/component-microphone-button)__: A Brick for recording microphone input.
* __[component-canvas](https://github.com/mozilla-appmaker/component-canvas)__: A Brick for letting users draw and export images.
* __[component-kickdrum](https://github.com/mozilla-appmaker/component-kickdrum)__: A kick drum Brick.
* __[component-snaredrum](https://github.com/mozilla-appmaker/component-snaredrum)__: A snare drum Brick.
* __[component-meatspaces-input](https://github.com/mozilla-appmaker/component-meatspaces-input)__: A Brick for sending messages to a specific Meatspaces chat server.
* __[component-hot-potato](https://github.com/mozilla-appmaker/component-hot-potato)__: A Hot Potato game Brick.
* __[component-audio](https://github.com/mozilla-appmaker/component-audio)__: Audio Brick for audio clip playback.

### Events held and planned
<img width="400" align="right" alt="Brett, Scott, and Luke working on an app concept in Vancouver at an Appmaker workweek" src="https://s3.amazonaws.com/cubbyhole.robothaus.org/appmaker-content/20140609_152126%281%29.jpg">
* Appmaker workweek in Mozilla Vancouver (June 9th - 13th)
* Technovation Workshop at Mozilla San Francisco (June 17th)
* MozCamp Beta India in Bangalore (June 19th - 22nd)

### Followups
* Continue work on Webmaker.org presence [#1023960](https://bugzilla.mozilla.org/show_bug.cgi?id=1023960) and [#1023521](https://bugzilla.mozilla.org/show_bug.cgi?id=1023521)
* Continue work on First Run Experience and Landing Page [#1362](https://github.com/mozilla-appmaker/appmaker/issues/1362) [#1345](https://github.com/mozilla-appmaker/appmaker/issues/1345) [#1397](https://github.com/mozilla-appmaker/appmaker/issues/1397)
* Shave down load times for development and especially production
* Remove unnecessary requests by bundling resources
* Figure out how to see an in-progress app with in-progress components on a phone (for quicker development)
* Figure out a good offline app starter pack (and components) -- can we do completely-offline?
* Play with on-phone authoring environments
* Work on syncing localstorage data across multiple instances of same app (one data set, multiple users)


<br clear="all"/>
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

