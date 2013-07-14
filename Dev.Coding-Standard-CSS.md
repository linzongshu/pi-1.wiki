# Top CSS/HTML Standards
* All Pi Engine specific CSS class/ID names must be prefixed with ```pi-```
* All module specific CSS class/ID names are highly suggested to be prefixed with module identifier, for instance ```article-```
* All CSS class/ID names for JavaScript are highly suggested to be prefixed with ```pi-js-``` or ```<module>-js-```

# Note
* Refer to [Google HTML/CSS Coding Standard](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml) for details. 
* Refer to [more strict practices](http://specialmoves.github.io/coding-standards-front-end/) suggested by [@krisxoofoo](https://github.com/krisxoofoo).


## Selected Rules
* Omit the protocol from embedded resources: `background: url(//www.google.com/images/example);` [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Protocol#Protocol)
* Remove trailing white spaces. [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Trailing_Whitespace#Trailing_Whitespace)
* Use functional or generic names, not presentational: `#login {}`, `.video{}`, not `.button-green {}`, not `clear {}`. [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=ID_and_Class_Naming#ID_and_Class_Naming) 
* Use ID/class names that are as short as possible but as long as necessary: `#nav {}`, `.author {}`, not `#navigation`, not `.atr {}`. [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=ID_and_Class_Name_Style#ID_and_Class_Name_Style)
* Avoid unnecessary ancestor selectors: `.error {}`, not `div.error {}` [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Type_Selectors#Type_Selectors)
* Omit unit specification after “0” values: `padding: 0;`. [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=0_and_Units#0_and_Units)
* Use namespace with Pi generic CSS and application-specific prefix: `pi-header {}`, `.article-body {}` [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Prefixes#Prefixes)
* Separate ID/class name words by a hyphen: `.demo-image {}` [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=ID_and_Class_Name_Delimiters#ID_and_Class_Name_Delimiters)
* Alphabetize declarations. [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Declaration_Order#Declaration_Order)
* Use a semicolon after every declaration. [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Declaration_Stops#Declaration_Stops)
* Separate selectors and declarations by new lines, use a space between the last selector and the declaration block. [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Property_Name_Stops#Property_Name_Stops) [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Declaration_Block_Separation#Declaration_Block_Separation)
```
h1,
h2,
h3 {
    font-weight: normal;
    line-height: 1.2;
}
```
* Always put a blank line (two line breaks) between rules. [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Rule_Separation#Rule_Separation)
* Use single ('') rather than double ("") quotation marks for attribute/property values. Do not use quotation marks in url(). [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=CSS_Quotation_Marks#CSS_Quotation_Marks)
* Group style sheet sections together by using comments. Separate sections with new lines. [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Section_Comments#Section_Comments)
* Abandoned: _Indent by 2 spaces at a time._ [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Indentation#Indentation) -> [?](https://github.com/pi-engine/pi/wiki/Dev.Coding-Standard-CSS#amended-rules)
* Abandoned: _Always use a single space between property and value._ [?](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml?showone=Property_Name_Stops#Property_Name_Stops) -> [?](https://github.com/pi-engine/pi/wiki/Dev.Coding-Standard-CSS#amended-rules)

## Amended Rules
* Use tabs for indentation: length of **4 spaces.** [?](https://github.com/pi-engine/pi/wiki/Dev.Coding-Standard-PHP) | [?](http://specialmoves.github.io/coding-standards-front-end/)
* Prefix property value with tabbed spaces (at least one space) in a block:
```
.download {
    -webkit-transition: all 700ms ease;
    -moz-transition:    all 700ms ease;
    -ms-transition:     all 700ms ease;
    o-transition:       all 700ms ease;
    transition:         all 700ms ease;
}
```
* Non-ASCII characters are forbidden, use encoded characters: `font-family: '\5FAE\8F6F\96C5\9ED1', 'Microsoft Yahei';`, not `font-family: '微软雅黑', 'Microsoft Yahei';`


# Pi specific rules
* Framework
* Module
* ...

***
* Following text is solely for Chinese explanation and might be incomplete or inappropriate.

### 编码规范 
1. 从内嵌资源中删掉协议
<pre>
.example {
&nbsp;&nbsp;background: url(//www.google.com/images/example);
}
</pre>
2. tab设定为2个空格
<pre>
.example {
&nbsp;&nbsp;color: blue;
}
</pre>
3. 全部使用小写
<pre>
color: #e5e5e5;
</pre>
4. 文件编码使用UTF-8 (no BOM). 
5. 0后面不能带单位
<pre>
margin: 0;
</pre>
6. 每一个声明后面都要加`;`
<pre>
.test {
&nbsp;&nbsp;display: block;
&nbsp;&nbsp;height: 100px;
}
</pre>
7. 属性和值之间要有1个空格
<pre>
color: #333;
</pre>
8. 声明单个区块：最后一个选择器与`{`之间有一个空格。
<pre>
.block&nbsp;{
&nbsp;&nbsp;margin-bottom: 10px;
}
</pre>
9. 声明多个
<pre>
h1,
h2,
h3 {
&nbsp;&nbsp;font-weight: normal;
&nbsp;&nbsp;line-height: 1.2;
}
</pre>
10. 颜色要简写
<pre>
.black {
&nbsp;&nbsp;color: #000;
}
</pre>
11. 层级使用`-`
<pre>
.block {
}<br>
.block-header {
}
</pre>
12. 每个规则都另起一行
<pre>
html {
&nbsp;&nbsp;background: #fff;
}<br>
body {
&nbsp;&nbsp;margin: auto;
&nbsp;&nbsp;width: 50%;
}
</pre>
13. 中文特殊字体,通过英文、unicode 这种形式来表达中文字体，禁止出现中文！
<pre>
font-family: '\5FAE\8F6F\96C5\9ED1', 'Microsoft Yahei';
</pre>
unicode计算方法：使用chrome或firefox调试插件，直接在console控制台中输入  escape('宋体')，可返回一串字符串："%u5B8B%u4F53" 将其改写为 “\5B8B\4F53″ ，这就是宋体的 Unicode 编码 啦。

### css 命名规范
1. 通用命名规范
   * 所有基于脚本的选择器都使用`{module name}-js-`为前缀。(css文件中不能出现这个前缀的类名)
     <pre>
.system-js-add         //add action 
.system-js-delete      //delete action
.system-js-update      //update action
.system-js-search      //search action 
.system-js-cancel      //cancel btn
.system-js-save        //save btn
.system-js-edit        //edit btn
.system-js-submit      //submit btn
</pre>

2. **主题**<br>
<pre>
/* Base */
body { 
}<br>
h1,
h2 {
}<br>
p {
}
....
/* Common */
.list {
}
...
/* Layout */
.span1 {
}
...
/* Header */
.header {
}<br>
.user-link {
}
...
/* Navigation */
.nav {
}
...
/* Zone */
.pi-zone-1 {
}<br>
.pi-zone-2 {
}
...
/* Block */
.block {
}
...
/* Footer */
.footer {
}
...
/* Article module custom */<br>
/* Widget module custom */
...
</pre>
说明：
  1. 一个主题一般就包括以上部分，将相应部分的css写在相应的部分。
  1. 对于主题定制模块的样式也可以写在`{theme name}/module/asset/css/`文件夹下。
  1. Base主要包含一些html标签重置样式。
  1. Common样式主要包含列表，按钮，表单，提示信息等样式。

3. **模块**<br>
<pre>
/* Common */;
.article-mb {
&nbsp;&nbsp;margin-bottom: 5px;
}<br>
.article-mb-large {
&nbsp;&nbsp;margin-bottom: 10px;
}<br>
.article-hr {
&nbsp;&nbsp;height: 0;
&nbsp;&nbsp;border-top: 1px dashed #d5d5d5;
}
...
/* List page */;
.article-list-item {
}<br>
.article-list-title {
}<br>
.article-list-posttime { 
}
...
/* Detail page */;
.article-detail-title {
}<br>
.article-detail-p {
}
... 
/* Classify page */
.article-classify-item {
}<br>
.article-classify-posttime {
}
/* Search page */
.article-search-item {
}<br>
.article-search-title {
}<br>
.article-search-time {
}
//以上命名规范参照这个形式
.{module name}-{page name}-{what} {
}
</pre>
说明：
  1. 模块的css主要包括通用的css，页面级的css。
  1. 模块的css命名都以`{module name}`为前缀。
  1. 对于模块的区块的样式尽量通过主题的通用样式去实现，如果区块较复杂，可通过主题去定制模块区块的样式。

### 文件划分及命名规范
1. **主题**<br>
主题的css一般就一个文件`style.css`，如果需要定制后台主题，则需再添加一个`admin.css`文件。
2. **模块**<br>
开发模块的时候分为前后台，前台的样式文件名字取为`front.css`，后台一般使用bootstrap就能完成任务，如果需要定制样式，取名叫
`admin.css`