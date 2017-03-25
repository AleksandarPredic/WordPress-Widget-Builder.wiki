You can create your own custom admin form field and extend widget builder.

### To add custom field follow this steps:

#### 1. **Create class for your field**. 

This class must extend abstract class Predic_Widget_Form_Field.
The easiest way is to checkout our example [custom form field class](https://github.com/AleksandarPredic/WordPress-Widget-Builder/blob/master/predic-widget/examples/custom-admin-form-field.php)

#### 2. **Use filter to add your custom field** to the list of supported fields.

Please note: If you need to add textarea field, include in it's type word "textarea" to apply sanitization for texarea. That will enable you to enter iframe into that field. 

In function that is called by filter, you need to add new array key with your new custom field type (name).

```php
/**
 * custom_textarea is your type when adding fields in configuration array
 */
$fields_classes['custom_textarea'] = array(
	'class' => 'Custom_Textarea_Form_Field',
	'path' => dirname( __FILE__ ) . '/custom-admin-form-field.php'
);
```

Let's clarify this:
* 'custom_textarea' key is your new field type. When you define form_fields configuration array, you will pass this as type agrument.
* 'class' is the PHP class name of your new custom field
* 'path' is the path to your PHP class for your new custom field


Again, the easiest way is to checkout our example [custom form field class](https://github.com/AleksandarPredic/WordPress-Widget-Builder/blob/master/predic-widget/examples/custom-admin-form-field.php)

#### Example for adding filter for custom_textarea custom field:

```php
/**
 * Add custom field via filter
 * 
 * @param array $php_classes List of field_type => array( 'class' => 'PHP_Class_Name', 'path' => 'class_filepath' ), to use to render field html
 * @return array List of field_type_id => array( 'class' => 'PHP_Class_Name', 'path' => 'class_filepath' )
 */
function add_custom_form_field( $fields_classes ) {

	/**
	 * custom_textarea is your type when adding fields in configuration array
	 */
	$fields_classes['custom_textarea'] = array(
		'class' => 'Custom_Textarea_Form_Field',
		'path' => dirname( __FILE__ ) . '/custom-admin-form-field.php'
	);
	
	/**
	 * This is example of how you would add your custom field to 
	 * form_fields configuration array
	 * 
	'form_fields' => array(

		'custom_field_name' => array(
			'type' => 'custom_textarea',
			'label' => esc_html__( 'Label name:', 'textdomain' ),
			'placeholder' => esc_html__( 'Placeholder text', 'textdomain' ),
			'default' => esc_html__( 'Default text', 'textdomain' )
		)

	)
	 */
	
	return $fields_classes;
	
}
add_filter( 'predic_widget_fields_php_classes', 'add_custom_form_field' );
```

