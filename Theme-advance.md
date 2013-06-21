### 主题继承
主题继承的目的就是实现多主题共存下，模板的继承。相应的配置在`{theme name}/config.php`的`parent`属性，如果不填或者为空，默认继承`default`主题。
比如，创建2个主题a，b。然后设置b主题的`parent`属性为`a`,