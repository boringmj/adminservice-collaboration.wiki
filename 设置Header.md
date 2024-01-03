### 设置Header
设置Header除了php原生的设置方式外,框架提供了`Request::setHeader(string $name,string $value)`用于设置返回头
```php
use AdminService\Request;

Request::setHeader("header","value");
```
他的核心就是调用 `header()` 设置\
除了动态设置以外,还支持预设请求头,您可以参考[返回类型](返回类型)
```php
<?php

namespace AdminService\config;

// request 相关配置
return array(
    'default'=>array(
        'type'=>'html', // 默认返回类型 html, json (default: html) 
        'json'=>array( // json类型返回的默认配置
            'code'=>1, // default: 1
            'msg'=>'success' // default: success
        )
    ),
    'html'=>array(
        'header'=>array( // html类型返回的header头
            'Content-Type'=>'text/html;charset=utf-8'
        )
    ),
    'json'=>array(
        'header'=>array( // json类型返回的header头
            'Content-Type'=>'application/json;charset=utf-8'
        )
    )
);

?>
```
\
\
\
[<设置Cookie](设置Cookie) | [控制器>](控制器)
