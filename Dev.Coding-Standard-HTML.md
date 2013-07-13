# Note
* Refer to [Google HTML/CSS Coding Standard](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml) for details. 
* Following text is solely for Chinese explanation and might be incomplete or inappropriate.

## HTML5
## XHTML
## HTML4


***

1. 文档声明
<pre>
 &lt;!DOCTYPE HTML&gt;
</pre>
1. tabsize 2个空格
<pre>
&lt;ul&gt;
&nbsp;&nbsp;&lt;li&gt;Fantastic
&nbsp;&nbsp;&lt;li&gt;Great
&lt;/ul&gt;
</pre>

1. html标签全部小写

1. 注释：第一个单词首字母大写，冒号后面说明这一区域的主要内容是什么。
<pre>
&lt;!-- Header: sitename, user-link --&gt;
&lt;!-- Navigation  --&gt;
&lt;!-- Footer: sitelink --&gt;
</pre> 

1. 实体参照
<pre>
&lt;   &amp;lt;
&gt;   &amp;gt;
&      &amp;amp;
space  &amp;nbsp;
</pre>

1. 省略部分标签
<pre>
&lt;ul&gt;
&nbsp;&nbsp;&lt;li&gt;
&nbsp;&nbsp;&lt;li&gt;
&lt;/ul&gt;<br>
&lt;dl&gt;
&nbsp;&nbsp;&lt;dd&gt;
&nbsp;&nbsp;&lt;dt&gt;
&nbsp;&nbsp;&lt;dd&gt;
&nbsp;&nbsp;&lt;dt&gt;
&lt;/dl&gt;<br>
&lt;!-- p标签后面如果跟的是address, article, aside, blockquote, dir, div, dl, fieldset, footer, form, h1, h2, h3, h4, h5, h6, header, hgroup, hr, main, menu, nav, ol, p, pre, section, table, or ul，或者是最后一个子元素 --&gt;
&lt;p&gt;
&lt;div&gt;&lt;/div&gt;
&lt;div&gt;
&nbsp;&nbsp;&lt;p&gt;
&lt;/div&gt;<br>
&lt;select&gt;
&nbsp;&nbsp;&lt;option&gt;
&nbsp;&nbsp;&lt;option&gt;
&lt;/select&gt;<br>
&lt;table&gt;
&nbsp;&nbsp;&lt;thead&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;tr&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;th&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;th&gt;
&nbsp;&nbsp;&lt;tbody&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;tr&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;td&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;td&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;tr&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;td&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;td&gt;
&lt;/table&gt;
</pre>

1. 样式和脚本标签去掉`type`属性
<pre>
&lt;link rel="stylesheet" href="//www.google.com/css/maia.css"&gt;
&lt;script src=""&gt;&lt;/script&gt;
&lt;script&gt;
...
&lt;/script&gt;
</pre>

1. 属性值都用双引号
<pre>
&lt;input type="text" class="input-small"&gt;
&lt;img src=""&gt;
</pre>

1. 每一个区块，子元素都换行
<pre>
&lt;ul&gt;
&nbsp;&nbsp;&lt;li&gt;列表1
&nbsp;&nbsp;&lt;li&gt;列表2
&lt;/ul&gt;
</pre>