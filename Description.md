The **WordPress Widget Builder** serves as a framework to quickly build your WordPress widgets.

You can make configuration array of desired widget name, description, fields... and the framework will create widget admin part for you. Leaving you to worry only about widget frontend output. 

In addition the framework will pass two additional parameters to your function or method that handles frontend output: **$form_fields** and **$widget_id**. See more details about them on [features page](Features).

Minimum required WordPress version is 4.0.0

**Example of automatically built admin widget form**

![Example widget admin form](https://raw.githubusercontent.com/AleksandarPredic/WordPress-Widget-Builder/master/predic-widget/examples/example-widget-admin.jpg)