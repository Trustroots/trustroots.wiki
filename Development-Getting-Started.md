OK, so you've read the [[dev|Development]] page, you're running the code locally, and now you're ready to dive into the code. Wonderful. Welcome.

## MEAN

Trustroots is built on MEAN. They have [great documentation](http://meanjs.org/docs.html). Here's a few general pointers to get started:

* The app uses [MongoDB](https://www.mongodb.org/) for data storage.
* Node / Express server side to publish APIs.
* Angular client side to pull from APIs and render templates.
* The development stack is glued together with [grunt](http://gruntjs.com/) and other magic.

## Layout

You might want to read the [folder structure](http://meanjs.org/docs.html#folder-structure) to get a handle on how things are laid out. A quick summary:

* `app/` contains all the backend, server side stuff
  * `app/models` defines the [Mongoose](http://mongoosejs.com/) models. There are only a few, so it might be worth scanning them to understand the data model. For in depth description, see [[database]].
  * `app/controllers` as you'd expect, Express controllers live here.
  * `app/routes` links url paths to controllers
  * `app/tests` defines tests run server side
  * `app/views` contains email templates and initial rendered index.html
  * `app/jobs` [Agenda](https://www.npmjs.com/package/agenda) job scheduler (~cron) jobs (see config/agenda.js for more)
* `public/` contains all the client side stuff
  * `public/modules` contains one folder for each "component" of the site, this is where most of the interesting client side stuff lives
    * `public/modules/*/less` is where you'll find **styles**
    * `public/modules/*/views` is where you'll find **templates**
    * `public/modules/*/services` is where you'll find [Angular **services**](https://docs.angularjs.org/guide/services), mostly for connecting to REST API points
    * `public/modules/*/config` contains the **client side** routes and other configs
    * `public/modules/*/controllers` contains the angular **client side** controllers
  * `public/less` contains the site wide style variables
* `config/` ta-da, configs!
  * `config/agenda.js` [Agenda](https://www.npmjs.com/package/agenda) job scheduler (kinda like cron)
  * `config/passport.js` [PassportJS](http://passportjs.org/)
  * `config/env` primary config files
  * `config/secret` files overriding /env files, put here your adjustments you don't want have publicly at the repo.
  * `config/strategies` PassportJS files (yeah not strictly configs...)
* `bower.js` frontend packages, managed with [Bower](http://bower.io/)
* `package.js` backend packages, managed with [NPM](https://www.npmjs.com/)


## Get stuck in

[Easy issues](../labels/easy) are a great place to start. These should be issues which are fairly easily fixable. Hopefully with the folder layout above, and a little diving into the code, you should be able to find and fix one or two of these issues. If you're just starting out with the code, these are a great way to contribute something really useful very quickly.

If you feel like checking out some docs before diving in, we recommend getting familiar especially with [AngularJS](https://angularjs.org/) as it intends to have steep learning curve.

Adding more significant features, major refactoring, and so on are typically handled by more experienced developers in the team. Don't forget to jump on [#trustroots on freenode](http://webchat.freenode.net/?channels=trustroots) to say hola, and hit us up there or in the issues if you have any questions. Thanks for helping out, we really appreciate it.

PS. You can also contact [Mikael](http://www.mikaelkorpela.fi/) and he'll walk you in to the project. 