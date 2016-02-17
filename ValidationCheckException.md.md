TODO ValidationCheckException
===============

ValidationCheckException class.




* Class name: ValidationCheckException
* Namespace: Validate
* Parent class: [Validate\ValidationException](Validate-ValidationException.md)





Properties
----------


### $check

    protected mixed $check





* Visibility: **protected**


### $value

    protected mixed $value





* Visibility: **protected**


Methods
-------


### __construct

    mixed Validate\ValidationCheckException::__construct(string $check, mixed $value, string $message)

Constructor.



* Visibility: **public**


#### Arguments
* $check **string** - &lt;p&gt;name of check that failed&lt;/p&gt;
* $value **mixed** - &lt;p&gt;the value that isn&#039;t valid&lt;/p&gt;
* $message **string** - &lt;p&gt;optional custom message&lt;/p&gt;



### getCheck

    string Validate\ValidationCheckException::getCheck()

Return the name of the check that failed.



* Visibility: **public**




### getValue

    mixed Validate\ValidationCheckException::getValue()

Return the value that caused the failure.



* Visibility: **public**




### getValueSimple

    string Validate\ValidationCheckException::getValueSimple()

Return a simplified string representation of the value that caused the failure.



* Visibility: **public**


 