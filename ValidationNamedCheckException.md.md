Validate\ValidationNamedCheckException
======================================

Extends the [Validate\ValidationCheckException](ValidationCheckException.md) class with a custom contructor and getName() accessor method.
Used for throwing exceptions about failed validations for which the name is known.


* Class name: ValidationNamedCheckException
* Namespace: Validate
* Parent class: [Validate\ValidationCheckException](ValidationCheckException.md)

The following classes and methods throw this exception:

* [Validator::validate()](Validator.md#validate)
* [Validator::validate_pos()](Validator.md#validate_pos)


Methods
-------


### __construct

    __construct(string $name, string $check, mixed $value, string $message = null)

Constructor.

#### Arguments
* $name **string** - _name of check that failed_
* $check **string** - _name of check that failed_
* $value **mixed** - _the value that isn't valid_
* $message **string** - _optional custom message_



### getName

    string|null Validate\ValidationNamedCheckException::getName()

Returns the name of the check, if known, that caused the failure.
