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

**serialize() 返回字符串，此字符串包含了表示 value 的字节流，可以存储于任何地方**

# 反序列化

```php
<?php
$sites = array('t1', 'tt2', 'ttt3');
$serialized_data = serialize($sites);
#echo  $serialized_data;
$unserialized_data = unserialize($serialized_data);
print_r($unserialized_data);
?>
```

output should be like this
```php
Array
(
    [0] =>  t1
    [1] =>  tt2
    [2] =>  ttt3
)
```
### put into practice
利用
php类可能会包含一些特殊的函数叫**magic**函数，magic函数命名是以符号__开头的，比如 __construct, __destruct, __toString, __sleep, __wakeup等等。这些函数在某些情况下会自动调用，比如__construct当一个对象创建时被调用，__destruct当一个对象销毁时被调用，__toString当一个对象被当作一个字符串使用。
#### 一句话解释，用膜法打败膜法


