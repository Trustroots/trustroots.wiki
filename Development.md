See [README.md](https://github.com/Trustroots/trustroots/blob/master/README.md) how to install Trustroots.

# Join the team?
* Contact us via [form](http://ideas.trustroots.org/contact/), or drop [Mikael](http://www.mikaelkorpela.fi) a message or [join the chat](http://webchat.freenode.net/?channels=trustroots)
* See [issue list](https://github.com/Trustroots/trustroots/issues/) and read about [[milestones]].
* We're quite planned and tasks are done in prioritised order so starting to write code without communicating with the team first mixes up things. It doesn't mean that you can't work on other things. We value all progress. If you think a decentralized Trustroots is gonna be the bomb, go ahead and start hacking on that.
* Features list is kept short and simple. While many things would be awesome to have, it sometimes makes more sense to make less but better. We know it's fun to work on your own ideas but this is a team effort. Avoid clutter and keep things simple.
* It would be good if you'd get familiar with the code base with smaller tasks, see [easy](https://github.com/Trustroots/trustroots/issues?q=is%3Aopen+is%3Aissue+label%3Aeasy) tag for those. Ask us for guidance and we'll help.
* We're looking forward to work with proactive, talented hackers! :-) It's easier to work with people who can commit for longer term, who are proactive and can work independently. [Kudos!](https://github.com/Trustroots/trustroots/blob/master/public/humans.txt)

We're trying waffle.io to get an overview of issues:
[![Stories in Ready](https://badge.waffle.io/Trustroots/trustroots.png?label=ready&title=Ready)](https://waffle.io/Trustroots/trustroots)

# How to write code
* Install [EditorConfig](http://editorconfig.org/) to your IDE if possible
* We're aiming for [continuous delivery](https://en.wikipedia.org/wiki/Continuous_delivery) methods (not quite there yet) and [discussing about dev/staging](https://github.com/Trustroots/trustroots/issues/117)
* Everyone pushes to master _often_. Keep feature branches at your personal repo.
* [Tests](http://meanjs.org/docs.html#server-tests), [tests](http://meanjs.org/docs.html#angularjs-tests), [tests](https://travis-ci.org/)... (BIG [TODO](https://github.com/Trustroots/trustroots/issues/34))
* Write [JSDoc](http://usejsdoc.org/) comment blocks, please.
* [Mikael](github.com/simison) is responsible of deployments to production, ask more for details.

# The application
* **MEAN** stack with [MEAN.js](http://meanjs.org/) boilerplate: [MongoDB](www.mongodb.org), [ExpressJS](http://expressjs.com/), [AngularJS](https://angularjs.org/), [NodeJS](http://nodejs.org/). Additionally stuff like [Bootstrap](http://getbootstrap.com/), [Leaflet](http://leafletjs.com/) etc. 
* You can have many of those docs offline with [DevDocs.io](http://devdocs.io/)
* [[Database]] scheme
* [[Angular Directives]]

## Coding conventions
Project has [.editorconfig](https://github.com/Trustroots/trustroots/blob/master/.editorconfig) file, we recommend to [download extension for your IDE](http://editorconfig.org/#download).

### Most important
- Indentation with 2 spaces
- Beginning brace on the same line as the beginning statement
- File names use dash to separate words. For example: foo-bar.js
- Use camelCase for identifiers. Functions and variable names should be named like `doAThing`, not `do_a_thing`.

### JS
- See [Angular style guide](https://github.com/mgechev/angularjs-style-guide)
- Somewhat along the lines of [Google JavaScript style guide](http://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml)

### CSS/LESS
- We use [LESS CSS](http://lesscss.org/) for CSS.
- Build as generic modules as possible. Rather `.panel` than `.about-box`.

#### CSS class names
- Name reusable bits of layouts by module names and keep them out of page styles, (eg. `.group-badge` can be used in multiple places around the site.)
- Related elements within a module use the base name as a prefix. For example module `.panel` has also `.panel-header`, `.panel-body` and `.panel-footer`.
- Prefix state rules with `.is-` (for example `.is-collapsed`).

## Route conventions
_**TODO: Review**_

Convention is as follows:
* Url has the plural like `/messages/`, `/users/`, `/users/:userId/photos`, `/users/:userId/references`
* The id is the singular name followed by `Id` like `userId`, `photoId`, etc
* The route with the id is called nameSingle like `usersSingle`, `offersSingle`, etc
* Template name matches route name
* Nested routes are simply concatenated like `usersSingleReferences` or `usersSinglePhotosSingle`

### Examples

* `/users` route name `users`
* `/users/:username` route name `usersSingle`
* `/users/:username/edit` route name `usersSingleEdit`
* `/users/:username/photos` route name `usersSinglePhotos`
* `/users/:username/photos/edit` route name `usersSinglePhotosEdit`
* `/users/:username/photos/:photoId` route name `usersSinglePhotosSingle`
* `/users/:username/photos/:photoId/edit` route name `usersSinglePhotosSingleEdit`
* `/messages` route name `messages`
* `/messages/:userId` route name `messagesThread` - deviates because it is `userId` not `messageId`

## Browserstack
We have a free [automate account](https://www.browserstack.com/automate) with Browserstack - this is free for open source project. This makes it very easy for us to test the project on tons of different browsers on various platforms, including [MSIE](https://github.com/Trustroots/trustroots/issues/45).

## Documentation
Refer to [readme](https://github.com/Trustroots/trustroots/blob/master/README.md#documentation) how to generate docs.

To edit API docs, use [Swagger editor](http://editor.swagger.io/). Import `./public/developers/swagger.yaml`, do your changes and export to `./public/developers/swagger.json`.