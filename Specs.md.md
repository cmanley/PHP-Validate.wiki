TODO: Specs
===============

Encapsulates an (associative) array of Spec objects.




* Class name: Specs
* Namespace: Validate
* This class implements: Countable, IteratorAggregate, ArrayAccess




Properties
----------


### $pairs

    private mixed $pairs





* Visibility: **private**


### $boolean_spec_true

    private mixed $boolean_spec_true





* Visibility: **private**
* This property is **static**.


### $boolean_spec_false

    private mixed $boolean_spec_false





* Visibility: **private**
* This property is **static**.


Methods
-------


### __construct

    mixed Validate\Specs::__construct(array $pairs)

Constructor.

Typically, values must be Spec objects.
If boolean values are given, then these are converted into a Spec object with optional => !boolean.
If array values are given, then these are passed as arguments into the constructor of a new Spec object.

* Visibility: **public**


#### Arguments
* $pairs **array**



### _booleanToSpec

    mixed Validate\Specs::_booleanToSpec(boolean $value)

Returns a Spec object for the given boolean value.

This is used internally when assigning boolean values instead of Spec objects.

* Visibility: **private**
* This method is **static**.


#### Arguments
* $value **boolean**



### _checkKeyValuePair

    mixed Validate\Specs::_checkKeyValuePair(string $key, $value)

Checks the given key value pair.



* Visibility: **private**
* This method is **static**.


#### Arguments
* $key **string**
* $value **mixed**



### count

    integer Validate\Specs::count()

Return count of items in collection.

Implements countable

* Visibility: **public**




### getIterator

    \Validate\ArrayIterator Validate\Specs::getIterator()

Implements IteratorAggregate



* Visibility: **public**




### offsetSet

    mixed Validate\Specs::offsetSet($offset, $value)

Implements ArrayAccess



* Visibility: **public**


#### Arguments
* $offset **mixed**
* $value **mixed**



### offsetExists

    boolean Validate\Specs::offsetExists($offset)

Implements ArrayAccess



* Visibility: **public**


#### Arguments
* $offset **mixed**



### offsetUnset

    mixed Validate\Specs::offsetUnset($offset)

Implements ArrayAccess



* Visibility: **public**


#### Arguments
* $offset **mixed**



### offsetGet

    boolean Validate\Specs::offsetGet($offset)

Implements ArrayAccess



* Visibility: **public**


#### Arguments
* $offset **mixed**



### toArray

    array Validate\Specs::toArray()

Returns the collection as an array.



* Visibility: **public**




### keys

    array Validate\Specs::keys()

Returns the keys because array_keys() can't (yet).



* Visibility: **public**


 