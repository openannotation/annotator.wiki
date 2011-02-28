How do we authorise users' browsers to create annotations on a Consumer's
behalf? There are three entities involved:

 1. The Service Provider (e.g. annotations.okfn.org or something similar)
 2. The Consumer (e.g. OpenShakespeare)
 3. The User (and the User Agent)

Initially, the Consumer must register with the Service Provider: "I
would like you to store my users' annotations on my behalf"

After that, I'd like communication between the Consumer and the
Service Provider to be minimal, and for annotations to be created only
by communication between the Consumer and the User, and the User and
the Service Provider.

## Authentication Specification

### Nomenclature

* Annotations are stored on the annotation store Service Provider (SP) -- e.g. annotations.okfn.org
* Texts to be annotated, and configuration of the annotator, is provided by the Consumer (C) -- e.g. openshakespeare.org
* User (U) visits client site using a User Agent (UA)

To aid comprehension, parallels are drawn with OAuth standard terminology. However, for clarity, it should be noted that communication is not needed between SP and C at the time U comes into contact with C's website. Issue of a Consumer Key (consumerKey) has already occurred by this point.

#### Definitions

Unless otherwise specified, the meanings of the following are:

* consumerKey = Consumer Key as issued by SP
* consumerSecret = Consumer Secret as issued by SP

  * NB: consumerSecret must never be sent over the wire after initial issue to the Consumer. It must never be revealed by the Consumer to any User.

* authTokenTTL = Authentication token lifetime (in seconds) as agreed by C and SP
* authTokenIssueTime = ISO8601-formatted time at which authToken was issued
* authToken = SHA256(consumerSecret + userId + authTokenIssueTime)

  * NB: + indicates string concatenation
  * NB: authToken must be computed on the Consumer's servers, not in the UA.

* annotation = JSON-serialized representation of an annotation
* userId = unique user identifier as defined by the Consumer

NB: this does not need to be globally unique, but must be locally unique to each of the consumer's users. If users share their userId, they will be able to forge each other's requests to the SP.

### Timeline

1. U opens C's site.
2. U logs in to site, and is authenticated to C as userId.
3. UA sends a GET request to C to retrieve an authentication token and associated information. If U is logged in as userId, C responds with a JSON dictionary, the "authentication envelope", containing the following keys:
    
       { consumerKey
       , authToken
       , authTokenIssueTime
       , authTokenTTL
       , userId
       }

   * If U is not logged in, should respond with an HTTP 401 status code.
   * NB: Strictly, consumerKey, and userId need not be sent in every such response, but the protocol is simpler if we ignore this.

4. C website javascript saves AuthToken object in page scope. Before every annotation request, it should call isValid() on the token. This should, at the very least, ensure that:

        authTokenIssueTime + authTokenTTL < time.now

5. If the authToken is valid, then the annotation request can be made, including all the key-value pairs in the authentication envelope in the request. If not, we should return to step 3 and retrieve a new authentication token before attempting the request.

6. The SP receives the request. It retrieves the consumerSecret corresponding to the provided consumerKey from its database. It computes SHA256(getConsumerSecretForConsumer(request.consumerKey) + request.userId + request.authTokenIssueTime). If the result is not identical to authToken, the request can be discarded at this point.

7. If we reach this stage, the request is authentic, but not necessarily valid. The SP should retrieve the authTokenTTL from its internal database (NB: it should not use the authTokenTTL provided in the request), parse the ISO8601 authTokenIssueTime provided in the request, and assert that:

        parseISO8601(request.authTokenIssueTime) + getAuthTokenTTLForConsumer(consumerKey) < time.now

8. If this condition is fulfilled, the request is both authentic and valid, and should be dealt with appropriately.

9. If either step 6 or 7 fails, the request should return an HTTP 401 status code.

## Colophon

Copied from original at:

 * http://lists.okfn.org/pipermail/okfn-help/2010-December/000980.html
 * http://dl.dropbox.com/u/171123/annotator-auth-notes.html
