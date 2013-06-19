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
</pre>
 

