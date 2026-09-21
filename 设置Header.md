### 读取请求头
```php
$this->request->header('accept');    // 单个(键名大小写不敏感)
$this->request->header();            // 全部(键名统一为小写)
$this->request->header('accept','默认值');
```
### 下发响应头
控制器继承了 `base\Controller` 时可直接使用便捷方法:
```php
$this->header('X-Token','abc');
```
也可以直接经响应对象操作(读写合一, 不传值即读取):
```php
$response=App::get(\base\Response::class);

$response->header('X-Token','abc');           // 设置
$response->header('X-Token');                 // 读取, 未设置返回空串
$response->headers(array('A'=>'1','B'=>'2')); // 批量设置
```
### 按返回类型预置 Header
渲染时会合并该返回类型登记的 Header, 配置在 `AdminService/config/response.php` 的 `response.default.type.<类型>.headers`:
```php
'application/json'=>array(
    'class'=>Json::class,
    'flag'=>JSON_UNESCAPED_UNICODE,
    'headers'=>array(
        'Content-Type'=>'application/json; charset=utf-8'
    )
),
```
也可以在控制器内动态指定内容类型(详见 [返回类型](返回类型)):
```php
$this->type('application/json');
```
\
\
\
[<设置Cookie](设置Cookie) | [控制器>](控制器)
