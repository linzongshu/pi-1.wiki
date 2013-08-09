### 区块制作
3. 在`{module name}/src`目录下创建block.php（区块程序）
```
<? php
    namespace Module\{module Name};
    class Block
    {
      public static function blocka($options = array(), $module = null) {
          /* options可以通过后台设置，这里获取 */
          $block = array(
              'caption'   => __('Block A'),
              'content'   => "content render by $module",
              'options'   => $options,
          );
          return $block;
      }
      public static function blockb($options = array(), $module = null) {
        ...
      }
    }
```
4. 在`{module name}/template/block`目录下创建block-a.phtml。 
```
//根据这个值，进行html代码的书写。
<?php d($block); ?>
<h3><?php echo $block['content']; ?></h3>
```
5. 将创建好的区块应用到页面上
   * 通过php方法在页面中输出：`echo $this->widget('{block name}')`
   * 通过dress up拖拽到指定页面中去。

### carousel widget定制
widget模块提供了三种carousel用于图片显示，如果这三个都不满足需求，可按如下步骤定制：

1. 创建`widget/template/block/__carousel-test.phtml`，注意文件的命名：必须以`__carousel`开头。
<pre>
//d($block)
</pre>

1. 在`widget/asset`创建相应的静态文件代码。