# Trustroots Database

## Users
- **_id**
- **tagline** (string)
- **firstName** (string)
- **lastName** (string)
- **displayName** (**firstName** + **lastName**)
- **username** (required, unique)
- **email** (required, unique)
- **emailHash** (md5(**email**)) — *used for example with [Gravatar](http://en.gravatar.com/)*
- **emailTemporary** (string) - new email is stored here until it is confirmed
- **emailToken** (string) - for confirming email changes
- **public** (boolean) - if user's profile should be publicly visible (false until first email confirm) 
- **description** (string)
- **birthdate** (date)
- **gender** (male,female,other)
- **languages** ([])
- **locationLiving** (string) — *likely to change to Geonames object later on*
- **locationFrom** (string) — *same as above*
- **password** (string)
- **salt** (string)
- **provider** — *via [Passport](http://passportjs.org/)*
- **providerData** — *via [Passport](http://passportjs.org/)*
- **additionalProvidersData**
- **roles** ([user, admin])
- **seen** (date)
- **updated** (date) — *any of this info was updated via profile update controller*
- **created** (date) — *registration*
- **avatarSource** (none|gravatar|facebook|local)
- **newsletter**
- **resetPasswordToken**
- **resetPasswordExpires** (date)

## References
- **_id**
- **[User](#Users)** (_id)

## Contacts
- **_id**
- **[UserA](#Users)** (_id)
- **[UserB](#Users)** (_id)

## Offers
- **_id**
- **type** [hosting,meet] — *in future also toher types?*
- **[User](#Users)** (_id)
- **status** (yes|maybe|no)
- **description** (string)
- **noOfferDescription** (string) — *used when **status** is "no"*
- **maxGuests** (int)
- **updated** (date)
- **location** ([lat,lng])
- **locationFuzzy** ([lat,lng])

## Threads
*Much of a cache table for [Message](#Messages)*
- **_id**
- **[Participant1](#Users)** (_id)
- **[Participant2](#Users)** (_id)
- **[Message](#Messages)** (_id)

## Messages
- **_id**
- **[UserFrom](#Users)** (_id)
- **[UserTo](#Users)** (_id)
- **content** (string)
- **created** (date)
- **read** (boolean) — *if **UserTo** has seen the message.*

## Events (TODO)
*Much along the lines of [Riotevent](https://github.com/riotevent).*

## Sessions
*[Passport](http://passportjs.org/) stuff.*
- **_id**
- **session** (json)
- **expires** (date)
