# AJAX and JSON calls

* All AJAX/JSON calls should return an array as result
```
return array(
    'status'    => 1, // 1 for success, 0 or negative for failure
    'message'   => __('The operation is succeeded.'), // Optional
    'data'      => array(), // Optional
);
```

## Client request

### jQuery
1. **get**
```
 // it will request '/article?page=1&num=10'
 $.get('/article', {
   page: 1,
   num: 10
 }).done(function(res) {
   // res will be string, so you should parse it with function
   res = $.parseJSON(res);
   ...
 });
 $.getJSON('/article', {
   page: 1,
   num: 10
 }).done(function(res) {
    //res will be json object
 }); 
```
1. **post**
```
$.post('/session', {
  username: 'username',
  password: 'password',
  remember: 1
}).done(function(res) {
  if (res.status) {
    //login success
  } else {
   //login fail
  }
});
```
