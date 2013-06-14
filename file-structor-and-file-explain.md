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