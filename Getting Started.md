## Downloading the Annotator

To get the Annotator up and running on your website you'll need to download the
source code. To do this visit the [download area][#download] and grab the
latest version. Once unzipped you'll want the content of the _pkg/_ folder. This
contains the annotator source code as well as the supported plugins.

## Including the Annotator on your webpage

Now we need to add the downloaded code to your webpage, to do this simply add
them to the HTML before your other scripts but after jQuery.

NOTE: The annotator requires jQuery 1.5 or greater.

```html
  <script src="javascript/jquery.1.5.1.js"></script>
  <script src="javascript/annotator.min.js"></script>
  <script src="javascript/my-javascript.js"></script>
```

Then simply include the annotator CSS in the `<head>` of your document.

```html
  <link rel="stylesheet" href="css/annotator.min.css"></script>
```

Remember that you do not have to necessarily serve the annotator library from your site. In fact you can simply link to one of the minified versions of the Annotator JavaScript and the CSS files that we make available on our servers. The following snippet will include the full JavasScript code of Annotator version 1.0.0rc3. 
 
```html
  <script src="http://assets.annotateit.org/annotator/v1.0.0rc3/annotator.min.js"></script>
```

For each Annotator release, we make available the following assets:

```html
  http://assets.annotateit.org/annotator/{version}/annotator-full.min.js
  http://assets.annotateit.org/annotator/{version}/annotator.min.js
  http://assets.annotateit.org/annotator/{version}/annotator.min.css
```

Use `annotator-full.min.js` if you want to include both the core and the plugins. Use `annotator.min.js` instead if you need only the core.

## Setting up the Annotator

Setting up the annotator is a single line of code. Use jQuery to select the
element that you would like to annotate eg. `<div id="content">...</div>` and
call the `.annotator()` method on it:

```javascript
  jQuery(function ($) {
    $('#content').annotator();
  });
```

The Annotator will now be loaded in the `#content` element. Select some text
to see it in action.

## Adding plugins

To add a plugin first make sure that you're loading the script into the page.
Then call `.annotator('addPlugin', 'PluginName')` to load the plugin. Options
can also be passed to the plugin as additional parameters after the plugin
name.

Here we add the tags plugin to the page:

```javascript
  jQuery(function ($) {
    $('#content').annotator().annotator('addPlugin', 'Tags');
  });
```

For more information on available plugins check the navigation to the right of
this article. Or to create your own check the
[[creating a plugin section|Plugin Development]].

## Saving annotations

In order to keep your annotations around longer than a single page view you'll
need to set up a store on your server or use an external service like
[annotateit.org][#annotateit]. For more information on storing annotations
check out the [[Store Plugin]] on the wiki.

[#download]: http://github.com/okfn/annotator/downloads
[#annotateit]: http://annotateit.org
