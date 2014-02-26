## 注意
 * 规范参考[Google HTML/CSS Style Guide](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml)

## 规则
 1. 使用html5文档声明
```
<!DOCTYPE html>
```
 2. 代码间隔(2个空格)，很多编辑器能把tab_size设置为2个空格，如*sublime_text*
```
{
  'tab_size': 4,
  'translate_tabs_to_spaces': true
}
```
 3. 省略闭合标签（可选） [HTML5 specification](http://www.whatwg.org/specs/web-apps/current-work/multipage/syntax.html#syntax-tag-omission)指出了哪些标签可以省略。
```
<p>content
<div>
</div>
<ol>
  <li>item1
  <li>item2
</ol>
<table>
  <thead>
  <tbody>
    <tr>
      <td>
      <td>
</table>
...
```
4. 大小写(元素的标签和属性名必须小写, 属性值必须加双引号;)
```
<a href="/">Home</a>
```
5. 对于样式和脚本标签省略掉type属性
```
<link href="" rel="stylesheet">

<script></script>
```