### Class: `AbstractDocument`

Provides a basic interface for document number validation and formatting.

##### `new AbstractDocument(input, length)`

- `input` _`<String>`_ String with the document number to validate.
- `length` _`<Number>`_ Maximum/ideal length for the document input.

#### Properties

- `input` _`<String>`_ Input document value for validation.
- `length` _`<Number>`_ Maximum/ideal length for the document input.

#### Declared Methods

##### `toJSON()`

Overrides the default `toJSON` method, returns a POJO from the class' properties.

- **Returns**: _`<Object>`_

##### `toString()`

Overrides the default `toString` method, stringifies the class' instance.

- **Returns**: _`<String>`_

#### Required Methods

##### `format()`

Formats the document input using `RegExp`, masks or any other means.

- **Returns**: _`<String>`_ Formatted value as a string.

##### `validate()`

Validates the document input using algorithms or other means.

- **Returns**: _`<Boolean>`_ **`true`** if valid, **`false`** otherwise.
