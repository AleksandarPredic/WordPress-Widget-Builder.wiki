# 3. Installation

## Install as plugin

* Download and install as any other plugin. 
* Navigate to the "Plugins" dashboard page
* Activate plugin

## Integrate into theme

1. Copy predic-widget folder into root path of your theme folder.

2. Define this constants, before including files, for all admin form fields to work.

 ```php
define( 'PREDIC_WIDGET_ROOT_URL', get_template_directory_uri() . '/predic-widget' );
define( 'PREDIC_WIDGET_ROOT_PATH', get_template_directory() . '/predic-widget');
```

3. Include files in your functions.php.

```php
include get_template_directory() . get_template_directory() . '/predic-widget';
```

4. If moving predic-widget folder to another location, please provide different path and url for previous two steps.

5. Enjoy easy widget building :)