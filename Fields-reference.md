# Fields reference

## Important - array key is required

When defining form_fields array, **each value must have defined key** that will be used for widget name and id. Also you will be able to retrieve admin configuration values on frontend via the same key.

## Input type: text, email, password, search, tel, url, button

```php
'text_field_name' => array(
	'type' => 'text', // Required  // Input type: text, email, password, search, tel, url, button
	'label' => esc_html__('Label name:', 'textdomain'), // Optional
	'placeholder' => esc_html__('Placeholder text', 'textdomain'), // Optional
	'default' => esc_html__('Default text', 'textdomain') // Optional
)
```

## Textarea

```php
/**
 * When echo textarea content use this fucntion to preserve new lines (convert them to <br />)
 * wp_kses_post( nl2br( $description ) )
 */
'textarea_field_name' => array(
	'type' => 'textarea', // Required
	'label' => esc_html__( 'Label name:', 'pbtheme' ), // Optional
	'placeholder' => esc_html__( 'Enter description here', 'pbtheme' ), // Optional
	'default' => esc_html__( 'Default text', 'textdomain' ) // Optional
)
```

## Select

```php
'select_field_name' => array(
	'type' => 'select', // Required
	'label' => esc_html__( 'Label name:', 'textdomain' ), // Optional
	'options' => array( // Required
		'one' => esc_html__( 'One', 'textdomain' ),
		'two' => esc_html__( 'Two', 'textdomain' ),
		'three' => esc_html__( 'Three', 'textdomain' ),
		'four' => esc_html__( 'Four', 'textdomain' ),
	),
	'default' => 'two' // Optional
)

/**
 * Using function or method to output select options
 * Use this when it is too early to output options when defining from_fields
 * 
 * Example: if trying to get all product categories when defining form_fields
 *          you will get invalid taxonomy as it is too early, and taxonomy wasn't registered yet
 */
'select_field_name' => array(
	'type' => 'select', // Required
	'label' => esc_html__( 'Label name:', 'textdomain' ), // Optional
	'options' => array( 'callable' => array( $class_instance, 'method_name' ) ), // Using method
	//'options' => 'callable' => 'function_name', // Using function 
	'default' => 'two' // Optional
)
```

## Color picker

```php
/**
 * Set alpha => false if you don't want opacity option in color picker
 */
'color_field_name' => array(
	'type' => 'color', // Required
	'label' => esc_html__( 'Label name:', 'textdomain' ), // Optional
	'alpha' => true, // Optional
	'default' => '#FF0000' // Optional
)
```

## Image

```php
/**
 * Uploader field accept both attachment id or url as param. Also in the field user can enter external url
 * and field will automatically use url or generate attachment url if attachment id provided.
 * 
 * NOTICE: Default value can not be attachment id, only url
 */
'uploader_field_name' => array(
	'type' => 'uploader_image', // Required
	'label' => esc_html__( 'Label name:', 'textdomain' ), // Optional
	'default' => 'https://example.com/image.jpg' // Optional // accept url only
)
```