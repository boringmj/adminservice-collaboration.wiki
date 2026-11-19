# 读取请求 Cookie

请求侧统一经请求对象读取:

```php
$this->request->cookie('name');   // 单个
$this->request->cookie();         // 全部
$this->request->cookie('name','默认值');
// 与其他输入区合并取值(属性优先, 其次按 param.order, 默认 CGP)
$this->param('name');
```

如需在本次请求内改写 Cookie 容器(主要供中间件使用, 不落盘): `$this->request->setCookie(string|array $params,string $value='')`\
请求侧的 Cookie 也会被 [请求参数](请求参数) 的合并取值检索到

## 下发 Cookie(响应侧)

属性使用 `base\CookieOptions` 值对象, 字符串值表示只设置值:

```php
use base\CookieOptions;

// 只设值
$this->cookie('name','value');

// 带属性; expires 是绝对 Unix 时间戳, 0 表示会话 Cookie
$this->cookie('name',new CookieOptions(
    'value',
    expires: time()+3600,
    path: '/',
    secure: true
));

// 批量: 标量、CookieOptions 或选项数组
$this->cookie(array(
    'name'=>'value',
    'token'=>new CookieOptions('abc',samesite:'Strict'),
    'legacy'=>array('value'=>'test','expire'=>60,'httponly'=>true)
));
```

直接经响应对象操作(读写合一, 不传值即读取):

```php
$response=App::get(\base\Response::class);

$response->cookie('name',new CookieOptions('value',expires:time()+3600)); // 下发
$response->cookie('name');                                              // 读取待下发值
$response->cookies(array(...));                                         // 批量下发
```

删除 Cookie:

```php
$response=App::get(\base\Response::class);
$response->cookie('name',new CookieOptions('',1)); // 过期时间设为过去
```

Cookie 的默认属性来自 `AdminService/config/cookie.php`(`prefix` / `expire` / `path` / `domain` / `secure` / `httponly` / `samesite`)\
默认 `httponly=true`、`samesite='Lax'`、`secure=false`; 生产环境应把 `secure` 设为 `true`(仅 HTTPS 下发)。`samesite` 只接受 `Lax` / `Strict` / `None`, 空串表示不设置; `None` 必须配合 `secure=true`, 否则抛异常\
`CookieOptions` 中为 `null` 的属性使用配置默认值; `expires` 为 `null` 时使用 `cookie.expire` 相对秒数\
`expires` / `expire` 只接受整数与整数字符串(负数时间戳合法, 用于过期删除), 其他值抛 `InvalidArgumentException`(`Cookie` 下发路径包装为异常 100405), 不再静默转 0 变成会话 Cookie\
下发发生在响应发送阶段(`sendHeaders()`), 因此本次请求内读请求 Cookie 取不到刚下发的值 —— 与浏览器行为一致

## 底层实现

最终由请求级 `AdminService\Cookie` 实例(继承 `base\Cookie`)调用 PHP 原生 `setcookie()`:

- `set(string $name,CookieOptions|string $value): void`
- `delete(string $name,?CookieOptions $options=null): void`
- `setAll(array $cookies): void`
- `build(string $name,CookieOptions|string $value): array`：只按配置构建待下发的 Cookie 描述，不调用 `setcookie()`；`Response::export()` 与非 SAPI 入口使用
- `buildAll(array $cookies): array`

Cookie 实例由 `Response` 注入并在发送阶段调用；不再提供静态 `Cookie::set()`。需要直接使用实例时：

```php
$cookie=App::get(\base\Cookie::class);
$cookie->set('name','value');
$cookie->setAll(array('name'=>'value'));
$cookie->delete('name');
```

一般无需直接使用; 也可以直接用原生 `setcookie()`
\
\
\
[<返回类型](返回类型) | [设置Header>](设置Header)
