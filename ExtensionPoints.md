# Extension points
The CSF.Security library has extension points at which developers may hook into the authentication process and add custom logic.

## Custom services
There are four services used by the `PasswordAuthenticationService<TRequest>` type.

Only one of these is mandatory, the other three will fall-back to default implementations of they are not provided explicitly. However, you may customise this library by implementing the relevant interfaces with your own types and passing them to the service in its constructor.

### The credentials repository
`IStoredCredentialsRepository` is the only mandatory dependency for the authentication service. This is a service which - given some entered credentials - finds user account information and stored credentials in some kind of data-store.

Typically you would implement this with a database lookup which searches for a user using the username entered.

### The authentication request factory
The authentication request is a container object which holds all of the relevant objects relating to a single authentication attempt. Effectively it encapsulates the context of that single request to authenticate.

The `IRequestFactory<TRequest>` is a factory type for that request object.

If your request type has a parameterless constructor then you may use the default implementation. If it has more complex creation requirements then you may create your own implementation of this service.

### The credentials serializer
`ICredentialsSerializer` describes a service which takes a serialized string and returns a deserialized object.

By default an implementation is provided which uses JSON, along with a prefix indicating the type name of the credentials object to be deserialized.

The serializer is also responsible for converting a credentials object into a serialized string.

### The verifier factory
The verifier factory takes a deserialized credentials object and constructs/initializes an appropriate verifier service. Its interface is `IPasswordVerifierFactory`.

This is designed in this manner because many hashing algorithms come with 'initialisation parameters' (such as, for PBKDF2, the iteration count). By initialising the verifier using the full credentials object we can ensure that all of these are available at construction time.

It also allows us to support multiple hashing algorithms, using whichever is appropriate to the credentials object.

## Attaching event handlers
A second mechanism for adding your own behaviours to the authentication process is to attach your own event handlers to the five events upon the `PasswordAuthenticationService<TRequest>` type.

The five available events are:

* BeforeGetStoredCredentials
* BeforeVerifyPassword
* AfterVerifyPassword
* SuccessfulAuthentication
* FailedAuthentication

Handlers at any of these events are provided with the full authentication request object (as it stands at that point in time) and may observe or modify its state.

## Subclassing the authentication service
Finally, as with any API, the service itself may be subclassed. All of its functionality is declared virtual and is suitable for overriding.
