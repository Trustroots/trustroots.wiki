_Expect problems and eat them for breakfast._

### Can't run Selenium tests (test.py)
* Do you have selenium installed? `pip install selenium`
* Do you have pip/setuptools installed? `wget https://bootstrap.pypa.io/get-pip.py && python get-pip.py && rm get-pip.py`
* Is your python version 2.x? `python --version`

### Error related to node-gyp
If you get errors about `node-gyp` when doing `npm install/update`, check you have [build tools installed](https://github.com/TooTallNate/node-gyp#installation). 
* For **Windows** you might need to install python or Visual Studio.
* For **OSX** you'll probably need to install XCode and Command line tools.
* For **Linux** you might need to install Python, C/C++ compiler or `make`.

This is most likely required by [lwip](https://github.com/EyalAr/lwip) package, basically a library handling image processing.

### ImportError: No module named site
If you see error `ImportError: No module named site` when doing `npm install/update`, unsetting these python variables might help:
```bash
unset PYTHONPATH
unset PYTHONHOME
```

### No CSS/JS assets
Make sure you have [Bower](http://bower.io/) installed and then run `bower install`.

### No icons
- You need to be connected to the internet
- Make sure you have [fontello-cli](https://github.com/paulyoung/fontello-cli) installed: `npm i -g fontello-cli`
- Run `grunt fontello`

### Fontello-cli yields error
```
events.js:85
      throw er; // Unhandled 'error' event
            ^
Error: invalid distance too far back
    at Zlib._handle.onerror (zlib.js:366:17)
Warning: Command failed: /bin/sh -c fontello-cli install --config ./fontello.conf.json --css ./public/lib/fontello/css --font ./public/lib/fontello/fonts
util.print: Use console.log instead
events.js:85
      throw er; // Unhandled 'error' event
            ^
Error: invalid distance too far back
    at Zlib._handle.onerror (zlib.js:366:17)
 Use --force to continue.
```
Just re-run `grunt fontello`, usually works. Make sure your internet connection is okay.

### Error at signup
Make sure you've set mailer settings as described at [install instructions](https://github.com/Trustroots/trustroots/#installation).

### NPM giving EACCESS errors
You probably have an issue with directory permissions. Read [this answer](http://stackoverflow.com/a/16151707) for how to fix it.
You shouldn't run update scripts with sudo anyway.

### My database is not up to date with model
Try to run migration script by typing `migrate`. If this doesn't work, install migration module globally `npm install -g migrate` and then try again. You can also empty your database and run `node ./scripts/fillTestData.js 1000` to get yourself fresh database.

### Migration script says "SyntaxError: Unexpected end of input"
Might be caused by `migrations/.migrate` file. Try removing/renaming it.

### Phusion Passenger: "Disconnecting client with error: client socket write error: Broken pipe (errno=32)"
[You can ignore this.](http://stackoverflow.com/a/29004608)

### Getting `ENOTFOUND` NPM install errors when doing Docker installation.
If you're not really offline, your VN might be confused because of your DNS setting, a proxy or changed wifi. Restarting the VM picks up the updated network configuration: `docker-machine restart`