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
See [message-center](https://github.com/mateu-aguilo-bosch/message-center)