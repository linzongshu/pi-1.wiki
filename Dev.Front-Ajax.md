# AJAX and JSON calls

* All AJAX/JSON calls should return an array as result
```
return array(
    'status'    => 1, // 1 for success, 0 or negative for failure
    'message'   => __('The operation is succeeded.'), // Optional
    'data'      => array(), // Optional
);
```