Stub page for WebIntents and annotation.

This is related to [Extensions](Extensions). There is some [support in chrome](http://www.chromium.org/developers/web-intents-in-chrome) for registering application support for intents and even prompting installation via the Chrome store when pages request that intent. This opens interesting possibilities for embedding and distributing Annotator.

It's also possible that using intents for annotation avoids cross domain authentication entirely. Annotating in a new window may be appropriate for some space-constrained situations, such as when annotating on a mobile device.

Through WebIntents, the various widgets of Annotator could possibly be decoupled and mediated by a standard. This might make UI more directly customizable through plugins.