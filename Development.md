* Join the team? [Contact us!](http://ideas.trustroots.org/contact/) or open issues here at Github.
* Aiming for [continuous delivery](https://en.wikipedia.org/wiki/Continuous_delivery) methods (not quite there yet)
* Everyone pushes to master _often_. Keep possible feature branches at your personal repo if you wish.
* [Tests](http://meanjs.org/docs.html#server-tests), [tests](http://meanjs.org/docs.html#angularjs-tests), [tests](https://travis-ci.org/)... ([todo](https://github.com/Trustroots/trustroots/issues/34))
* Deploy at the server by running `sudo bash /srv/trustroots/scripts/deploy.sh`. This will pull latest master, run `npm update` & `bower update`, `grunt build` and restart Passenger instances. In the future it might do something for DB migrations as well. Ideas/examples for the process are welcome!
* [[Monitoring]] for any errors
* See [contributing](https://github.com/Trustroots/trustroots/blob/master/CONTRIBUTING.md)