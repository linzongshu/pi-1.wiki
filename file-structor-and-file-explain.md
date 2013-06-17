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