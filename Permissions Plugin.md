This plugin handles setting the user and permissions properties on annotations as well as providing some enhancements to the interface.

## Interface Overview

The following elements are added to the Annotator interface by this plugin.

#### Viewer

The plugin adds a section to a viewed annotation displaying the name of the user who created it. It also checks the annotation's permissions to see if the current user can **edit**/**delete** the current annotation and displays controls appropriately.

#### Editor

The plugin adds two fields with checkboxes to the annotation editor (these are only displayed if the current user has **admin** permissions on the annotation). One to allow anyone to view the annotation and one to allow anyone to edit the annotation.

## Usage

Adding the permissions plugin to the annotator is very simple. Simply add the annotator to the page using the `.annotator()` jQuery plugin and retrieve the annotator object using `.data('annotator')`. We now add the plugin and pass an options object to set the current user.

```javascript
var annotator = $('#content').annotator().data('annotator');
annotator.addPlugin('Permissions', {
  user: 'Alice'
});
```

By default all annotations are publicly viewable/editable/deleteable. We can set our own permissions using the options object.

```javascript
var annotator = $('#content').annotator().data('annotator');
annotator.addPlugin('Permissions', {
  user: 'Alice',
  permissions: {
    'read':   [],
    'update': ['Alice'],
    'delete': ['Alice'],
    'admin':  ['Alice']
  }
});
```

Now only our current user can edit the annotations but anyone can view them.

### Options

The options object allows you to completely define the way permissions are handled for your site.

 - `user`: The current user (required).
 - `permissions`: An object defining annotation permissions.
 - `userId`: A callback that returns the user id.
 - `userString`: A callback that returns the users name.
 - `userAuthorize`: A callback that allows custom authorisation.
 - `showViewPermissionsCheckbox`: If `true` displays the "Anyone can view…" checkbox.
 - `showEditPermissionsCheckbox`: If `true` displays the "Anyone can edit…" checkbox.

#### user (required)

This value sets the current user and will be attached to all newly created annotations. It can be as simple as a username string or if your users objects are more complex an object literal.

```javascript
// Simple example.
annotator.addPlugin('Permissions', {
  user: 'Alice'
});

// Complex example.
annotator.addPlugin('Permissions', {
  user: {
    id: 6,
    username: 'Alice',
    location: 'Brighton, UK'
  }
});
```

If you do decide to use an object for your user as well as permissions you'll need to also provide `userId` and `userString` callbacks. See below for more information.

#### permissions

Permissions set who is allowed to do what to your annotations. There are four actions:

 - `read`: Who can view the annotation
 - `update`: Who can edit the annotation
 - `delete`: Who can delete the annotation
 - `admin`: Who can change these permissions on the annotation

Each action should be an array of tokens. An empty array means that anyone can perform that action. Generally the token will just be the users id. If you need something more complex (like groups) you can use your own syntax and provide a `userAuthorize` callback with your options.

Here's a simple example of setting the permissions so that only the current user can perform all actions:

```javascript
annotator.addPlugin('Permissions', {
  user: 'Alice',
  permissions: {
    'read':   ['Alice'],
    'update': ['Alice'],
    'delete': ['Alice'],
    'admin':  ['Alice']
  }
});
```
Or here is an example using numerical user ids:

```javascript
annotator.addPlugin('Permissions', {
  user: {id: 6, name:'Alice'},
  permissions: {
    'read':   [6],
    'update': [6],
    'delete': [6],
    'admin':  [6]
  }
});
```

#### userId(user)

This is a callback that accepts a `user` parameter and returns the identifier. By default this assumes you will be using strings for your ids and simply returns the parameter. However if you are using a user object you'll need to implement this:

```javascript
annotator.addPlugin('Permissions', {
  user: {id: 6, name:'Alice'},
  userId: function (user) {
    if (user && user.id) { 
      return user.id;
    }
    return user;
  }
});
// When called.
userId({id: 6, name:'Alice'}) // => Returns 6
```

NOTE: This function should handle `null` being passed as a parameter. This is done when checking a globally editable annotation.

#### userString(user)

This is a callback that accepts a `user` parameter and returns the human readable name for display. By default this assumes you will be using a string to represent your users name and id so simply returns the parameter. However if you are using a user object you'll need to implement this:

```javascript
annotator.addPlugin('Permissions', {
  user: {id: 6, name:'Alice'},
  userString: function (user) {
    if (user && user.name) {
      return user.name;
    }
    return user;
  }
});
// When called.
userString({id: 6, name:'Alice'}) // => Returns 'Alice'
```

#### userAuthorize(user, token)

This is another callback that allows you to implement your own authorization logic. It receives a user property and a permissions token. Your function will check to see if the user can perform an action based on the token.

The default implementation assumes that the user is a simple string and the tokens used are also strings so simply checks that one equals the other.

```javascript
// This is the default implementation as an example.
annotator.addPlugin('Permissions', {
  user: 'Alice',
  userAuthorize: function (user, token) {
    return user === token;
  }
});
// When called.
userAuthorize('Alice', 'Alice') // => Returns true
userAuthorize('Alice', 'Bob')   // => Returns false
```

A more complex example might involve you wanting to have a groups property on your user object. If the user is a member of the 'Admin' group they can perform any action on the annotation. This might be implemented like so:

```javascript
// This is the default implementation as an example.
annotator.addPlugin('Permissions', {
  user: {
    id: 6,
    name:'Alice',
    group: 'user'
  },
  // Either Alice or the group admin can perform actions on these annotations.
  permissions: {
    'read':   [6, 'group:Admin'],
    'update': [6, 'group:Admin'],
    'delete': [6, 'group:Admin'],
    'admin':  [6, 'group:Admin']
  }, 
  userAuthorize: function (user, token) {
    // If the token is our admin token and the user
    // is in the admin group then authorise.
    if (token === 'group:Admin' && user.group === 'Admin') {
      return true;
    }

    // If it's not an admin token check the id.
    return user.id === token;
  }
});
// When called by a normal user.
userAuthorize({ id: 1, group: 'user' },  'group:Admin')  // => Returns false

// When called by an admin.
userAuthorize({ id: 2, group: 'Admin' }, 'group:Admin')  // => Returns true

// When called by the owner.
userAuthorize({ id: 6, group: 'user' },  6)              // => Returns true
```
