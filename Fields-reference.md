## Important - array key is required

When defining form_fields array, **each value must have defined key** that will be used for widget name and id. Also you will be able to retrieve admin configuration values on frontend via the same key.

## Input type: text, password, search, tel, button

```php
'text_field_name' => array(
	'type' => 'text', // Required  // Input type: text, password, search, tel, button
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

## Image, file uploader

```php
/**
 * Uploader field accept both attachment id or url as param. Also in the field user can enter external url
 * and field will automatically use url or generate attachment url if attachment id provided.
 * 
 * NOTICE: Default value can not be attachment id, only url.
 * 
 * This field can also be used for files upload, but file preview may not be displayed properly
 */
'uploader_field_name' => array(
	'type' => 'uploader_image', // Required
	'label' => esc_html__( 'Label name:', 'textdomain' ), // Optional
	'default' => 'https://example.com/image.jpg' // Optional // accept url only
)
```

## IconPicker

```php
/**
 * FontAwesome iconpicker field
 *
 * Iconpicker type can be used to insert your own icons.
 * You need to add styles to widgets admin screen, than use filter "predic_widget_fa_iconpicker_icons_array" to add your icons.
 * Last step is to use the "holder" argument to define your icon html element. This is default value "<i class="fa %s" aria-hidden="true"></i>",
 * please note that %s stands for your icon class name that will be inserted automatically
 */
'fa_iconpicker_field_name' => array(
	'type' => 'fa-iconpicker', // Required
	'label' => esc_html__( 'Iconpicker FontAwesome', 'textdomain' ), // Optional
	'default' => 'fa-address-book-o', // Optional
	'holder' => '', // Optional, default value is <i class="fa %s" aria-hidden="true"></i>
        'icons' => array (
		'fa-500px',
		'fa-address-book',
		'fa-address-book-o',
	) // Optional to use only selected icons
)
```