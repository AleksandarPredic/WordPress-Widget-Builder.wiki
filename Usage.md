Using widget builder framework is extremely easy.

## 1. Set configuration array.

Some fields are optional as marked below

```php
$config = array(

	/**
	 * Unique widget id
	 * @var string (required)
	 */
	'base_id' => 'enter-unique-id',

	/**
	 * Widget name
	 * @var string (required)
	 */
	'name' => esc_html__('+ Give your widget a name', 'textdomain'),

	/**
	 * Widger callback function to render frontend html
	 * 
	 * If use class callback, the class instance must be used
	 * If you use array('MyClassName', 'method') than __autoload will not fire properly when
	 * a not-yet-loaded class was invoked through a PHP command
	 * 
	 * @var string|array String if function name is passed, if using class method than it will be array (required)
	 */
	'callback' => 'your-function-name', // Using function
        //'callback' => array( new Your_Class(), 'your-function-name' ), // Using method

	/**
	 * Widget Options
	 * Option array passed to wp_register_sidebar_widget() using $options.
	 * @see https://codex.wordpress.org/Function_Reference/wp_register_sidebar_widget
	 * @var array|string (optional)
	 */
	'widget_ops' => array(
		'classname' => 'your-widget-css-class',
		'description' => esc_html__( 'Your widget widget description', 'textdomain' ),
		'customize_selective_refresh' => false,
	),

	/**
	 * Width and height of the widget
	 * Option array passed to wp_register_widget_control() using $options.
	 * @see https://codex.wordpress.org/Function_Reference/wp_register_widget_control
	 * @var array|string (optional)
	 */
	'control_ops' => array( 
		'width' => 400, 
		'height' => 350 
	),

	/**
	 * Admin widget form section html element.
	 * Example: <p>, ,<section>, <p> 
	 * Can not have value of <div>
	 * @var string (optional)
	 */
	'section_opening_tag' => '<p>',
	/**
	 * Admin widget form section html element.
	 * Example: <p>, ,<section>, <p> 
	 * Can not have value of <div>
	 * @var string (optional)
	 */
	'section_closing_tag' => '</p>',

	/**
	 * Field arguments
	 * @see field reference for supported field types
	 */
	'form_fields' => array()

);
```

## 2. Add form fields

Define form fields you will need in your widget admin form. See [field reference](Fields-reference) about available fields

```php
'form_fields' => array(
       // define form fields
)
```

## 3. Add widget for registration via widget builder framework

Use defined configuration array to add widget for initiation.

```php
if ( function_exists( 'predic_widget' ) ) {
	predic_widget()->add_widget( $config );
}
```

## 4.Write frontend output

Write code that will output widget frontend via provided callback in configuration array.

```'callback' => 'your-function-name'```

Or if using a class method

```'callback' => array( new Your_Class(), 'your-function-name' )```

## 5. Checkout our examples to get you started faster

Please see [our examples](https://github.com/AleksandarPredic/WordPress-Widget-Builder/blob/master/predic-widget/examples/).