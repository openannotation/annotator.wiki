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
  <script src="javascript/annotator-full.min.js"></script>
  <script src="javascript/my-javascript.js"></script>
```

Then simply include the annotator CSS in the `<head>` of your document.

```html
  <link rel="stylesheet" href="css/annotator.min.css"></script>
```

Remember that you do not have to necessarily serve the annotator library from your site. In fact you can link directly to the minified JavaScript and CSS files that we make available on our servers. This snippet will include the full JavasScript code of Annotator version 1.0.0rc3.

```html
  <script src="http://assets.annotateit.org/annotator/v1.0.0rc4/annotator.min.js"></script>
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

## Setting up the default plugins

We include a special setup function in the `annotator-full.min.js` file that
installs all the default plugins for you automatically. To run it just add a
call to `.annotator("setupPlugins")`.

```javascript
  jQuery(function ($) {
    $('#content').annotator().annotator('setupPlugins');

    // Include AnnotateIt credentials to load the store plugin.
    $('#content').annotator().annotator('setupPlugins', {
      userId:    'bill',
      userName:  'Bill',
      accountId: 'some-long-acccount-id',
      authToken: 'an-even-longer-auth-token'
    });
  });
```

This will setup the following:

 1. Include the [[Tags|Tags Plugin]], [[Filter|Filter Plugin]] &
    [[Unsupported|Unsupported Plugin]] plugins.
 2. If credentials for the [AnnotateIt store][#annotateit] are provided it
    will set up the [[Permissions|Permissions Plugin]] and [[Store|Store Plugin]]
    plugin.
 3. If the Showdown library has been included on the page the
    [[Markdown|Markdown Plugin]] will also be loaded.

You can further customise the plugins by providing an object containing options
for individual plugins. Or to disable a plugin set it's attribute to `false`.

```javascript
  jQuery(function ($) {
    $('#content').annotator().annotator('setupPlugins');

    // Customise the default plugin options with the third argument.
    $('#content').annotator().annotator('setupPlugins', {}, {
      Tags: false, // Disable the tags plugin.
      Filter: {
        addAnnotationFilter: false, // Turn off default annotation filter.
        filters: [{label: 'Quote', property: 'quote'}] // Add a quote filter.
      }
    });
  });
```

## Adding more plugins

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
