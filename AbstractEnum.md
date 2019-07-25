### Class: `AbstractEnum`

Description.

##### `new AbstractEnum(enumObject)`

- `enumObject` _`<Object>`_ Enum-like object, containing key-value pairs of distinct strings mapped to numbers.
    **Example:**
    ```js
    {
      VALUE_A: 1,
      VALUE_B: 2,
      VALUE_C: 3,
      ...
      VALUE_N: 99
    }
    ```

#### Properties

This class has no publicly accessible properties.

#### Declared Methods

##### `get(value)`

Returns the entry key based on its value, if non-existent returns "UNKNOWN" (so be careful when overriding).

- `value` _`<Number>`_ Value attached to a key.
- **Returns**: _`<String>`_

##### `getKeys()`

Returns all keys from this enum as an array.

- **Returns**: _`<Array>`_

##### `getValues()`

Returns all values from this enum as an array.

- **Returns**: _`<Array>`_

##### `toJSON()`

Overrides the default `toJSON` method, returns a POJO from the class' properties.

- **Returns**: _`<Object>`_

##### `toString()`

Overrides the default `toString` method, stringifies the class' instance.

- **Returns**: _`<String>`_

#### Required Methods

There are no required methods to declare on this class.
