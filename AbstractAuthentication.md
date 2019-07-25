### Class: `AbstractAuthentication`

Sets basic definitions for a basic authentication and login status controller.

##### `new AbstractAuthentication()`

Constructor doesn't need any parameter.

#### Properties

This class has no publicly accessible properties.

#### Declared Methods

There are no predeclared methods for use.

#### Required Methods

##### `authenticate(user)`

Executes authentication for the `user` object provided and sets session data somewhere.

- `user` _`<Object>`_ Object containing authentication data for a user account.
- **Returns**: _`<*>`_ Depends on implementation, may return data or not.

##### `logout()`

Executes logout and clears session data for the current user.

- **Returns**: _`<*>`_ Depends on implementation, may return something or not.

##### `status()`

Use it to check and retrieve the current user's authentication status, session data or other information related to the current session.

- **Returns**: _`<*>`_ Session/user data, might return `null`, `false` or anything else if no session is present.
