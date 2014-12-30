# Join the team?
* Contact us via [form](http://ideas.trustroots.org/contact/), or drop [Mikael](http://www.mikaelkorpela.fi) a message or [join the chat](http://webchat.freenode.net/?channels=trustroots)
* See [issue list](https://github.com/Trustroots/trustroots/issues/), especially the [next up](https://github.com/Trustroots/trustroots/issues?q=is%3Aopen+is%3Aissue+milestone%3A%22next+up%22) milestone.
* We're quite planned and tasks are done in prioritised order so starting to write code without communicating with the team first mixes up things.
* Features list is kept short and simple. While many things would be awesome to have, it sometimes makes more sense to make less but better. We know it's fun to work on your own ideas but this is a team effort.
* It's also better if you get familiar with the code base (and we with your skill level) first with smaller tasks, see [easy](https://github.com/Trustroots/trustroots/issues?q=is%3Aopen+is%3Aissue+label%3Aeasy) tag.
* We're looking forward to work with proactive, talented hackers! :-) It's easier to work with people who can commit for longer term, who are proactive and can work independently. [Kudos!](https://github.com/Trustroots/trustroots/blob/master/public/humans.txt)

# How to write code
* See [contributing](https://github.com/Trustroots/trustroots/blob/master/CONTRIBUTING.md) for details
* We're aiming for [continuous delivery](https://en.wikipedia.org/wiki/Continuous_delivery) methods (not quite there yet) and [discussing about dev/staging](https://github.com/Trustroots/trustroots/issues/117)
* Everyone pushes to master _often_. Keep feature branches at your personal repo.
* [Tests](http://meanjs.org/docs.html#server-tests), [tests](http://meanjs.org/docs.html#angularjs-tests), [tests](https://travis-ci.org/)... (BIG [TODO](https://github.com/Trustroots/trustroots/issues/34))
* Deploy at the server by running `bash /srv/trustroots/scripts/deploy.sh`. This will pull latest master, run `npm update` & `bower update`, `grunt build` and restart Passenger instances. In the future it might do something for DB migrations as well and [show maintenance page](https://github.com/Trustroots/trustroots/issues/55) in between. Ideas/examples for the process are welcome!
* Do active [[monitoring]] for any errors

# The application
* **MEAN** stack with [MEAN.js](http://meanjs.org/) boilerplate: [MongoDB](www.mongodb.org), [ExpressJS](http://expressjs.com/), [AngularJS](https://angularjs.org/), [NodeJS](http://nodejs.org/). Additionally stuff like [Bootstrap](http://getbootstrap.com/), [Leaflet](http://leafletjs.com/) etc. 
* [[Database]] scheme
* [[Angular Directives]]
