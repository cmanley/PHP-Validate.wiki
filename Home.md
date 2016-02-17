WORK IN PROGRESS
=========
API Index
=========

* Validate
    * [Validation](Validate-Validation.md)
    * [Spec](Validate-Spec.md)    
    * [Specs](Validate-Specs.md)
    * [Validator](Validate-Validator.md)
    * [ValidationException](Validate-ValidationException.md)
    * [ValidationCheckException](Validate-ValidationCheckException.md)
    * [ValidationNamedCheckException](Validate-ValidationNamedCheckException.md)


Validate\Validation
===============

Validation class.
Encapsulates validations for validating single values.
This class may be used stand-alone.

* Class name: Validation
* Namespace: Validate


Methods
-------


### __construct

    mixed Validate\Validation::__construct(array $args)

The constructor takes an optional associative array of validations and/or options. 
Passing nothing or an empty array will cause the the object to treat everything as valid.

List of supported validation arguments, in the order that they are checked during validation:

```
* type: allowed type as returned by gettype(), including 'scalar', 'int' (alias of 'integer'), 'float' (alias of 'double')
* types: array of allowed types (see type)
* max_length: max string length, for scalar types
* min_length: min string length, for scalar types
* mb_max_length: max multibyte string length, for scalar types
* mb_min_length: min multibyte string length, for scalar types
* max_value: for numeric types
* min_value: for numeric types
* isa: allowed object type
* resource_type: only used if 'resource' is in 'types' array
* regex: validation regex string, e.g. '/^.{1,50}$/s'
* callback: boolean closure function that receives the value as argument
* callbacks: associative array of boolean closure functions that receive the value as argument
* allowed_values: array of scalars;
	if the test value is a scalar, then it must match one of the values in 'allowed_values';
	if the test value is an array, then all of it's values must match any of the values in 'allowed_values'
```

The following options are supported:
```
*nocase (boolean, makes allowed_values check case insensitive)
```

#### Arguments
* $args **array** - &lt;p&gt;associative array of validations and/or options&lt;/p&gt;



### __get

    mixed Validate\Validation::__get($key)

PHP magic method that provides public readonly access to protected properties.

All options passed into the constructor can be read using property accessors, e.g. print $validation->regex . "\n";

* Visibility: **public**


#### Arguments
* $key **mixed**



### getLastFailure

    string Validate\Validation::getLastFailure()

Return the name of the check the last validation failed on.



* Visibility: **public**




### validate

    boolean Validate\Validation::validate(mixed $arg)

Validates the given argument if it is non-null.



* Visibility: **public**


#### Arguments
* $arg **mixed**



### validate_ex

    mixed Validate\Validation::validate_ex(mixed $arg)

Validates the given argument and throws a ValidationCheckException on failure.

This method is meant for stand-alone use.

* Visibility: **public**


#### Arguments
* $arg **mixed**

