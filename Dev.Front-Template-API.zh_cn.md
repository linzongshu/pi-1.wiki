### 模板中常用到的视图API
1. `asset load`
1. `blocks`
1. `config`
1. `d`
1. `escape`
1. `form`
1. `headTitle`
1. `headMeta`
1. `i18nTheme`
1. `i18nModule`
1. `nav`
1. `paginationControl`
1. `template`
1. `templateComponent`
1. `url`
1. `widget`

提醒：源码文件夹在`lib/pi/View/Helper/`

### asset
<pre>
$this->assetModule('css/front.css')    //返回当前模块下的静态文件路径
$this->assetTheme('css/style.css')     //返回当前主题下的静态文件路径
$this->assetModule('css/front.css', 'system')  //返回’system‘模块下的静态文件路径
$this->css($this->assetModule('css/front.css'))   //加载css
$this->css($this->assetModule('css/front.css'), 'append'); //默认append模式
$this->css($this->assetTheme('css/style.css'), 'prepend');  //引入到前面
$this->css(array());                    //同时引入多个
$this->js()  //与css同理

&lt;!-- 框架引用 --&gt;
$this->jQuery();    //引入jQuery
$this->jQuery('extension/fileupload.js');   //引入jQuery  fileupload.js

$this->Backbone();  //引入 underscore.js backbone.js

$this->bootstrap('css/font-awesome.css');  //加载bootstrap.min.css font-awesome.css
$this->bootstrap(array(
));
$this->bootstrap(array(
), false);   //不加载bootstrap.min.css

&lt;!-- 页面底部引入js文件 --&gt;
$this->footScript()->appendFile('file1.js')->appendFile('file2.js');

&lt;!-- 区块脚本 --&gt;
&lt;?php $this-&gt;footScript()-&gt;captureStart(); ?&gt;
alert('多次引用，但是我只会被加载一次');
&lt;?php $this-&gt;footScript()-&gt;captureTo('multiple'); ?&gt;

&lt;!-- 页面底部脚本 --&gt;
$script = "$(function() {
	$('#da-slider').cslider({
		autoplay	: true,
	});
});";
$this->footScript()->appendScript($script);

&lt;!-- ie条件引用 --&gt;
$this->css(array(
    $this->assetTheme('css/style.css'),
    $this->assetTheme('css/ie6.css') => array(
        'conditional'   => 'IE 6',  // lt IE 8
    ),
));
</pre>

### blocks
读出一个页面8个区域的所有区块。一般出现在`{theme name}/template/layout-front.phtml`。然后引入到页面中去。
<pre>
$blocks = $this->blocks();  // d($blocks);
</pre>
### Pi::config()
这个方法能能操作`var/config`目录下的文件.
#### 参数
 **name**

&nbsp;&nbsp;&nbsp;&nbsp;配置名称。

 **domain**

&nbsp;&nbsp;&nbsp;&nbsp;配置位置，默认值，`general`。
#### 返回值
根据名字返回的数据就是`config`表里`category => general`，`module => system`，如果没有传参数`name`,则返回`Pi\Application\Config`处理器，帮助你操作配置数据。

1. 返回`var/config/engine.php`里面的数据
2. 返回`config`里面的数据
<pre>
Pi::config('theme')
Pi::config('environment')
Pi::config('charset')
Pi::config('keywords', 'meta')
....
</pre>

### d
在页面footer处有个debug,点开就能看见调试的变量
<pre>
d($var);
</pre>
### escape
过滤html代码
<pre>
$this->escape($value);
</pre>

### form
```
<?php 
    $form->setAttribute('class', 'form-horizontal');
    $form->setAttributes(array(
    ));

    $element = $form->get('username'); 
    $element->getMessages();    //获取表单元素错误信息
    $element->getOption('label');  //获取label
    $this->formElement($element)； //输出元素
    $this->formElementErrors($element) //输出元素错误信息
?>
```
```
//输出一个bootstrap样式的表单元素
<?php
    $form->setAttribute('class', 'form-horizontal');
    echo $this->form()->openTag($form);
    $this->FormElementErrors()->setMessageOpenFormat('<span class="help-inline">')->setMessageCloseString('</span>');
?>

<?php
    $element = $form->get('username');  //输出一个bootstrap样式的表单元素
    echo sprintf('<div class="control-group%s"><label class="control-label">%s</label><div class="controls">%s%s</div></div>',
    $element->getMessages() ? ' error' : '',
    $element->getOption('label'),
    $this->formElement($element),
    $this->formElementErrors($element));
?>

```

### headTitle
设置页面title
<pre>
$this->headTitle('Zend Framework'); //default append
$this->headTitle('Zend Framework', 'set');
$this->headTitle('Zend Framework', 'prepend');
</pre>

### headMeta
设置页面meta标签信息
<pre>
$this->headMeta()->appendName('{name}', '{content}');
</pre>

### i18nTheme
加载主题翻译文件

1. 创建{theme name}/locale/{language}/{file name}.csv
1. 模板中需要翻译的变量都使用<code>&lt;?php _e({value}); ?&gt;</code>
1. 加载翻译文件的代码，一般放在模板的顶部

<pre>
I18nTheme(string $domain, string $theme = null, string $locale = null)
$this->i18nTheme('main');
$this->i18nTheme('main', 'default');
$this->i18nTheme('main', null, 'en');
</pre>

#### 系统翻译 （以中文为例）
1. `usr/locale`下面创建`zh-CN`，就能在`SEETING->system->Configurations`看到语言选择，选择zh-CN。
1. 创建`zh-CN/main.csv`
<pre>
Edit,编辑
</pre>
清楚系统缓存后，进入后台首页，就能看见`edit`被翻译成'编辑'了。
1. 模块翻译，结构如下
<pre>
{module name}/locale/zh-CN/main.csv
</pre>

### navigation
`navigation`加载指定的导航
参数：`name`，`options`。name可以是'front',或者是表`core_navigation_node`里面的名字。options设置导航缓存。
<pre>
$this->navigation('front')->render();
$this->navigation('{module name}-front')->render();
$this->navigation('front')->render(array('cache_ttl' => 86400, 'cache_level' => none, 'cache_id'    =>'nav_system'));
</pre>
注意：`core_navigation_node`里面的数据的增加是在模块的`config/navigation.php`文件里。

### nav
<pre>
$navigation = $this->nav('front');
$navigation = $this->nav('front', array('cache_ttl' => null, 'cache_level' => 'role'))
</pre>
这个类来加载全局导航，它会从`core_config`表读取数据，通过调用`navigation`来输出导航。用户可以通过后台定制自己想要的导航，`operation->system->navigations`，然后设置全局默认的导航。

### paginationControl
<pre>
echo $this->paginationControl($paginator, 'Sliding', 'paginator');
echo $this->paginationControl($paginator, 'Sliding', 'paginator', array('class'=> '{classname}'));
</pre>
第四个参数是个分页模板赋值一个类，可以去掉。具体程序是如何分页，请看[pagination](https://github.com/pi-engine/pi/wiki/Dev.Module-Pagination)。

### template
找一个模板的位置，然后include在页面里面。
<pre>
echo $this->template('{module name}:admin/{template name}');
$block = $this->template('block');
</pre>

### templateComponent
调用`system`模块里面的组件
<pre>
include $this->templateComponent('form');
</pre>

### url
生成url

Object url(string $name = null, array $params = array(), array $options = array(), boolean $reuseMatchedParams = false)<br>
**name**<br>
路由名字，`default `for front-end, `admin ` for admin-end, `home ` for homepage and `feed` for feed section
<pre>
$this->url('default', array('module' => 'demo', 'controller' => 'test'));
$this->url('', array('module' => 'demo', 'controller' => 'index', 'action' => 'index'));
$this->url('admin', array('controller' => 'index', 'action' => 'index'));
</pre>

### widget
输出已有的区块,区块表在`core_block`中
<pre>
$this->widget('{block name}')
</pre>