This plugin handles setting the user and permissions properties on annotations as well as providing some enhancements to the interface.

## Interface Overview

### Viewer

The plugin adds a section to a viewed annotation displaying the name of the user who created it. It also checks the annotation's permissions to see if the current user can **edit**/**delete** the current annotation and displays controls appropriately.

### Editor

The plugin adds two fields with checkboxes to the annotation editor (these are only displayed if the current user has **admin** permissions on the annotation). One to allow anyone to view the annotation and one to allow anyone to edit the annotation.

## Usage

Adding the permissions plugin to the annotator is very simple. Simply add the annotator to the page using the `.annotator()` jQuery plugin and retrieve the annotator object using `.data('annotator')`. We now add the plugin and pass an options object to set the current user.

    var annotator = $('#content').annotator().data('annotator');
    annotator.addPlugin('Permissions', {
      user: 'Alice'
    });

By default all annotations are publicly viewable/editable/deleteable. We can set our own permissions using the options object.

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

Now only our current user can edit the annotations but anyone can view them.

### Options

The options object allows you to completely define the way permissions are handled for your site.

#### user

This value sets the current user and will be attached to all newly created annotations. It can be as simple as a username string or if your users objects are more complex an object literal.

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

If you do decide to use an object for your user as well as permissions you'll need to also provide `userId` and `userString` callbacks. See below for more information.

#### permissions

Permissions set who is allowed to do what to your annotations. There are four actions:

 - `read`: Who can view the annotation
 - `update`: Who can edit the annotation
 - `delete`: Who can delete the annotation
 - `admin`: Who can change these permissions on the annotation

Each action should be an array of tokens. An empty array means that anyone can perform that action. Generally the token will just be the users id. If you need something more complex (like groups) you can use your own syntax and provide a `userAuthorize` callback with your options.

Here's a simple example of setting the permissions so that only the current user can perform all actions.

    annotator.addPlugin('Permissions', {
      user: 'Alice',
      permissions: {
        'read':   ['Alice'],
        'update': ['Alice'],
        'delete': ['Alice'],
        'admin':  ['Alice']
      }
    });

#### userId

#### userString

#### userAuthorize

