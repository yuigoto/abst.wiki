### Class: `AbstractValidation`

Implements a basic interface for a validator-type class.

Validates a single input at a time.

##### `new AbstractValidation(input)`

- `input` _`<String>`_ Input value for validation.

#### Properties

- `input` _`<Type>`_ Input value for validation.

#### Declared Methods

##### `toJSON()`

Overrides the default `toJSON` method, returns a POJO from the class' properties.

- **Returns**: _`<Object>`_

##### `toString()`

Overrides the default `toString` method, stringifies the class' instance.

- **Returns**: _`<String>`_

#### Required Methods

##### `validate()`

Validates the data on `input`.

- **Returns**: _`<Boolean>`_

##### `message()`

Returns a message regarding the last/current validation status for `input`.

- **Returns**: _`<String>`_
