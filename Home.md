This is the [Annotator][#annotator] wiki. Annotator's documentation has recently
moved into the main repository and can be browsed at
http://docs.annotatorjs.org/.

### Plugins (3rd party)
 - [Semantic MediaWiki Plugin](https://www.mediawiki.org/wiki/Extension:Semantic_Text_Annotator) - integrates Annotator in Semantic MediaWiki to annotate wiki sites 
 - [Touch Plugin](https://github.com/aron/annotator.touch.js) - support for touch devices (iOS, Android, etc.)
 - [Offline Plugin](https://github.com/aron/annotator.offline.js) - support for working on documents while offline, using your browser's [localStorage](http://dev.w3.org/html5/webstorage/)
 - [Annotator Wordpress plugin](http://wordpress.org/extend/plugins/annotator-for-wordpress/) - installs and integrates the Annotator with your Wordpress site. ([plugin source code](https://github.com/okfn/annotator-wordpress))
 - [Categories Plugin] (https://github.com/ezietsman/annotator ) - assign pre-defined categories to annotation and highlight each with different colors. (There is a pull request pending that is not yet fully integrated (waiting for tests)). This does not work with HEAD for now and requires a full check out of the fork (based on a slightly older  fork). [plugin source code](https://github.com/ezietsman/annotator/blob/master/src/plugin/categories.coffee)
 - [Roundup Plugin] (https://github.com/ezietsman/annotator ) - provide some integration with the Roundup ticket tracker . [plugin source code](https://github.com/ezietsman/annotator/blob/master/src/plugin/roundup.coffee)
 - [Margin Viewer Plugin](https://github.com/habeanf/annotator/blob/master/src/plugin/marginviewer.coffee) - to display annotations in the margins
 - [Heatmap Plugin](https://github.com/tilgovi/annotator/blob/heatmap/src/plugin/heatmap.coffee) - some heatmap related plugin
 - [Readmill Plugin](https://github.com/aron/annotator.readmill.js) - allows you to submit highlights and comments to [Readmill](http://readmill.com/)
 - [Drupal module](http://drupal.org/project/annotator) - A Drupal module that integrates Annotator with your Drupal site.
 - [Annotorious](http://annotorious.github.io/plug-outs/okfn-annotator.html) - a plugin that integrates
   the Annotorious image annotation library with Annotator
 - [lorestore Plugin](https://github.com/uq-eresearch/annotator/blob/master/src/plugin/lorestore.coffee) - an alternate store plugin that provides compatibility with OpenAnnotation as implemented by [lorestore](https://github.com/uq-eresearch/lorestore)
 - [Motivations Plugin](https://github.com/uq-eresearch/annotator/blob/master/src/plugin/motivations.coffee) - allows OA motivations to be attached to annotations
 - [Prov Plugin](https://github.com/uq-eresearch/annotator/blob/master/src/plugin/prov.coffee) - displays OA provenance properties in annotation viewer
 - [Share-annotator](https://github.com/danielcebrian/share-annotator) - share text and video annotations using social networks or email
 - [Geolocation-annotator](https://github.com/danielcebrian/geolocation-annotator) - set the current user position with HTML5 geolocation to the annotation
 - [richText-annotator](https://github.com/danielcebrian/richText-annotator) - richText give you the possibility to add rich media (rich text, pictures, movies, sounds, ...) using [Tinymce](http://www.tinymce.com/) in your annotations
 - [Symfony-annotator](https://packagist.org/packages/caxy/annotation-bundle) - Symfony Bundle using Annotator and the Store plugin.
 - [tags-annotator](https://github.com/lduarte1991/tags-annotator) - Allows you to set pre-determined tags with color differentiators as well as let the users input their own personal tags in a tokenized way.
 - [Panel Viewer Plugin](https://github.com/albertjuhe/annotator_view) - Universitat Oberta de Catalunya - Allows you to view the annotations in a panel in the right side. You can delete, expand, collapse the panel and find annotations.
 - [OpenVideoAnnotation](https://github.com/CtrHellenicStudies/OpenVideoAnnotation) - plugin to create annotations in video-js using annotator. Project in: [openvideoannotation.org](http://openvideoannotation.org/)
 - [Annotator Validation Plugin](https://github.com/mwasiluk/annotator-validation-plugin) - plugin to validate annotations in editor
 - [Histogram](https://github.com/PoeticMediaLab/LacunaStories/blob/develop/sites/all/modules/custom/annotator/js/histogram.coffee) - Generates a histogram of annotation density in a document
 - [Filters](https://github.com/PoeticMediaLab/LacunaStories/blob/develop/sites/all/modules/custom/annotator/js/filters.coffee) - Provides a way to filter annotations by different fields (e.g., author, category, tag, etc.)
 - [CKEditor](https://github.com/PoeticMediaLab/LacunaStories/blob/develop/sites/all/modules/custom/annotator/js/richtext.coffee) - Embeds CKEditor as the text editor for annotations

### Backend stores

 - [annotator-store](https://github.com/okfn/annotator-store) - the OKFN's reference implementation of the Annotator Store, used to run [AnnotateIt](http://annotateit.org)
 - [roundup fork](https://github.com/ezietsman/annotator-store/) - provide some integration with the Roundup ticket tracker
 - [django-mongo-annotator](https://gitorious.org/django-mongo-annotator/) - store based on Python, Django and MongoDB.
 - [annotator-fluidinfo](https://github.com/kartiksubbarao/annotator-fluidinfo) - Fluidinfo store written in Perl, uses the Mojolicious and Net::Fluidinfo modules
 - [annotator-php](https://github.com/julien-c/annotator-php) - Annotator store built in PHP (Silex) and MongoDB
 - [annotator-store-lite](https://github.com/ikr/annotator-store-lite) - Another PHP implementation of a store, using SQLite; test-driven, Vagrant-ized
 - [Drupal module](http://drupal.org/project/annotator) - Provides an Drupal based backend-store.
 - [MIT Annotation Data Store](https://github.com/hyperstudio/MIT-Annotation-Data-Store) - An annotator-compatible data store written in Node.js + Express.js + MongoDB. Extended by @rsimon to accommodate the [Annotorious image annotation plug-in](http://annotorious.github.com/plug-outs/okfn-annotator.html).
 - [annotator store nodejs](https://github.com/albertjuhe/annotator_nodejs_store) - Universitat Oberta de Catalunya - An annotator aplication with a nodejs, express.js, socket.io and back store in MySQL. Contains panel annotator plug-in (https://github.com/albertjuhe/annotator_view) and a new categorization plug-in.
 - [annotator-couchapp](https://github.com/hypothesis/annotator-couchapp) - [Apache CouchDB](http://couchdb.apache.org/) and/or [Cloudant](http://cloudant.com/)-based Storage implementation.
 -  [eXanore](https://github.com/bwbohl/eXanore) - an eXist-db library implementing the Annotator Storage API
   
## Who's Using It

* [Siyavula](http://projects.siyavula.com/) - for annotating textbooks
* [Hypothes.is](http://hypothes.is/)
* [PaperGrader.org](http://papergrader.org/) - for annotating and grading academic papers
* [AustESE](http://austese.net/) - for annotations in the context of electronic scholarly editions
* [Annotation Studio](http://www.annotationstudio.org/) - an annotation tool for teaching and learning in the humanities, from MIT hyperstudio.
* [Universitat Oberta de Catalunya] (http://www.uoc.edu/) - for annotating subjects.
* [OpenVideoAnnotation] (http://openvideoannotation.org/) - service for video annotations.
* [edX platform] (http://www.equtek.com/clients/edX/annotation/) - Annotation tools for teaching and learning.
* [Lacuna](http://www.lacunastories.com) - A social reading and annotation platform based on Drupal, developed by Stanford's Poetic Media Lab

## Contributors

If you'd like to contribute to the wiki you can do so using the GitHub interface
or a better way is to check out the Wiki and modify it using a text editor.
There's some basic instructions in the [Gollum readme][#gollum-readme].

[#annotator]:     http://okfn.github.com/annotator/
[#gollum-readme]: http://github.com/github/gollum/blob/master/README.md