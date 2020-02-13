# 序列化 serialization 
### serialize() ---> 函数用于序列化对象或数组，并返回一个字符串。
```php
<?php
$sites = array('t1', 'tt2', 'ttt3');
$serialized_data = serialize($sites);
echo  $serialized_data;
?>
``` 
output
```latex
a:3:{i:0;s:2:"t1";i:1;s:3:"tt2";i:2;s:4:"ttt3";}
```

* a：表示整体的数据类型，这里是array；

* a:4中的4：表示数组元素的个数；

* i：表示int，整型；

* 0：表示数组元素的下标；

* s：表示string，即数组值的类型；

* s:3中3：表示数组值的长度。