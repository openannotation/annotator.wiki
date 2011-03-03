The Markdown plugin allows you to use [Markdown][#markdown] in your annotation
comments. It will then render them in the Viewer.

## Requirements

This plugin requires that the [Showdown][#showdown] Markdown library be loaded
in the page before the plugin is added to the annotator. To do this simply
[download][#showdown-source] the showdown.js and include it on your page before
the annotator.

```html
  <script src="javascript/jquery.js"></script>
  <script src="javascript/showdown.js"></script>
  <script src="javascript/annotator.min.js"></script>
  <script src="javascript/annotator.markdown.min.js"></script>
```

## Usage

Adding the Markdown plugin to the annotator is very simple. Simply add the
annotator to the page using the `.annotator()` jQuery plugin and retrieve
the annotator object using `.data('annotator')`. Then add the `Markdown`
plugin.

```javascript
  var annotator = $('#content').annotator().data('annotator');
  
  annotator.addPlugin('Markdown');
```

### Options

_There are no options available for this plugin_

[#markdown]: http://daringfireball.net/projects/markdown/
[#showdown]: http://github.com/coreyti/showdown
[#showdown-source]: http://github.com/coreyti/showdown/raw/master/compressed/showdown.js