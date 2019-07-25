### Class: `AbstractStore`

Sets a basic interface for a storage management, be it local, session or another type.

##### `new AbstractStore()`

Nothing needs to be done here.

#### Properties

This class has no publicly accessible properties.

#### Declared Methods

There are no predeclared methods for use.

#### Required Methods

##### `get(key)`

Returns a single item from this store.

- `key` _`<Type>`_ Description.
- **Returns**: _`<*>`_

##### `getAll()`

Returns an object containing all items from this store.

- **Returns**: _`<Object<String, *>>`_

##### `set(key, value)`

- `key` _`<String>`_ Name of the key to set.
- `value` _`<*Type*>`_ Value to store.

##### `remove(key)`

Removes a single item from this store.

- `key` _`<String>`_ Name of the key to remove.

##### `clear()`

Clears all items from this store.
