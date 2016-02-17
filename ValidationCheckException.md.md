Validate\ValidationCheckException
=================================

Extends the [Validate\ValidationException](ValidationException.md) class with a custom constructor and some accessor methods to retrieve information about a failed validation.

* Class name: ValidationCheckException
* Namespace: Validate
* Parent class: [Validate\ValidationException](ValidationException.md)

The following classes and methods throw this exception:

* [Validation::validate_ex()](Validation.md#validate_ex)
* [Spec::validate_ex()](Spec.md#validate_ex)



Methods
-------


### __construct

    __construct(string $check, mixed $value, string $message)

Constructor.

#### Arguments
* $check **string** - _name of check that failed_
* $value **mixed** - _the value that isn't valid_
* $message **string** - _optional custom message_



### getCheck

    string getCheck()

Returns the name of the check that failed.



### getValue

    mixed getValue()

Returns the value that caused the failure.



### getValueSimple

    string getValueSimple()

Returns a simplified string representation of the value that caused the failure.

