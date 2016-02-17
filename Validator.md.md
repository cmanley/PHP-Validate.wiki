TODO: Validator
===============

Encapsulates a field definition.

SYNOPSIS

# Using named parameters:
$validator = new Validate\Validator(array(
	'remove_extra' => true,
	'specs' => array(
		'name'	=> array(
			'type'			=> 'string',
			'max_length'	=> 2,
			'max_length'	=> 30,
		),
		'birthdate' => array(
			'type'	=> 'string',
			'regex'	=> '#^[0-3]\d/[01]\d/\d{4}$#', // expect dd/mm/yyyy
			'after'	=> function(&$value) { // want yyyy-mm-dd
				if (is_string($value) && preg_match('#^(\d{2})/(\d{2})/(\d{4})$#', $value, $matches)) {
					$value = $matches[3] . '-' . $matches[2] . '-' . $matches[1];
				}
			},
			'optional' => true,
		),
		'score' => array(
			'types' => array('float', 'integer'),
			'max_value'	=> 10,
			'min_value'	=> 0,
		),
	),
));

$params = array(
	'name'		=> 'Jane',
	'birthdate'	=> '31/01/1984',
	'score'		=> 7,
	'height'	=> 160,
),
$params = $validator->validate($params);


# Using positional parameters:
function my_str_replace() {
	my $args = (new Validate\Validator(array(
		'specs' => array(
			array(
				'type' => 'scalar',
			),
			array(
				'type' => 'scalar',
			),
			array(
 				'type' => 'scalar',
			),
		),
	))->validate_pos(func_get_args());
	$search		= $args[0];
	$replace	= $args[1];
	$subject	= $args[2];
	return str_replace($search, $replace, $subject);
}
print my_str_replace('him', 'her', $string);


* Class name: Validator
* Namespace: Validate





Properties
----------


### $allow_extra

    protected mixed $allow_extra = null





* Visibility: **protected**


### $empty_delete

    protected mixed $empty_delete = true





* Visibility: **protected**


### $empty_null

    protected mixed $empty_null = null





* Visibility: **protected**


### $prefix

    protected mixed $prefix = ''





* Visibility: **protected**


### $remove_extra

    protected mixed $remove_extra = false





* Visibility: **protected**


### $specs

    protected mixed $specs = null





* Visibility: **protected**


Methods
-------


### __construct

    mixed Validate\Validator::__construct(array $args)

Constructor.

The following options are supported:
<pre>
allow_extra		- allow extra parameters for which there are no specs.
empty_delete	- delete empty key value pairs; default true
empty_null		- null values of empty key value pairs
prefix			- for nested validators: set this to whatever you want to prefix parameter names with in exception messages.
remove_extra	- remove extra parameters for which there are no specs.
specs			- if not given, then no validation will take place
</pre>

* Visibility: **public**


#### Arguments
* $args **array**



### __get

    mixed Validate\Validator::__get($key)

PHP magic method that provides public readonly access to protected properties.

All options passed into the constructor can be read using property accessors, e.g. print $spec->optional . "\n";

* Visibility: **public**


#### Arguments
* $key **mixed**



### specs

    array|null Validate\Validator::specs()

Returns the specs passed to the constructor.



* Visibility: **public**




### validate

    array Validate\Validator::validate(array $args)

Validates the given associative array.



* Visibility: **public**


#### Arguments
* $args **array** - &lt;p&gt;associative array&lt;/p&gt;



### validate_pos

    array Validate\Validator::validate_pos(array $args)

Validates a plain positional array of arguments.

Since all PHP arrays are really associative, this function reindexes the args and the specs.
Because of this, you can use still use strings for keys in either the args or the specs.

* Visibility: **public**


#### Arguments
* $args **array**

 