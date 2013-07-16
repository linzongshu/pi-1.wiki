1. 创建主题文件夹`twelve`文件
```
cd usr/theme
mkdir twelve     //创建twelve文件
vi config.php    //创建config.php配置文件
<?php
return array(
    'version'       => '0.0.1',
    'type'          => 'front',
    'title'         => 'twelve',
    'author'        => 'author',
    'description'   => '12 columns, making for a 940px wide container',
    'browser'       => 'ie8+ , firefox, chrome'
);
```
1. 进入`Operation->System->Theme->Availables`就能看见需要安装的主题，点击安装，则会提示缺少相应的文件，创建相应的文件,此时就能安装主题了。
```
template/layout-front.phtml 
template/layout-simple.phtml 
template/layout-style.phtml 
template/layout-content.phtml 
template/paginator.phtml 
template/error.phtml 
template/error-404.phtml 
template/error-denied.phtml 
asset/css/style.css
```
1. 编辑style.css
```
/* Base */
/* Layout */
.container {
}

.pi-main {
}

.pi-side {
}

.span1 {
}
/* Header */
.pi-header {
}

.pi-header-user {
}
/* Navigation */
.pi-nav {
}

.pi-menu {
}
/* Block zones */
.pi-zone-1 {
}
/* Block */
.pi-block {
}
/* Footer */
.pi-footer {
}
/* Component:  To be determined */      
.list {
}
.list-large {
}
.gutter {
}
.gutter-small {
}
```

