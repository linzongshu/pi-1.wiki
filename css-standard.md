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
8. 声明一个大的区域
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
11. 多级使用`-`
<pre>
.block {
}
.block-header {
}
</pre>
12. 中文特殊字体,通过英文、unicode 这种形式来表达中文字体，禁止出现中文！
<pre>
font-family: '\5FAE\8F6F\96C5\9ED1', 'Microsoft Yahei';
</pre>
unicode计算方法：使用chrome或firefox调试插件，直接在console控制台中输入  escape('宋体')，可返回一串字符串："%u5B8B%u4F53" 将其改写为 “\5B8B\4F53″ ，这就是宋体的 Unicode 编码 啦。

### css 命名规范
1. **主题**<br>
<pre>
/* base */
.body { 
}
....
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
.user-link {
}
...
/* navigation */
.nav {
}
.nav-
...
/* zone */
.pi-zone-1 {
}
.pi-zone-2 {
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
/* article module custom */
/* widget module custom */
...
</pre>
提醒：一个主题一般就包括以上部分，将相应部分的css写在相应的部分。

2. **模块**<br>
<pre>
/* common */;
.article-mb {
&nbsp;&nbsp;margin-bottom: 5px;
}
.article-mb-large {
&nbsp;&nbsp;margin-bottom: 10px;
}
.article-hr {
&nbsp;&nbsp;height: 0;
&nbsp;&nbsp;border-top: 1px dashed #d5d5d5;
}
...
/* block */;
.article-hottopic {
}
.article-hottopic-p {
}
.article-hottopic-title {
}
/* list page */;
.article-list-item {
}
.article-list-title {
}
.article-list-posttime { 
}
...
/* detail page */;
.article-detail-title {
}
.article-detail-p {
}
... 
/* classify page */
.article-classify-item {
}
.article-classify-posttime {
}
/* search page */
.article-search-item {
}
.article-search-title {
}
.article-search-time {
}
//以上命名规范参照这个形式
.{module name}-{page name}-{what} {
}
.{module name}-{block name}-{what} {
}
</pre>
提醒：模块的css主要包括模块页面级的css，模块通用的css，以及模块的区块的css，请一定按照以上的规则书写css。

### 文件划分及命名规范
1. **主题**<br>
主题的css一般就一个文件`style.css`
2. **模块**<br>
开发模块的时候分为前后台，前台的样式文件名字取为`front.css`，后台一般使用bootstrap就能完成任务，如果需要定制样式，取名叫
`admin.css`
