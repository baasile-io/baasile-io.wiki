Models MUST implement the following methods:

#### `getResourceObject (uri, options = {})`

Returns a JSON that represents the resource when requested through the API.

#### `getRelationshipsObject (uri, options = {})`

Returns a JSON that represents the relationships of the resource when requested through the API.

#### `getRelationshipsReference (uri)`

Returns a JSON that represents an associated resources (its primaries attributes `id` and `type`) to be part of the array `data` of a relationships object. 

#### `getIncludedObjects (uri, options = {})`

Returns an array of the related objects of a resource, to be included in the primary attribute `included` of a response of the API.
