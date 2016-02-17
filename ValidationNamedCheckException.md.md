TODO ValidationNamedCheckException
===============

ValidationNamedCheckException class.




* Class name: ValidationNamedCheckException
* Namespace: Validate
* Parent class: [Validate\ValidationCheckException](Validate-ValidationCheckException.md)





Properties
----------


### $name

    protected mixed $name





* Visibility: **protected**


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
* This method is defined by [Validate\ValidationCheckException](Validate-ValidationCheckException.md)


#### Arguments
* $check **string** - &lt;p&gt;name of check that failed&lt;/p&gt;
* $value **mixed** - &lt;p&gt;the value that isn&#039;t valid&lt;/p&gt;
* $message **string** - &lt;p&gt;optional custom message&lt;/p&gt;



### getName

    string|null Validate\ValidationNamedCheckException::getName()

Return the name of the key, if known, that caused the failure.



* Visibility: **public**




### getCheck

    string Validate\ValidationCheckException::getCheck()

Return the name of the check that failed.



* Visibility: **public**
* This method is defined by [Validate\ValidationCheckException](Validate-ValidationCheckException.md)




### getValue

    mixed Validate\ValidationCheckException::getValue()

Return the value that caused the failure.



* Visibility: **public**
* This method is defined by [Validate\ValidationCheckException](Validate-ValidationCheckException.md)




### getValueSimple

    string Validate\ValidationCheckException::getValueSimple()

Return a simplified string representation of the value that caused the failure.



* Visibility: **public**
* This method is defined by [Validate\ValidationCheckException](Validate-ValidationCheckException.md)


 