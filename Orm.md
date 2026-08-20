### 时间
2026/08/21
### ORM 简介
ORM 层(`base\Model` + `base\ModelQueryBuilder` + `base\ModelCollection`)构建在 DBAL 之上, 采用现代风格: **实体(Model)与查询构建器分离**, 静态入口。\
可运行示例: `AdminService/app/demo/controller/OrmDemo.php`, 访问 `http://localhost:8000/demo/OrmDemo`。\
底层数据库能力见 [数据库示例](Demo-Sql)。

### 定义模型
```php
use base\Model;

class User extends Model {

    protected static string $table='users';     // 数据表名(可省略, 见"规则")
    protected static string $primaryKey='id';   // 主键字段(默认 id)
    protected static bool $softDelete=true;     // 软删除(默认关闭)

    // 批量赋值白名单(create()/fill() 只写这些字段)
    protected array $fillable=['name','age','status'];

}
```

### 查询
```php
$user = User::find(1);                              // ?User(按主键, 软删模型默认排除已删)

$users = User::query()
    ->where('age', 18, '>=')
    ->orderBy('id', 'DESC')
    ->limit(10)
    ->get();                                        // ModelCollection

$count = User::query()->where('status', 1)->count();        // int
$name  = User::query()->where('id', 1)->value('name');      // 单个标量
$names = User::query()->limit(5)->pluck('name');            // 字段值列表

// 静态转发(__callStatic): 直接以模型名调用构建器方法
User::where('status', 1)->orderBy('id')->get();
```
查询条件与 [数据库示例](Demo-Sql) 中的 `Query` 一致: `where`/`whereIn`/`whereBetween`/`whereNull`/`whereGroup`/`join`/`order`/`group`/`limit`/`offset`/`field`/`distinct`/`lock` 等均可用。

### 写入
```php
// 创建(自动时间戳 + 主键回填)
$user = User::create(['name'=>'张三','age'=>20,'status'=>1]);
$user->getKey();        // 自增主键

// 更新(自动刷新 updated_at)
$user->name='李四';
$user->save();

// 删除(软删模型标记 deleted_at, 否则物理删除)
$user->delete();

// 批量操作(需带条件)
User::query()->where('status', 0)->delete();
User::query()->where('status', 0)->update(['status'=>1]);
```

### 自动时间戳
- `$timestamps` 默认开启; 插入时自动填 `created_at` + `updated_at`, 更新时刷新 `updated_at`
- 字段名可配置: `$createdAtField` / `$updatedAtField`
- 时间戳格式可覆盖: 重写 `freshTimestamp()`
- **表必须包含对应列**, 否则插入/更新会报错

### 软删除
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

### 规则与注意事项
1. **表名不加自动复数化**: 类名直转下划线小写(`User`→`user`, `SystemInfo`→`system_info`)。表名不一致(如复数 `users`)必须显式 `$table='users'`。
2. **表前缀由 DBAL 编译期统一添加**: `$table='users'` + 前缀 `admin_service_` → 实际表 `admin_service_users`。模型里写**不带前缀**的表名。
3. **`fillable` 白名单**: `create()`/`fill()` 只写白名单字段; 空数组 = 全部字段可赋。**生产环境建议显式声明白名单** 防止批量赋值注入。
4. **时间戳/软删除依赖表结构**: 需表含 `created_at`/`updated_at`/`deleted_at` 列(缺列会报错, 可用 `$timestamps=false` 或 `$softDelete=false` 关闭)。
5. **更新/删除必须带条件**: 批量 `update()`/`delete()` 若无 where 会抛异常。
6. **`where('col', null)` 自动转为 `IS NULL`**。
7. **ORM 整体在 `base\`**: 只依赖 `base\Database\`, 不依赖 core。
