This plugin allows the user to tag their annotations with keywords.

## Interface Overview

The following elements are added to the Annotator interface by this plugin.

#### Viewer

The plugin adds a section to a viewed annotation displaying any tags that have
been added.

#### Editor

The plugin adds an input field to the editor allowing the user to enter a
space separated list of tags.

## Usage

Adding the tags plugin to the annotator is very simple. Simply add the annotator
to the page using the `.annotator()` jQuery plugin and retrieve the annotator
object using `.data('annotator')`. Then add the `Tags` plugin.

```javascript
var annotator = $('#content').annotator().data('annotator').addPlugin('Tags');
```

### Options

_There are no options available for this plugin_
