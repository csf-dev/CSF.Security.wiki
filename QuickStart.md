The security API is intentionally left open-ended (based on a number of interfaces) so as not to force too much upon the consumer.  Consequently you must fill in a few of the implementation types yourself, in order to fit your own application.

The following are *the minimal steps required* to begin using this library in your own application.

## 1 - Create a type to represent entered credentials
The first step is to create a new type which will implement the inteface `CSF.Security.Authentication.IPassword`.  You may choose to use `CSF.Security.Authentication.CredentialsWithPassword` as a base class.  Typically you will want something like this (which represents a username as well as a password):

```csharp
using CSF.Security.Authentication;
public class UsernameAndPassword : CredentialsWithPassword
{
  string Username { get; set; }
}
```

## 2 - Create a type to represent the stored serialized credentials
Next, create a type which will represent the credentials stored in your back-end data-store (likely a database). This must implement the interface `CSF.Security.Authentication.IStoredCredentials`.  Typically this will contain the `SerializedCredentials` string (as it must), as well as some form of identifier for the user account (such as a primary key reference).

In this library, the credentials which make up the password hash are stored as a serialized string (by default, JSON is used to serializse the data).  This serialized object contains enough information to fully identify and initialise whichever password-hashing algorithm is being used.  This way it is possible to support multiple hashing alogorithms simultaneously without changing the credentials storage.

```csharp
using CSF.Security.Authentication;
public class StoredCredentials : IStoredCredentials
{
  string SerializedCredentials { get; set; }
  long UserAccountId { get; set; }
}
```

## 3 - Create a service to represent your credentials repository
Create an implementation of `CSF.Security.Authentication.IStoredCredentialsRepository`.  This service should go to your data-store (likely a database) and get the serialized credentials type (created above) based upon an instance of the entered credentials (also created above).

```csharp
using CSF.Security.Authentication;
public class StoredCredentialsRepository : IStoredCredentialsRepository
{
  public StoredCredentials GetStoredCredentials(UsernameAndPassword enteredCredentials)
  {
    // Implementation omitted, but it should use the entered credentials
    // to find the user account and return an appropriate StoredCredentials
    // instance
  }

  IStoredCredentials IStoredCredentialsRepository.GetStoredCredentials(IPassword enteredCredentials)
  {
    return GetStoredCredentials((UsernameAndPassword) enteredCredentials);
  }
}
```

## 4 - Create a request type
This step is not strictly mandatory but it helps to keep later boilerplate code to a minimum.  Create an implementation of `CSF.Security.Authentication.IPasswordAuthenticationRequest` which wraps your entered & stored credentials types.

In almost all scenarios you should be able to just subclass the base implementation with the appropriate generic parameters, including a parameter for the authentication results type.

```csharp
using CSF.Security.Authentication;
public class MyAuthenticationRequest : PasswordAuthenticationRequest<TEntered,TStored,AuthenticationResult>
{
  // Intentionally blank, no code is needed unless you wish to customise
}
```

## 5 - Instantiate the service
You are ready to make use of the authentication service.  You should instantiate it as follows.  Of course in a real application which uses Dependency Injection, the dependency upon the repository would be satisfied automatically.

```csharp
using CSF.Security.Authentication;

// Get your repository type in whatever manner you need
var repository = GetRepository();

var service = new PasswordAuthenticationService<MyAuthenticationRequest>(repository);
```

## 6 - Try logging in
```csharp
// Get the username and password with which the user attempted to log in
var usernameAndPassword = GetUsernameAndPassword();

// The result indicates whether the authentication was a success or not
var result = service.Authenticate();
```