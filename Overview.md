# Overview
The CSF security library provides some boilerplate code to create best-practices authentication/login systems. It is not a one-size fits all solution, it is designed to integrate with your own application's types and services.

Learn more by reading about [the extension points](ExtensionPoints) as well as following [the quick-start guide](QuickStart).

## Authentication process
The overall process for authentication is as follows:

### Find the user account
The credentials entered by the user (typically a username and a password) are used to look up a set of stored credentials in a repository. These stored credentials correspond to a user account in the data-store (usually a database).

The data-store returns an object which uniquely identifies a user and contains a serialized credentials **string**. That string contains a representation of the users hashed password, salt and any other initialisation parameters required by the hashing algorithm in use.

Should no stored credentials be found, then authentication fails. This means that the credentials entered do not match any known user account (nonexistent username).

### Deserialize the credentials object
The string which is part of the stored credentials is deserialized. By default it is expected to be in JSON format, with a prefix indicating the credentials type.

This gives us an object instance containing the password hash and all of the other parameters relevant to the hashing algorithm.

If the object could not be deserialized then authentication fails (invalid or unsupported credentials).

### Initialise the password verifier
Using the deserialized object (and the parameters contained within), a **password verifier** is initialized.

At present, the only verifier supported by this library uses the **PBKDF2** algorithm, however it may be extended with any other types as desired.

If no verifier could be initialised from the credentials object then authentication fails (invalid or unsupported credentials object).

### Verify the password
The verifier is used to verify the password which the user entered.

This returns either true or false.

### The result is returned
Finally, the results of the authentication process is analysed and an authentication result is created and returned to the calling code.