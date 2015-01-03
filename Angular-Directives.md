# Trustroots Angular Directives

Always prefix directive with "tr", eg. [`/public/modules/users/directives/tr-avatar.client.directive.js`](https://github.com/Trustroots/trustroots/blob/master/public/modules/users/directives/tr-avatar.client.directive.js). Place directive views under module's `/views/` folder, for example [`/public/modules/users/views/directives/tr-monkeybox.client.view.html`](https://github.com/Trustroots/trustroots/blob/master/public/modules/users/views/directives/tr-monkeybox.client.view.html).

## trAvatar
User's avatar. Links to user's profile.

Usage:
```html
<div tr-avatar data-username="username"></div>
```

## trUserBadge
Badge with username and avatar. Links to user's profile.
Pass user object for it.

Usage:
```html
<div tr-user-badge data-user="user"></div>
```

## trMonkeybox
A big panel with username, avatar and other info about user. Links to user's profile.
Pass user object for it.

Usage:
```html
<div tr-monkeybox data-user="user"></div>
```

## trLocation
Location input with suggestions.

Usage:
```html
<div tr-location data-location="model"></div>
```

## Flash Messages
Show success/error flash messages. Remember to add `messageCenterService` to your controller requirements.

Usage:
```javascript
messageCenterService.add('success', 'Great success!!', { timeout: flashTimeout });
```

You can use other message types:
* `info`: no severity meaning inferred from this message type.
* `warning`: warn the user about something.
* `danger`: an error has happened or a dangerous situation has been detected.
* `success`: everything went as expected.

`flashTimeout` is defined at [core config](https://github.com/Trustroots/trustroots/blob/master/public/modules/core/config/core.client.config.js#L8-L9) and is currently 6 seconds. For long messages or errors you might want to put something like 10-15 seconds. To avoid JSHint complaining about not defined variable, you might want to add this at the top of your controller file:
```
/* This declares to JSHint that these are global variables: */
/*global flashTimeout:false */
```

If you don't define timeout, message will stay there until next `$state` change and user can dismiss it by clicking small X icon in it.

See [message-center](https://github.com/mateu-aguilo-bosch/message-center) for more info.