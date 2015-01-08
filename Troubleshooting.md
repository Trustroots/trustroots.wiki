_Expect problems and eat them for breakfast._

### Error related to node-gyp
If you get errors about `node-gyp` when doing `npm install/update`, check you have [build tools installed](https://github.com/TooTallNate/node-gyp#installation). 
* For **Windows** you might need to install python or Visual Studio.
* For **OSX** you'll probably need to install XCode and Command line tools.
* For **Linux** you might need to install Python, C/C++ compiler or `make`.

### ImportError: No module named site
If you see error `ImportError: No module named site` when doing `npm install/update`, unsetting these python variables might help:
```bash
unset PYTHONPATH
unset PYTHONHOME
```

### No CSS/JS assets
Make sure you have [Bower](http://bower.io/) installed and then run `bower install`.

### Error at signup
Make sure you've set mailer settings as described at [install instructions](https://github.com/Trustroots/trustroots/#installation).

### Cannot find module './secret/development'
Make sure you've created `./secret/development.js` as described at [install instructions](https://github.com/Trustroots/trustroots/#installation).

### NPM giving EACCESS errors
You probably have an issue with directory permissions. Read http://stackoverflow.com/a/16151707 for how to fix it.
You shouldn't run update scripts with sudo.