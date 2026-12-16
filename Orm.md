# ORM 使用指南

> 更新时间：2026/11/19。

## ORM 简介

ORM 层(`base\Orm\`: `Model` + `ModelQueryBuilder` + `ModelCollection` + `Paginator` + `Relation`/`HasMany`/`HasOne`/`BelongsTo`/`BelongsToMany`)构建在 DBAL 之上, 采用现代风格: **实体(Model)与查询构建器分离**, 静态入口。\
可运行示例: `AdminService/app/demo/controller/OrmDemo.php`, 访问:

```text
http://localhost:8000/demo/ormDemo            // 完整 ORM 示例
http://localhost:8000/demo/ormDemo/relation   // 关系示例(hasMany/belongsTo/belongsToMany/预加载/关系写入/嵌套预加载)
```

底层数据库能力见 [数据库](数据库)。ORM 能力(查询/分页/关系/时间戳/软删除)构建在 DBAL 语义查询对象之上, SQL 由方言/编译器生成——**方言/编译器驱动**(当前实现 MySQL, 换方言/编译器即可运行于其他数据库)。

## 定义模型

```php
use base\Orm\Model;
use base\Orm\HasMany;
use base\Orm\BelongsTo;

class User extends Model {

    protected static string $table='users';     // 数据表名(可省略, 见"规则")
    protected static string $primaryKey='id';   // 主键字段(默认 id)
    protected static bool $softDelete=true;     // 软删除(默认关闭)

    // 批量赋值白名单(create()/fill() 只写这些字段)
    protected array $fillable=['name','age','status'];

    // 关系声明(见"关系"一节)
    public function orders(): HasMany {
        return $this->hasMany(Order::class);
    }
}
```

## 查询

```php
$user = User::find(1);                              // ?User(按主键, 软删模型默认排除已删)

$users = User::query()
    ->where('age', 18, '>=')   // 注意参数顺序: (字段, 值, 操作符)
    ->orderBy('id', 'DESC')
    ->limit(10)
    ->get();                                        // ModelCollection

$count = User::query()->where('status', 1)->count();        // int
$name  = User::query()->where('id', 1)->value('name');      // 单个标量
$names = User::query()->limit(5)->pluck('name');            // 字段值列表
// value()/pluck() 支持限定名(table.col), 取值按列段, 不会静默返回 null

// 携带 GROUP BY 时 count()/paginate() 的总数按分组数计(每组一行)
$groups = User::query()->group('status')->count();          // 分组数

// 静态转发(__callStatic): 直接以模型名调用构建器方法
User::where('status', 1)->orderBy('id')->get();
```

查询条件与 [数据库](数据库) 中的 `Query` 一致: `where`/`whereIn`/`whereBetween`/`whereNull`/`whereGroup`/`join`/`order`/`group`/`limit`/`offset`/`field`/`distinct`/`lock` 等均可用。

- 查询执行失败(如连接中断)抛 `QueryException`, 不会静默返回空集合; 关系预加载与 `refresh()` 同样如此
- 显式 `from()` 指定的主表优先, 不被模型默认表覆盖

### 从数据库重载

```php
$user = User::find(1);
$user->name = '本地改名';       // 未保存的本地修改
$user->refresh();               // 原地从库重载 → 覆盖为库里真实值(含脏检查快照)
$user->fresh();                 // 返回新的当前库状态实例(不修改本实例)
```

- `refresh()`: 记录被删(含软删)时返回 `null`, 实例保持原状; 已加载的关系一并清空, 再访问时按需重载
- `fresh()`: 与 `find()` 一致, 软删记录返回 `null`

## 分页

```php
// 查询能力: 返回 Paginator(当前页集合 + 分页元信息)
$page = User::query()->where('status', 1)->paginate(10, 2);   // 每页10条, 第2页

$page->items();          // ModelCollection(当前页模型)
$page->total();          // 总记录数
$page->perPage();        // 每页条数
$page->currentPage();    // 当前页码
$page->lastPage();       // 总页数
$page->hasMorePages();   // 是否还有下一页
$page->isEmpty();        // 是否为空
$page->toArray();        // ['items','total','per_page','current_page','last_page']
```

## 写入

```php
// 创建(自动时间戳 + 主键回填)
$user = User::create(['name'=>'张三','age'=>20,'status'=>1]);
$user->getKey();        // 自增主键

// 更新(自动刷新 updated_at)
$user->name='李四';
$user->save();                  // 0 行受影响(记录已不存在或并发下状态已变化)时返回 false 并回滚内存中的 updated_at 刷新

// 更新(Eloquent 风格, 等价 fill()+save(), 受 fillable 白名单约束)
$user->update(['name'=>'李四','age'=>21]);

// 删除(软删模型标记 deleted_at, 否则物理删除)
$user->delete();

// 批量操作(需带条件, 无 where 会抛异常)
User::query()->where('status', 0)->delete();
User::query()->where('status', 0)->update(['status'=>1]);   // 批量 update 也自动刷新 updated_at
```

## 集合操作(ModelCollection)

`get()` 返回 `ModelCollection`, 除访问方法(`first()/last()/get()/count()/pluck()/toArray()` 等)外, 还支持遍历/变换与批量写。

```php
$users = User::query()->where('status', 1)->get();

// 遍历(回调签名: function($model, $key), 返回自身可链式)
$users->each(function($user, $key) { /* 副作用: 日志/缓存/逐条处理 */ });

// 变换 / 过滤(生成新集合, 原集合不变; 回调签名: function($model, $key))
$names  = $users->map(function($user, $key) { return $user->name; });   // 键与原集合一致
$adults = $users->filter(function($user, $key) { return $user->age >= 18; });

// 批量更新(单条 SQL: UPDATE ... WHERE id IN (...), 自动刷新 updated_at)
$users->update(['status'=>2]);

// 批量删除(软删模型标记 deleted_at, 否则物理删除)
$users->delete();

// 批量物理删除(无视软删, 含已软删行; 常用于清除 onlyTrashed() 集合)
$users->forceDelete();
```

- `update()/delete()/forceDelete()` 按主键 `whereIn` 发**单条 SQL**, 空集合为 no-op 不发查询; 缺失主键的实例被跳过。
- 软删模型: `update()/delete()` 会自动附加 `deleted_at IS NULL`, 集合中**已软删的行会被跳过**(不报错); 需要操作已软删行请用 `forceDelete()` 或先 `restore()`。
- `map()/filter()` 保留原键, 键可能不连续; `first()/last()` 按值取不受影响, `get(int $index)` 仍按位置取。
- 需逐行处理(逐条保存/校验)用 `each()` + 实例 `save()`/`update()`。

## 事务(跨模型)

`AdminService\Db::connection()->transaction()` 就地绑定连接, 回调内的模型写入落在同一事务(任一步抛异常则一并回滚)。

```php
use AdminService\Db;
Db::connection()->transaction(function() {
    $user   = User::create(['name'=>'张三','age'=>20,'status'=>1]);
    $order  = $user->orders()->create(['order_no'=>'...', 'amount'=>100]);
    // 第二步抛异常 → 用户也回滚
});
```

- 模型经 `\base\Database\Db::fromConfig(static::$connection)`(内部)解析, **同名连接共享单例** → 模型写入与事务在同一连接
- `$connection` 默认 `'default'`, 可在模型上覆盖为其他命名连接
- 嵌套事务用保存点模拟; 手动 `beginTransaction()/commit()/rollback()` 亦可(需自行配对)
- 可运行示例: `http://localhost:8000/demo/ormDemo/transaction`

## 关系(hasMany / hasOne / belongsTo / belongsToMany)

在模型中声明关系方法, 关系对象继承查询构建器(自带外键约束), 可继续链式查询。

```php
class User extends Model {
    public function orders(): HasMany       { return $this->hasMany(Order::class); }    // orders.user_id = users.id
    public function profile(): HasOne       { return $this->hasOne(Profile::class); }   // profiles.user_id = users.id
    public function roles(): BelongsToMany  { return $this->belongsToMany(Role::class); } // role_user(user_id, role_id)
}
class Order extends Model {
    public function user(): BelongsTo       { return $this->belongsTo(User::class); }   // orders.user_id = users.id
}
```

```php
// 链式查询(关系即查询构建器, 可加条件/排序/分页)
$user->orders()->where('status', 1)->orderBy('id')->get();

// 惰性加载(property 访问, 触发一次查询)
$user->orders;      // ModelCollection(该用户的订单)
$order->user;       // ?User(订单所属用户)
$user->roles;       // ModelCollection(该用户的角色, 中间表 + 相关表两次查询)

// 预加载(避免 N+1: 只发"父集合 + 关联批量"几条 SQL)
User::with('orders')->get();
Order::with('user')->limit(10)->get();
User::with('roles')->get();          // 多对多预加载 = 父集合 + 中间表 + 相关表 三次查询
```

- 默认外键 = 父模型类名 snake + `_id`(`User` → `user_id`), 默认主键 = 模型主键; 可显式传 `$this->hasMany(Order::class, 'author_id', 'id')`
- 多对多默认中间表 = 双方表名按字母序拼接(`User`↔`Role` → `role_user`), 默认中间表键 = 双方 snake + `_id`; 可显式传 `$this->belongsToMany(Role::class, 'user_role', 'user_id', 'role_id', 'id', 'id')`
- 关联模型若启用软删除, 关系查询/预加载自动带上 `deleted_at IS NULL`
- **预加载保留关系方法链上的查询设置**(字段/条件/排序/分组等, 如 `orders(): HasMany { return $this->hasMany(Order::class)->where('status', 1); }`), 与惰性加载行为一致; 关系设置了 `limit`/`offset` 时预加载抛 `OrmException`(100741, 批量查询无法表达按父模型取前 N 条)
- `with()` 只接受声明了关系返回类型的方法名; 传入其他方法名(如 `delete`)在加载时抛 `OrmException`
- **关系查询走相关模型自身的连接**(支持跨库关系查询): 模型 `$connection` 按类生效, `User` 配 `default`、`Order` 配 `order_db` 时, `$user->orders` 查询落在 `order_db` 上。跨库**事务**仍不支持(需同库)
- 未持久化父模型上 `isset($user->orders)` 返回 `false`、`empty($user->orders)` 返回 `true`（`__isset()` 返回 `false`），均不触发查询; 显式调用 `$user->orders()` 仍会因缺少父主键抛 `OrmException`
- `belongsTo` 外键为 null 时惰性访问抛 `OrmException`(100720), 不发 `IS NULL` 查询; 预加载跳过 null 外键行

## 关系写入

通过关系方法创建关联记录, 自动补外键。

```php
$user->orders()->create(['order_no'=>'...', 'amount'=>100]);   // 自动写入 orders.user_id = users.id
$user->profile()->create(['bio'=>'...']);                      // 自动写入 profiles.user_id = users.id
```

- `belongsTo` 不支持 create(外键在子模型一侧, 语义应由子模型直接创建), 调用会抛 `OrmException`
- 父模型未持久化(主键为空)时创建会抛 `OrmException`

## 嵌套预加载

`with('a.b')` 会先加载 a, 再在 a 的模型集合上批量加载 b, 逐层避免 N+1。

```php
User::with('orders.user')->get();   // users → orders → 每单的 user, 共三次批量查询
$user->orders->first()->user;       // 已加载, 不再发额外查询
```

## 多对多关联写入(中间表)

belongsToMany 支持关联/取消关联/对账中间表:

```php
$user->roles()->attach(1);                     // 关联单个
$user->roles()->attach([1, 2]);                // 关联多个
$user->roles()->attach([1 => ['level'=>'owner']]); // 带中间表附加字段
$user->roles()->detach();                      // 解除全部关联
$user->roles()->detach([1, 2]);                // 解除指定关联
$ids=$user->roles()->sync([1, 2, 3]);          // 对账: 插缺删多, 返回关联 id 列表
$ids=$user->roles()->sync([1, 2], false);      // 只增不删
```

- 中间表附加字段(如 `role_user.level`)在 attach/sync 的 `[主键=>字段]` 映射中给出; 纯主键列表要求值全为标量, 值含数组的列表按映射处理(主键恰为 0、1 不误判)
- 父模型未持久化时抛 `OrmException`

## 自动时间戳

- `$timestamps` 默认开启; 插入时自动填 `created_at` + `updated_at`, 更新时刷新 `updated_at`
- 字段名可配置: `$createdAtField` / `$updatedAtField`
- 时间戳格式可覆盖: 重写 `freshTimestamp()`
- **表必须包含对应列**, 否则插入/更新会报错

## 软删除

- `$softDelete = true` 启用; 查询自动排除 `deleted_at IS NULL`

```php
Post::withTrashed()->get();       // 包含软删记录
Post::onlyTrashed()->get();       // 仅软删记录
Post::find(1);                    // 已软删的记录返回 null

$post->delete();                  // 软删除(标记 deleted_at)
$post->trashed();                 // 是否已软删
$post->restore();                 // 恢复
$post->forceDelete();             // 物理删除(无视软删)
Post::query()->where(...)->delete();      // 批量软删
Post::query()->where(...)->forceDelete(); // 批量物理删
```

- 实例 `delete()` / `restore()` 只在状态匹配时更新(未删→删、已删→恢复); 0 行受影响时返回 `false` 并保持内存状态, 并发下不会覆盖另一进程已改变的状态。
- 软删成功后内存快照同步, 之后无脏字段的 `save()` 不再发查询重写 `deleted_at`; 实例 `save()` 的更新条件带 `deleted_at IS NULL`, 已软删记录返回 `false`, 需要改写已软删行请先 `restore()` 或用 `forceDelete()`。

## 规则与注意事项

1. **表名不加自动复数化**: 类名直转下划线小写(`User`→`user`, `SystemInfo`→`system_info`)。表名不一致(如复数 `users`)必须显式 `$table='users'`。
2. **表前缀由 DBAL 编译期统一添加**: `$table='users'` + 前缀 `admin_service_` → 实际表 `admin_service_users`。模型里写**不带前缀**的表名。
3. **`where` 参数顺序**: `where(字段, 值, 操作符)`, 如 `where('age', 18, '>=')`。**不是** Laravel 的 `where(字段, 操作符, 值)`(会报"Unsupported where operator")。
4. **`fillable` 白名单**: `create()`/`fill()` 只写白名单字段; 空数组 = 全部字段可赋。**生产环境建议显式声明白名单** 防止批量赋值注入。
5. **时间戳/软删除依赖表结构**: 需表含 `created_at`/`updated_at`/`deleted_at` 列(缺列会报错, 可用 `$timestamps=false` 或 `$softDelete=false` 关闭)。
6. **更新/删除必须带条件**: 批量 `update()`/`delete()` 若无 where 会抛异常。
7. **`where('col', null)` 自动转为 `IS NULL`**。
8. **ORM 整体在 `base\Orm\`**: 只依赖 `base\Database\`, 不依赖 core; SQL 由方言/编译器生成, 当前实现 MySQL(换方言/编译器可扩展其他数据库)。
