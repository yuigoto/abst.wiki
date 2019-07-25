### Class: `AbstractList`

Sets basic definitions for a data list/dictionary-like object, which works almost the same way as `AbstractEnum`. Instead of numbers, though, this class associates the keys to objects..

##### `new AbstractList(listObject)`

- `listObject` _`<Object<String, Object>>`_ Hashmap-like object with items for the list. Maps strings to objects, where each object must have the following attributes:
  - `id` _`<Number>`_ A unique integer value;
  - `name` _`<String>`_  A human-readable name;
  - `slug` _`<String>`_  A sanitized, all lowercase, string based on `name`;

#### Properties

This class has no publicly accessible properties.

#### Declared Methods

##### `getIdByKey(value)`

Returns the `id` of the object by its `key`.

- `value` _`<String>`_ Key associated with the object.
- **Returns**: _`<Number>`_

##### `getIdByName(value)`

Returns the `id` of the object by its `name`.

- `value` _`<String>`_ Object name.
- **Returns**: _`<Number>`_

##### `getIdBySlug(value)`

Returns the `id` of the object by its `slug`.

- `value` _`<String>`_ Object slug.
- **Returns**: _`<Number>`_

##### `getNameById(value)`

Returns the `name` of the object by its `id`.

- `value` _`<String|Number>`_ Object ID.
- **Returns**: _`<String>`_

##### `getNameBySlug(value)`

Returns the `name` of the object by its `slug`.

- `value` _`<String>`_ Object slug.
- **Returns**: _`<String>`_

##### `getNameByKey(value)`

Returns the `name` of the object by its `key`.

- `value` _`<String>`_ Key associated with the object.
- **Returns**: _`<String>`_

##### `getSlugById(value)`

Returns the `slug` of the object by its `id`.

- `value` _`<String|Number>`_ Object ID.
- **Returns**: _`<String>`_

##### `getSlugByName(value)`

Returns the `slug` of the object by its `name`.

- `value` _`<String>`_ Object name.
- **Returns**: _`<String>`_

##### `getSlugByKey(value)`

Returns the `slug` of the object by its `key`.

- `value` _`<String>`_ Key associated with the object.
- **Returns**: _`<String>`_

##### `getKeyById(value)`

Returns the `key` associated with the object by its `id`.

- `value` _`<String|Number>`_ Object ID.
- **Returns**: _`<String>`_

##### `getKeyByName(value)`

Returns the `key` associated with the object by its `name`.

- `value` _`<String>`_ Object name.
- **Returns**: _`<String>`_

##### `getKeyBySlug(value)`

Returns the `key` associated with the object by its `slug`.

- `value` _`<String>`_ Object slug.
- **Returns**: _`<String>`_

##### `getObjectById(value)`

Returns the `object` itself by its `id`.

- `value` _`<String|Number>`_ Object id.
- **Returns**: _`<Object>`_

##### `getObjectByName(value)`

Returns the `object` itself by its `name`.

- `value` _`<String>`_ Object name.
- **Returns**: _`<Object>`_

##### `getObjectBySlug(value)`

Returns the `object` itself by its `slug`.

- `value` _`<String>`_ Object slug.
- **Returns**: _`<Object>`_

##### `getObjectByKey(value)`

Returns the `object` itself by its `key`.

- `value` _`<String>`_ Key associated with the object.
- **Returns**: _`<Object>`_

##### `toJSON()`

Overrides the default `toJSON` method, returns a POJO from the class' properties.

- **Returns**: _`<Object>`_

##### `toString()`

Overrides the default `toString` method, stringifies the class' instance.

- **Returns**: _`<String>`_

#### Required Methods

There are no required methods to declare on this class.
