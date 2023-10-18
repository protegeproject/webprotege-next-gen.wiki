This page provides some details on naming conventions for Requests, Responses and Events.

## Requests

- A `Request` object is message object that is used to make a request.
- Java records are ideal for implementing requests.
- Requests should implement either the `Request` interface (`edu.stanford.protege.webprotege.common.Request`) or the more specific `ProjectRequest` interface (edu.stanford.protege.webprotege.common.ProjectRequest).
- The Java record that implements the Request should have a name that is suffixed with "Request".  For example, "GetSomethingRequest". 
- Each field in the implementing record should be annotated with a `@JsonProperty` annotation.
- Each type of request has a specific channel name.  For builtin WebProtege requests this name should be prefixed with `webprotege.` and the suffix should be the the name of the Java record without the "Request" suffix.  For example, for "GetSomethingRequest" the channel name could be "webprotege.myrequests.GetSomething".  The channel name should be stored in a public static final String field constant.


## Responses

- A `Response` object is a message object that is used to reply to a request.
- Java records are ideal for implementing responses.
- Responses should implement the `Response` interface (`edu.stanford.protege.webprotege.common.Response`)
- The Java record that implements the Response should have a name that is suffixed with "Response".  For examle, "GetSomethingResponse".
- Each field in the implementing record should be annotated with a `@JsonProperty` annotation.