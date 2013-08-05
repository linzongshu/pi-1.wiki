### adminNav
加载后台管理界面的导航
```
$module = Pi::service('module')->current();  // 先取到当前后台管理界面处在哪个模块下
$this->adminNav($module)->modes();           // 加载顶部的管理模式导航
$this->adminNav($module)->side();            // 加载侧边栏的模块导航
$this->adminNav($module)->top();             // 加载模块主内容的导航
```

### assemble
生成页面元素，在主题模版页中使用 （第二个参数用于指定生成的html标签缩进多少个空格）
```
<!DOCTYPE HTML>
<html>
<head>
    <meta charset="<?php echo $charset; ?>">
    <?php echo $this->assemble('headTitle', 4); ?>
    <?php echo $this->assemble('headMeta', 4); ?>
    <?php echo $this->assemble('headLink', 4); ?>
    <?php echo $this->assemble('headStyle', 4); ?>
    <?php echo $this->assemble('headScript', 4); ?>    
</head>
<body>
    <?php echo $this->assemble('footScript', 4); ?>
</body>
</html>
```
### asset

### assetCanonize

### assetLocale

### assetModule

### assetTheme

### backbone

### basePath

### block

### blocks

### bootstrap

### breadcrumbs

### css

### escape

### facebook

### footScript

### ga

### headLink

### headMeta

### headScript

### headStyle

### headTitle

### i18n

### i18nModule

### i18nTheme

### jQuery

### js

### menu

### nav

### navMenu

### navigation

### paginationControl

### plusone

### sitemap

### template

### templateComponent

### templateModule

### templateTheme

### twitter

### url

### widget