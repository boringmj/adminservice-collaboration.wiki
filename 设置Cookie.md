### 设置 Cookie
设置Cookie的方式非常多, 继承了 `base\Controller` 基类的控制器, 允许直接使用 `self::cookie(int|string|array $params,mixed $value=null,bool $enforce=false): mixed` 方法设置\
当 `$params` 传入 `int` 和 `string` 的值时, 则 `$params` 为 Cookie 的名称, 使用 `$value` 为 Cookie 的值\
当 `$params` 传入的 `array` 类型时, 则 `$value` 会被忽略, `array` 的每个元素的值允许为一个值或者一个数组, 如果值为数组, 则其有效的元素仅有 `mixed value` 值、`int expire` 过期时间、`string path` 路径、`string domain` 域名、`bool secure` 是否仅https 和 `bool httponly` 是否仅http\
当 `$enforce` 值为 `true` 时, 设置的值立即可以通过 [请求参数](请求参数) 获取到值
```php
// 设置单个 Cookie 且采用默认设置
$this->cookie('name','value');

// 设置单个 Cookie 且设置具体设置
$this->cookie(array(
    'name'=>array(
        'value'=>'test',
        'expire'=>60 // 设置过期时间
    )
));

// 批量设置 Cookie 且采用默认设置
$this->cookie(array(
    'name'=>'value',
    'name1'=>'value1'
));

// 批量设置 Cookie 且设置具体设置
$this->cookie(array(
    'name'=>array(
        'value',
        'expire'=>60 // 设置过期时间
    ),
    'name1'=>array(
        'value1',
        'expire'=>60 // 设置过期时间
    )
));
```
还可以通过 `AdminService\Request` 的 `\AdminService\Request::cookieParams(int|string|array $params,mixed $value=null,bool $enforce=false): mixed` 方法设置, 方法和上面的方法一致\
除此之外 `AdminService\Request` 还有其他两个方法, 一个用于设置 Cookie, 一个用于获取 Cookie\
设置: `\AdminService\Request::setCookie(int|string|array $params,mixed $value=null,bool $enforce=false): void`
```php
use AdminService\Request;

// 设置 Cookie 并强制同步
Request::setCookie('name','value',true)
// 设置 Cookie 并设置具体设置
Request::setCookie('name1',array(
    'value1',
    'expire'=>60 // 设置过期时间
));
```
上面的所有方法, 最终使用的都是 `AdminService\Cookie` 类实现的 Cookie 设置, `AdminService\Cookie` 继承于 `base\Cookie` 类, 如果感兴趣可以自行前往查看\
您同样可以使用PHP原生的 `setcookie()` 方法来设置 Cookie\
Cookie 是在请求结束后设置,所以只有在下次请求时才会生效, 但如果强制同步, 则允许在本次请求中获取设置的 Cookie\
下面提供了 `AdminService\Cookie` 方法的使用方法和示例\
`\AdminService\Cookie::setByArray(array $data): void`\
`\AdminService\Cookie::set(string $name,mixed $value,?int $expire=null,?string $path=null,?string $domain=null,?bool $secure=null,?bool $httponly=null): void`
```php
use AdminService\Cookie;

// 设置单个 Cookie 且采用默认设置
Cookie::set('name','value');

// 设置单个 Cookie 且设置具体设置
Cookie::set('name','value',60);

// 批量设置 Cookie 且采用默认设置
Cookie::setByArray(array(
    'name'=>'value',
    'name1'=>'value1'
));

// 批量设置 Cookie 且设置具体设置
Cookie::setByArray(array(
    'name'=>array(
        'value',
        'expire'=>60 // 设置过期时间
    ),
    'name1'=>array(
        'value1',
        'expire'=>60 // 设置过期时间
    )
));
```
### 获取 Cookie
继承了 `base\Controller` 基类的控制器, 同样允许直接使用 `self::cookie(int|string|array $params,mixed $value=null,bool $enforce=false): mixed` 方法获取 Cookie\
当 `$params` 传入的值不为 `array` 时, 且 `$value` 传入的值为 `null` 时, 则获取 Cookie 的值
```php
// 获取 Cookie
echo $this->cookie('name');
```
还可以通过 `AdminService\Request` 的 `\AdminService\Request::cookieParams(int|string|array $params,mixed $value=null,bool $enforce=false): mixed` 方法获取, 方法和上面的方法一致\
除此之外 `AdminService\Request` 还有其他两个方法, 一个用于设置 Cookie, 一个用于获取 Cookie\
获取: `\AdminService\Request::getCookie(int|string $params,mixed $default=null): mixed`
```php
// 获取 Cookie
echo Request::getCookie('name','default');
```
当然, 同样允许通过 [请求参数](请求参数) 获取 Cookie,详见 [请求参数](请求参数)
\
\
\
[<返回类型](返回类型) | [设置Header>](设置Header)