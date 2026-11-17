# 会话服务

会话是**独立服务**(契约 `base\AbstractSession`), 由框架在请求初始化时注册到容器, 与请求对象分离:

```php
$session=App::get(\base\AbstractSession::class);

$session->set('name','value');
$session->set(array('a'=>'1','b'=>'2'),'');
$session->get('name','默认值');
$session->delete('name');
$session->clear();
$session->getId();
```

## 驱动

| 驱动 | 说明 |
| --- | --- |
| `AdminService\ArraySession` | **默认**: 内存驱动, 不落盘也不下发会话Cookie, 请求结束即消失 |
| `AdminService\NativeSession` | PHP 原生会话(`$_SESSION`), 开启时会下发会话Cookie |

选型与开启方式在 `AdminService/config/session.php`:

```php
return array(
    'class'=>NativeSession::class, // 会话驱动(实现 base\AbstractSession)
    'start'=>true                  // 是否在请求初始化时开启
);
```

- 默认 `ArraySession` + `start=false`: 零配置下**不会**产生会话Cookie, 适合无状态 API
- 使用原生会话请把 `class` 改为 `NativeSession` 并把 `start` 打开, 否则不会下发会话Cookie
- `NativeSession` 未开启就读写会**抛出异常**(而非静默丢失); 需要"有会话接口但不持久化"时请用 `ArraySession`
- `NativeSession::setId()` 只能在会话激活前调用; 激活后修改会抛异常, 避免对象属性与原生 `session_id()` 分叉
- `NativeSession::init()` 在启动会话前设置 `session.use_strict_mode=1`、`session.use_only_cookies=1`、`session.cookie_httponly=1`、`session.cookie_samesite=Lax`; HTTPS 下的 `session.cookie_secure` 仍由部署的 php.ini 决定。显式调用过 `setId()` 时不启用严格模式, 由调用方负责该 ID 的可信性
- 登录等需要轮换会话 ID 的场景调用 `regenerate(bool $delete_old_session=false): bool`; 会话未开启或响应头已发送时抛异常。`ArraySession` 与自定义驱动的默认实现返回 `false`
- 请求结束时 `Application::endRequest()` 会调用 `close()`: `NativeSession` 执行 `session_write_close()` 释放写锁; `ArraySession` 和自定义驱动的默认 `close()` 为无操作, 需要释放资源时可覆盖

## 按路由开启

不想全局开启时, 可以写一个**请求中间件**在需要时开启(主流做法):

```php
class StartSession extends \base\Middleware {
    public function handle(Request $request,callable $next): void {
        App::get(\base\AbstractSession::class)->init();
        $next();
    }
}
```

把它配置到 `middlewares.request`, 或在分组/路由上挂载, 即可只让部分路由开启会话

## 自定义驱动

实现 `base\AbstractSession`(`init` / `getId` / `set` / `get` / `delete` / `clear` / `destroy`)并在 `session.class` 中登记即可(如 Redis 驱动)
\
\
\
[<设置Header](设置Header) | [数据库>](数据库)
