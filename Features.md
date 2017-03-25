# Features

* The Widget Bulder is fully-based on the [WordPress Widget API](https://codex.wordpress.org/Widgets_API).
* Widget admin is automatically created from [configuration array](Usage).
* Frontend rendering function receive two additional params: $form_fields and $widget_id. 

    * **$form_fields** is used to pass admin form fields configuration array so you can set default same default values for vars as it the admin form. Example: If default select form field value is set for admin form, the same value can be retreived to be default value on frontend if somehow variable is not set or any other case. It will be easier to explain through examples.

    * **$widget_id** is used to pass widget instance id so it can be used as unique id to apply custom css only for that widget instance.

* You can use function or class method to handle frontend output.