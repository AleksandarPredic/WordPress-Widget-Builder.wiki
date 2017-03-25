## 1. predic_defined_widgets_array filter

This filter is used to **add widget configuration array via filter predic_defined_widgets_array**. You can add widget via predic_widget() or filter predic_defined_widgets_array, it will have the same result.

Other function of this filter is to **edit widgets configuration arrays**.

#### Example

```php
/**
 * Add widget via filter predic_defined_widgets_array
 * 
 * @param $this->widgets Configuration arrays to create widgets from
 */
function add_widget_via_filter( $widgets ) {
	
	$config = array(
		'base_id' => 'example_widget',
		'name' => esc_html__('+ Example widget', 'textdomain'),
		'callback' => 'callback_function',
		'widget_ops' => array(
			'classname' => 'example-widget-css-class',
			'description' => esc_html__( 'Example widget description', 'textdomain' ),
			'customize_selective_refresh' => false,
		),
		/**
		 * Field arguments
		 * @see field reference for supported field types
		 */
		'form_fields' => array(

			'title' => array(
				'type' => 'text', 
				'label' => esc_html__( 'Title:', 'textdomain' ),
			),

			'text_field_name' => array(
				'type' => 'text', 
				'label' => esc_html__( 'Label name:', 'textdomain' ),
			)

		)

	);
	
	array_push( $widgets, $config );
	
	return $widgets;
	
}
add_filter( 'predic_defined_widgets_array', 'add_widget_via_filter' );
```

## 2. predic_widget_fields_php_classes filter

This filter is used to add your own custom field to supported fields in widget builder. That way you can extend widget builder and use custom fields to build widget admin forms.

For more details see [this link](https://github.com/AleksandarPredic/WordPress-Widget-Builder/wiki/Add-custom-admin-form-field#example-for-adding-filter-for-custom_textarea-custom-field)