# Trustroots
_Enabling the latent trust between humans._

* [About](https://www.trustroots.org/#!/about)
* [Blog](http://ideas.trustroots.org)

# Application
* **MEAN** stack with [MEAN.js](http://meanjs.org/) boilerplate: [MongoDB](www.mongodb.org), [ExpressJS](http://expressjs.com/), [AngularJS](https://angularjs.org/), [NodeJS](http://nodejs.org/). Additionally stuff like [Bootstrap](http://getbootstrap.com/), [Leaflet](http://leafletjs.com/) etc. 
* [[Database]] scheme
* [[Angular Directives]]

# Development
* Join the team? [Contact us!](http://ideas.trustroots.org/contact/) or open issues here at Github.
* Aiming for [continuous delivery](https://en.wikipedia.org/wiki/Continuous_delivery) methods (not quite there yet)
* Everyone pushes to master _often_. Keep possible feature branches at your personal repo if you wish.
* [Tests](http://meanjs.org/docs.html#server-tests), [tests](http://meanjs.org/docs.html#angularjs-tests), [tests](https://travis-ci.org/)... ([todo](https://github.com/Trustroots/trustroots/issues/34))
* Deploy at the server by running `bash /srv/trustroots/scripts/deploy.sh`. This will pull latest master, run `npm update` & `bower update`, `grunt build` and restart Nginx. In the future it might skip the restart and do something for DB migrations. Ideas for the process are welcome!
* [[Monitoring]] for any errors

# System
* [[Server]]
* [[Monitoring]]
* [[SSL Certificate]]

# Other
* [[Other sites]] we highly resonate with.