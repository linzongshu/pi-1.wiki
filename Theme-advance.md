### 主题继承
主题继承的目的就是实现多主题共存下，模板的继承。相应的配置在`{theme name}/config.php`的`parent`属性，如果不填，默认继承`default`主题。如果为空的话，这个主题就必须包含`template/layout-content.phtml template/paginator.phtml template/error-exception`等等模板，在主题安装的时候能看到相应的提示信息。
比如，创建2个主题a，b。然后设置b主题的`parent`属性为a,b主题的模板除了`layout-front.phtml`就都可以继承a里面相应的模板。主题`config.php`
<pre>
'parent' => 'default' 或者
去掉'parent'属性
</pre>

### 主题覆盖模块开发者模板及 asset 文件