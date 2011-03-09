The Auth plugin compliments the [[Store Plugin]] by providing authentication
for requests. This may be necessary if you are running the Store on a separate
domain or using a third party service like annotateit.org.

The plugin works by requesting an authentication token from the local server and
then provides this in all requests to the store. For more details see the
[[specification|Authentication]].

## Usage

Adding the Auth plugin to the annotator is very simple. Simply add the annotator
to the page using the `.annotator()` jQuery plugin. Then call the `.addPlugin()`
method eg. `.annotator('addPlugin', 'Auth')`.

```javascript
  var content = $('#content'));
  content.annotator('addPlugin', 'Auth', {
    tokenUrl: '/auth/token'
  });
```

## Options

The following options are available to the Auth plugin.

 - `tokenUrl`: The URL to request the token from. Defaults to `/auth/token`.
 - `token`: An auth token. If this is present it will not be requested from
   the server. Defaults to `null`.
 - `autoFetch`: Whether to fetch the token when the plugin is loaded. Defaults
   to `true`

#### token

The following properties can be applied to the Auth token.

 - `authToken`: An auth token calculated as per the specification.
 - `authTokenIssueTime`: The time the token was issued.
 - `authTokenTTL`: The time the token is active for.
 - `accountId`: The consumer account id on the store.
 - `userId`: The user id for the authenticating user.


Example:

```javascript
  auth.setToken({
    authToken: 'hashed-string',
    authTokenIssueTime: 1299668564194,
    authTokenTTL: 86400,
    accountId: 'unique-string',
    userId: 'alice'
  });
```
