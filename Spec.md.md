TODO Spec
===============

Validation class.

Encapsulates a validation object, as well as some extra specification options, and can validate single values.
The Spec class is rarely used stand-alone as it is only able to validate a single value.

SYNOPSIS:

// Typical creation:
$spec = new Validate\Spec(array(
	'optional'		=> true,
	'description'	=> 'Just an optional description',
	'validation'	=> (new Validate\Validation(array(
		'max_length'	=> 10,
		'regex'			=> '/a/',
		'callbacks'		=> array(
			'is_lc'	=> function($s) { return strtolower($s) == $s; },
		),
	))),
));

// Lazy creation:
$spec = new Validate\Spec(array(
	'optional'		=> true,
	'description'	=> 'Just an optional description',
	'validation'	=> array(
		'max_length'	=> 10,
		'regex'			=> '/a/',
		'callbacks'		=> array(
			'is_lc'	=> function($s) { return strtolower($s) == $s; },
		),
	),
));

// Very lazy creation (Validation options instead of a "validation" key):
$spec = new Validate\Spec(array(
	'optional'		=> true,
	'description'	=> 'Just an optional description',
	'max_length'	=> 10,
	'regex'			=> '/a/',
	'callbacks'		=> array(
		'is_lc'	=> function($s) { return strtolower($s) == $s; },
	),
));

// And finally validating something:
print (int) $spec->validate("hay") . "\n";


* Class name: Spec
* Namespace: Validate





Properties
----------


### $allow_empty

    protected mixed $allow_empty = false





* Visibility: **protected**


### $default

    protected mixed $default





* Visibility: **protected**


### $description

    protected mixed $description





* Visibility: **protected**


### $before

    protected mixed $before





* Visibility: **protected**


### $after

    protected mixed $after





* Visibility: **protected**


### $optional

    protected mixed $optional = false





* Visibility: **protected**


### $validation

    protected mixed $validation





* Visibility: **protected**


### $last_failure

    protected mixed $last_failure





* Visibility: **protected**


Methods
-------


### __construct

    mixed Validate\Spec::__construct(array $args)

Constructor.

The following options are supported:
<pre>
allow_empty	: boolean, allow empty strings to be validated and pass optional check
before		: callback that takes a reference to the value as argument so that it can mutate it before validation
after		: callback that takes a reference to the value as argument so that it can mutate it after validation
default		: any non-null value (even closures!); using this causes null arguments to bypass validation and callbacks
optional	: boolean, if true, then null values are allowed
description	: optional description used in exception messages
validation	: Validation object
</pre>

If unknown arguments are passed and no "validation" option is given, then the Validation object is created using those arguments.

* Visibility: **public**


#### Arguments
* $args **array** - &lt;p&gt;associative array of options&lt;/p&gt;



### __get

    mixed Validate\Spec::__get($key)

PHP magic method that provides public readonly access to protected properties.

All options passed into the constructor can be read using property accessors, e.g. print $spec->optional . "\n";

* Visibility: **public**


#### Arguments
* $key **mixed**



### allow_empty

    boolean Validate\Spec::allow_empty()

Return the allow_empty option as passed into the constructor.



* Visibility: **public**




### getDefault

    string|null Validate\Spec::getDefault()

Return the option as passed into the constructor.



* Visibility: **public**




### description

    string|null Validate\Spec::description()

Return the option as passed into the constructor.



* Visibility: **public**




### before

    boolean Validate\Spec::before()

Return the before option as passed in the constructor.



* Visibility: **public**




### after

    boolean Validate\Spec::after()

Return the after option as passed in the constructor.



* Visibility: **public**




### optional

    boolean Validate\Spec::optional()

Return the optional option as passed in the constructor.



* Visibility: **public**




### validation

    \Validate\Validation|null Validate\Spec::validation()

Return the nocase validation as passed in the constructor.



* Visibility: **public**




### getLastFailure

    string Validate\Spec::getLastFailure()

Return the name of the check the last validation failed on.



* Visibility: **public**




### validate

    boolean Validate\Spec::validate($arg)

Validates the given argument.



* Visibility: **public**


#### Arguments
* $arg **mixed**



### validate_ex

    mixed Validate\Spec::validate_ex($arg)

Validates the given argument and throws a ValidationCheckException on failure.



* Visibility: **public**


#### Arguments
* $arg **mixed**

 