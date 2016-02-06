When launch the app the first time, there are no users:

```javascript
console.log(Meteor.users.find().count());
// 0
```

To fix, check if there's 0 users and create one on startup. See http://docs.meteor.com/#/full/accounts_createuser.

The best way to create a user without exposing its credentials in the code (which is insecure) would be to use Meteor.settings. To use these settings from within the app, it should be run with --settings parameter:

```bash
$ meteor run --settings ./settings.json
```

Settings is a JSON that represents a plain-object. Only one property of settings is exposed to the client, it's "public". Everything else stays on the server side. So, for initial setup, it'd be useful to have something like "initial" property and put the initial settings there. Like,

```json
{
  "initial": {
    "user": {
      "username": "username",
      "password": "supersecurepassword"
    }
  }
}
```

Then, in the server-side code:

```javascript
console.log(Meteor.settings.initial);
// {user: {username: 'username', password: 'supersecurepassword'}}
```

So, to ensure that you have a new user created when there are none, put this code into "Meteor.startup":

```javascript
Meteor.startup(function () {
  if (Meteor.users.find().count() == 0 && Meteor.settings.initial) {
    Accounts.createUser(Meteor.settings.initial.user);
  }
});
```

This will create a new user with credentials set in the settings, e.g. username will be "username" and password, "supersecurepassword".