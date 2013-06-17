### 文件结构
<pre>
  {theme name}/
  ├── asset/
  │   ├── js/
  │   ├── css/
  │   │    └── style.css           （主题风格样式文件）
  │   ├── image/
  ├── template/
  │   ├── layout-front.phtml       （区块功能，配合后台实现拖拽功能）
  │   ├── layout-simple.phtml      （只有模块内容，没有区块功能）
  │   ├── block.phtml              （区块模板）
  │   ├── error-404.phtml          （404页面）
  │   ├── page-zone.phtml          （页面布局框架页面，给后台dress up使用的模板，指定区域的位置）
  ├── config.php                   （主题配置文件）
  └── locale/                      （翻译文件）
</pre>
**注意：** 主题下面的模板除了`layout-front.phtml`，其余都是可以不要的。

### 文件说明

***
#### page-zone.phtml
<pre>
&lt;table&gt;
    &lt;tr&gt;
        &lt;td&gt;{1}&lt;/td&gt;
        &lt;td&gt;
        &lt;table&gt;
            &lt;tr&gt;
                &lt;td colspan="2"&gt;{2}&lt;/td&gt;
            &lt;/tr&gt;
            &lt;tr&gt;
                &lt;td&gt;{3}&lt;/td&gt;
                &lt;td&gt;{4}&lt;/td&gt;
            &lt;/tr&gt;
            &lt;tr&gt;
                &lt;td colspan="2"&gt;{content}&lt;/td&gt;
            &lt;/tr&gt;
            &lt;tr&gt;
                &lt;td&gt;{5}&lt;/td&gt;
                &lt;td&gt;{6}&lt;/td&gt;
            &lt;/tr&gt;
        &lt;/table&gt;&lt;/td&gt;
        &lt;td&gt;{7}&lt;/td&gt;
    &lt;/tr&gt;
    &lt;tr&gt;
        &lt;td colspan="3"&gt;{8}&lt;/td&gt;
    &lt;/tr&gt;
&lt;/table&gt;
</pre>
* 作用：后台操作 <code>setting --> pages --> dress up </code>， 前台根据它写layout-front模板代码。选择一个front页面进行dress up，程序通过Controller Action找到对应的页面就行页面拖拽。注意：只有前台页面能进行dress up。 
* 原理： 利用table布局，实现一个主题下的layout，后台操作读取这个layout,进行拖拽操作。 
* 标识：{num} 和 {content}分别代表区块区域和模块区域，一个区块区域可放1个或者多个区块或者没有区块。
* 实践：可以调整区域位置和模块区域的位置，修改这个文件后，后台读取这个文件重新生成布局，注意： 一个主题下面的layout-front和page-zone.phtml需要对应上。
根据以上page-zone模板代码，实际产生的后台效果
![page-zone](https://f.cloud.github.com/assets/3860758/661312/07df72ca-d72f-11e2-9ea7-bc1587d29018.jpg)
#### layout-front.phtml
<pre class="prettyprint linenums">
&lt;?php
  &lt;!-- load translate file --&gt; 
  $this->i18nTheme('main');

  &lt;!-- load theme css --&gt;
  $this->css($this->assetTheme('css/style.css'), 'prepend'); 
?&gt;
&lt;!DOCTYPE HTML&gt;
&lt;html lang="&lt;?php echo $locale; ?&gt;"&gt;
&lt;head&gt;
    &lt;!-- Charset --&gt;
    &lt;meta charset="&lt;?php echo $charset; ?&gt;"&gt;
&lt;/head&gt;
&lt;body id="pi-&lt;?php echo Pi::service('module')->current(); ?&gt;" class="&lt;?php echo $locale; ?&gt;"&gt;
  &lt;!-- header --&gt;
  &lt;div class="header"&gt;
  &lt;/div&gt;

  &lt;!-- naviagtion --&gt;
  &lt;div class="container nav"&gt;
    &lt;?php 
      $navigation = $this-&gt;nav('front');
      echo $navigation-&gt;menu(); 
    ?&gt;
  &lt;/div&gt;
  &lt;?php
    /* breadcrumbs */
    $breadcrumbs = $navigation->breadcrumbs()->setSeparator('<span class="divider">&gt;</span>')->render();
    if ($breadcrumbs) {
      echo "&lt;div class='breadcrumb'&gt;$breadcrumbs&lt;/div&gt;";
    } 
  ?&gt;
  &lt;!-- page content --&gt;
  &lt;?php
      $blocks = $this-&gt;blocks();
  ?&gt;
  &lt;div class="container"&gt;
    &lt;div class="row"&gt;
      &lt;?php if (isset($blocks['1'])) {?&gt;
      &lt;div class="pi-zone-1"&gt;
          &lt;?php foreach ($blocks['1'] as $key =&gt; $block) {
              include 'block.phtml';
          } ?&gt;
      &lt;/div&gt;
      &lt;?php } ?&gt;
      &lt;div&gt;
          &lt;?php if(isset($blocks['2'])) { ?&gt;
          &lt;div class="pi-zone-2"&gt;
              &lt;?php foreach ($blocks['2'] as $key =&gt; $block) {
                  include 'block.phtml';
              } ?&gt;
          &lt;/div&gt;
          &lt;?php } ?&gt;
          &lt;?php if(isset($blocks['3'])) { ?&gt;
          &lt;div class="pi-zone-3"&gt;
              &lt;?php foreach ($blocks['3'] as $key =&gt; $block) {
                  include 'block.phtml';
              } ?&gt;
          &lt;/div&gt;
          &lt;?php } ?&gt;
          &lt;?php if (isset($blocks['4'])) { ?&gt;
          &lt;div class="pi-zone-4"&gt;
          &lt;?php foreach ($blocks['4'] as $key =&gt; $block) {
              include 'block.phtml';
          } ?&gt;
          &lt;/div&gt;
          &lt;?php } ?&gt;
      &lt;/div&gt;
    &lt;/div&gt;
  &lt;/div&gt;
  ...

  &lt;!-- footer --&gt;
  &lt;div class="container footer"&gt;
  &lt;/div&gt;
&lt;/body&gt;
&lt;/html&gt;
</pre>
* 组成
  * 顶部
  * 导航
  * 面包屑
  * 页面内容（模块内容 + 区块）
  * 底部
* 程序
  * 顶部一般在一个主题下是写死的，静态html。
  * 导航
     * 代码： <code>$navigation = $this->nav('front') </code>，<code>echo $navigation->menu()</code> 输出一段标准的导航代码
     * 后台操作： <code>operation->system->navigation</code>，导航可维护。
     * 面包屑： 后台控制，前台判断是否输出，有则输出，没有就不输出。
  * 页面内容
     * 模块
         * 后台ControllerAction控制程序<code>$this->view()->setTemplate({name})</code>设定模块前台模板，模块模板文件路径：<code>{module name}/template/front/{controller}-{action}.phtml</code>，如果模块的模板名字是{controller}-{action}.phtml规范的话，则可以不用调用setTemplate这个方法，程序自动去调用指定的模块。 
         * 模块程序通过<code>$this->view()->assign(array('title' => $title))</code>给模板设置值，前台模板就可以调用$title这个变量，调试这个变量使用<code>d($title);</code>。 
         * 模块产生的内容也就是一个页面的主题内容了。
     * 区块
         * 代码： <code>$blocks = $this->blocks();</code>$blocks就是这个页面所有的区块数组。
         * 模板路径： <code>{theme name}/template/block.phtml</code>， 通过循环$blocks，block.phmtl每次引入，区块模板里面的$block变量就能读出当前区块的数据，并渲染内容。 
     * 拖拽 （dress up）
         * 后台： <code>management->page->{module}->dress up</code>
         * 如果没有找到相应的页面的话，可以通过新增页面，输入ControllerAction指定需要拖拽控制的页面。
  * 底部一般写死，静态html，当然如果想动态维护，可以做成静态区块。
#### block.phtml
<pre>
&lt;div id="block-&lt;?php echo $block['name']; ?&gt;" class="block"&gt;
  &lt;div class="block-header"&gt;
    &lt;?php if ($block['subline']) { ?&gt;
    &lt;div class="block-header-subline"&gt;&lt;/div&gt;
    &lt;?php } ?&gt;
    &lt;h4 class="block-header-title"&gt;&lt;?php echo $block['title']; ?&gt;&lt;/h4&gt;
  &lt;div&gt;
  &lt;div class="block-body"&gt;
    &lt;?php echo $block['content']; ?&gt;
  &lt;/div&gt;
&lt;/div&gt;
</pre>
* 组成
   <pre>
                ----------------------------------------------
                |  title                    subline1,subline2 |            --> block header
                ----------------------------------------------
                |                                             |  
                |                                             |
                |                                             |
                |                                             |
                |                 content                     |            --> block body
                |                                             |
                |                                             |
                |                                             |
                -----------------------------------------------
  </pre>
* 代码：区块模板代码，在不同的主题下可以进行定制，可以根据项目需求，实现不同的区块。 
* 多个：一个主题可同时存在多个block模板，如<code>block-noheader.phtml</code>，<code>block-tab.phtml</code>，然后针对不同的区域引用不同的区块模板，以实现样式多样性。
<pre>
&lt;?php if(isset($blocks['2'])) { ?&gt;
&lt;div class="pi-zone-2"&gt;
    &lt;?php foreach ($blocks['2'] as $key =&gt; $block) {
        include 'block.phtml';
    } ?&gt;
&lt;/div&gt;
&lt;?php } ?&gt;
&lt;?php if(isset($blocks['3'])) { ?&gt;
&lt;div class="pi-zone-3"&gt;
    &lt;?php foreach ($blocks['3'] as $key =&gt; $block) {
        include 'block-noheader.phtml';
    } ?&gt;
&lt;/div&gt;
&lt;?php } ?&gt;                  
</pre>
#### paginator.phtml
<pre>
&lt;?php if ($this-&gt;pageCount &lt;= 1) { return; } ?&gt;
&lt;div class="pagination&lt;?php if (!empty($class)) { echo ' ' . $class; } ?&gt;"&gt;
    &lt;ul&gt;
      &lt;!-- First page link --&gt;
      &lt;?php if ($this-&gt;previous) { ?&gt;
      &lt;li&gt;&lt;a href="&lt;?php echo $this-&gt;first-&gt;url; ?&gt;"&gt;&lt;?php _e('First'); ?&gt;&lt;/a&gt;
      &lt;?php } ?&gt;

      &lt;!-- Previous page link --&gt;
      &lt;?php if ($this-&gt;previous) { ?&gt;
      &lt;li&gt;&lt;a href="&lt;?php echo $this-&gt;previous-&gt;url; ?&gt;"&gt;&lt;?php _e('&lt; Previous'); ?&gt;&lt;/a&gt;
      &lt;?php } ?&gt;

      &lt;!-- Numbered page links --&gt;
      &lt;?php foreach ($this-&gt;pagesInRange as $page): ?&gt;
      &lt;li class="&lt;?php echo ($page-&gt;number == $this-&gt;current) ? 'active' : ''; ?&gt;"&gt;
        &lt;a href="&lt;?php echo $page-&gt;url; ?&gt;"&gt;&lt;?php echo $page-&gt;number; ?&gt;&lt;/a&gt;
      &lt;?php endforeach; ?&gt;

      &lt;!-- Next page link --&gt;
      &lt;?php if ($this-&gt;next) { ?&gt;
      &lt;li&gt;&lt;a href="&lt;?php echo $this-&gt;next-&gt;url; ?&gt;"&gt;&lt;?php _e('Next &gt;'); ?&gt;&lt;/a&gt;
      &lt;?php } ?&gt;

      &lt;!-- Last page link --&gt;
      &lt;?php if ($this-&gt;next) { ?&gt;
       &lt;li&gt;&lt;a href="&lt;?php echo $this-&gt;last-&gt;url; ?&gt;"&gt;&lt;?php _e('Last1'); ?&gt;&lt;/a&gt;
      &lt;?php } ?&gt;
    &lt;/ul&gt;
&lt;/div&gt;
</pre>
 引用: <code>$this->paginationControl($paginator, 'sliding', 'paginator.phtml', array('class' => 'pagination-centered'))</code>第四个参数，可以不传，传了的话，就是给模板赋值一个类。 
#### layout-simple.phtml
如果一个页面不需要拖拽功能，或者说没有区块概念，可以直接在后台设置<code>$this->view()->setLayout('layout-simple')</code>
#### error-404.phtml
#### error-denied.phtml
#### error-exception.phtml
提示： 可以通过不同的模式生成不同的模板内容
<pre>
&lt;div&gt; production &lt;/div&gt;
&lt;?php if ('production' == Pi::environment()) return; ?&gt;
&lt;div&gt; development... &lt;/div&gt;
</pre>
#### config.php
<pre>
return array(
    // 版本号
    'version'       => '0.0.0',

    // 当前主题类型， 一般为front,或者admin,或者both
    'type'          => 'front',

    // 主题标题
    'title'         => 'PI Theme',

    // 作者信息
    'author'        => 'Taiwen Jiang',

    //截图, 相对于asset路径，如果没有，使用系统默认的static/image/screenshot.png
    'screenshot'    => 'image/screenshot.png',

    // License or theme images and scripts
    'license'       => 'Creative Common License http://creativecommons.org/licenses/by/3.0/',

    // 描述
    'description'   => 'PI Engine official theme',

    //可有可无，指定当前主题继承哪个主题，实现模板的继承，比如（err-404,err-exception, paginator模板继承）
    //当一个系统下建了多个主题，很有用。默认值为当前主题
    'parent'        => '{theme name}'
);</pre>
#### layout-admin.phtml
一般开发者开发的都是前台主题，如果后台主题想定制，可以增加这个模板，然后在后台设置<code>operation-->theme->admin</code>
#### asset/css/style.css<small>(必须有)</small>
每个主题必须有个样式文件，控制一个主题下的风格。标准代码风格样式如下：
<pre>
/* base */
.body {
  
}
...

/* common */
.list {
  
}
...

/* layout */
.span1 {
  
}
...

/* header */
.header {
  
}
...

/* navigation */
.nav {
  
}
...

/* zone */
.pi-zone-1 {
  
}
...

/* block */
.block {
  
}
...

/* footer */
.footer {
  
}
...
</pre>    