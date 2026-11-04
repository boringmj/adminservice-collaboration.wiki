# 数据库示例

> 更新时间：2026/08/22（全门面版，用户入口 `AdminService\Db`，不接触底层 DBAL）。

数据库层通过**门面 `AdminService\Db`** 使用, 用户**只 import 这一个类**即可完成裸查询(不建模型)。底层 DBAL(`base\Database`)由框架内部承载, 日常开发不接触。\
完整可运行的示例在 `AdminService/app/demo/controller/DatabaseDemo.php`, 访问:

```text
http://localhost:8000/demo/databaseDemo/demo   // 简洁示例
http://localhost:8000/demo/databaseDemo/facade // 门面专讲(流式查询)
```

测试数据脚本: `AdminService/app/demo/sql/database.sql`(建 `admin_service_users` / `admin_service_orders` 表并插入数据, 表前缀 `admin_service_`)。

## 使用前提

1. 在 `.env` 或 `AdminService/config/database.php` 中配置数据库连接(`database.connections.default`)
2. 执行 `AdminService/app/demo/sql/database.sql` 创建示例表
3. 启动服务: `php console server start`(或 `php console start` / `php bin/server start`)

## 基本用法

```php
use AdminService\Db;   // 唯一需要 import 的类

// 流式裸查询: 返回行数组(非模型)
$rows=Db::connection()->table('users')->where('age',18,'>=')->orderBy('id')->limit(10)->get();
```

`Db::connection()` 选择连接(默认 `default`); 指定命名连接用 `Db::connection('连接名')`:

```php
Db::connection('log')->table('users')->where('status',1)->get();
Db::connection('log')->raw('SHOW TABLES');
Db::connection('log')->transaction(function() { ... });
```

`Db::connection()` 返回的实例就是门面本身(`AdminService\Db`), 继承自 `DbFacade` 提供 `table()/raw()/transaction()`。

## 查询

```php
// 查询全部
$rows=Db::connection()->table('users')->get();                       // 行数组
Db::connection()->table('users')->count();                           // 行数

// 指定字段(逗号分隔 / 数组 / 多次)
Db::connection()->table('users')->field('id,name')->get();
Db::connection()->table('users')->field(array('id','name'))->get();

// 字段别名与表限定(别名在入口定: Db::connection()->table('users','u'))
Db::connection()->table('users','u')->field('u.id')->field(array('u.name'=>'nickname'))->get();

// 去重 / 排序 / 限制 / 分组
Db::connection()->table('users')->distinct()->field('status')->get();
Db::connection()->table('users')->order('id','DESC')->get();
Db::connection()->table('users')->limit(10)->get();
Db::connection()->table('users')->limit(10,20)->get();               // LIMIT 10 OFFSET 20
Db::connection()->table('users')->offset(20)->get();
Db::connection()->table('users')->field('status')->group('status')->get();

// 查看生成 SQL(同一构建器上调用, 不重复执行)
$b=Db::connection()->table('users')->where('age',18,'>=');
$rows=$b->get();
$sql=$b->getSql();
```

## 条件(where)

```php
// 比较操作符: =, >, <, >=, <=, !=, <>, LIKE, NOT LIKE
Db::connection()->table('users')->where('id',1)->get();
Db::connection()->table('users')->where('age',18,'>=')->get();
Db::connection()->table('users')->where('name','张%','LIKE')->get();

// 操作符/排序常量(通用 ANSI SQL, 亦可直接传字面量, 内部统一转大写):
//   \base\Database\Type\Operator::EQ/NEQ/NEQ_ANSI/GT/GTE/LT/LTE/LIKE/NOT_LIKE/...
//   \base\Database\Type\OrderDirection::ASC/DESC
use \base\Database\Type\Operator;
use \base\Database\Type\OrderDirection;
Db::connection()->table('users')->where('age',18,Operator::GTE)->get();
Db::connection()->table('users')->order('id',OrderDirection::DESC)->get();
Db::connection()->table('users')->where('name','张%','like')->get();  // 小写字面量同样有效

// IN / NOT IN / BETWEEN / IS NULL(传 null 值自动转 IS NULL)
Db::connection()->table('users')->whereIn('status',array(1,2,3))->get();
Db::connection()->table('users')->whereNotIn('status',array(4,5))->get();
Db::connection()->table('users')->whereBetween('age',18,60)->get();
Db::connection()->table('users')->whereBetween('age',18,60,true)->get();  // NOT BETWEEN
Db::connection()->table('users')->whereNull('deleted_at')->get();
Db::connection()->table('users')->whereNull('deleted_at',true)->get();    // IS NOT NULL
Db::connection()->table('users')->where('deleted_at',null)->get();        // 自动 IS NULL

// 链式条件默认 AND; 嵌套分组用 whereGroup
Db::connection()->table('users')
    ->where('status',1)
    ->whereGroup('OR',function($q) {
        $q->where('age',30,'<')->where('name','张%','LIKE');
    })->get();   // WHERE status = ? AND (age < ? OR name LIKE ?)

// 带表限定的条件
Db::connection()->table('users','u')->where('u.id',1)->get();
```

## 单条 / 聚合

```php
Db::connection()->table('users')->where('id',1)->first();          // ?行(自动 LIMIT 1)
Db::connection()->table('users')->where('status',1)->count();      // int
Db::connection()->table('users')->where('id',1)->value('name');    // 单个标量
Db::connection()->table('users')->limit(5)->pluck('name');         // 字段值列表
$page=Db::connection()->table('users')->paginate(10,2);            // 分页
// $page['items'] / ['total'] / ['per_page'] / ['current_page'] / ['last_page']
```

## 写入

```php
// 插入(返回自增主键)
$id=Db::connection()->table('users')->insert(array('name'=>'张三','age'=>20,'status'=>1));

// 更新 / 删除(必须带 where)
Db::connection()->table('users')->where('id',$id)->update(array('age'=>21));
Db::connection()->table('users')->where('status',0)->delete();
```

## 关联查询

```php
Db::connection()->table('users','u')
    ->join('left','orders o',array(array('u.id','=','o.user_id')))
    ->field('u.id')
    ->field('o.id','order_id')
    ->get();
```

## 行锁(需在事务内生效)

```php
Db::connection()->table('users')->where('id',1)->lock()->get();          // FOR UPDATE
Db::connection()->table('users')->where('id',1)->lock('shared')->get();  // LOCK IN SHARE MODE
```

## 事务

```php
// 回调内所有门面写入在同一个连接上执行, 抛异常自动回滚
Db::connection()->transaction(function() {
    Db::connection()->table('users')->insert(array('name'=>'事务A','age'=>30,'status'=>1));
    Db::connection()->table('users')->where('id',1)->update(array('status'=>2));
    // 任一步抛异常 → 全部回滚
});
// 嵌套事务用保存点模拟; 跨模型事务见 [Orm](Orm) 事务一节
```

## 原生 SQL

```php
// 构建器无法表达的语句(DDL / SHOW / SET 等), 返回 Result(进阶)
$result=Db::connection()->raw('SHOW TABLES');
$result->getResults()->toArray();
$result->isSuccess();   // 是否成功
$result->getError();    // 失败信息
```

- 参数按类型绑定: `null` → `PARAM_NULL`, `bool` → `PARAM_BOOL`; 其余交给 PDO 默认处理

## 错误处理

```php
// 门面流式方法失败时抛 base\Database\Exception\QueryException(而非静默返回空)
try {
    Db::connection()->table('not_exist_table')->get();
} catch(\base\Database\Exception\QueryException $e) {
    echo $e->getMessage();   // SQLSTATE[42S02]: ... Table doesn't exist
}
// 连接配置缺失/连接失败分别抛 ConfigException / ConnectionException
```

## 门面 vs 底层(进阶)

- **日常**: `AdminService\Db`(门面), `Db::connection()->table()->get()` 即可
- **需要指定命名连接**: `base\Database\Db::fromConfig('log')` 并配合 `Query`(底层能力)
- 底层能力(方言/编译器绑定、连接管理、手动事务、多命名连接)见下方进阶章节

## 方言与编译器绑定(进阶)

连接配置支持**手动绑定方言/编译器类**(可选, 未指定默认 MySQL):

```php
'connections'=>array(
    'default'=>array(
        'type'=>'mysql',
        // 手动绑定自定义方言/编译器(可选)
        'dialect'=>\base\Database\Sql\Dialect\MysqlDialect::class,
        'compiler'=>\base\Database\Sql\Compiler\MysqlCompiler::class,
    ),
),
```

- 未指定时默认使用 `MysqlDialect` / `MysqlCompiler`
- 方言类需实现 `DialectInterface`, 编译器类需实现 `SqlCompilerInterface`, 否则抛 `ConfigException`
- 想换方言(如未来的 PostgreSQL)只需在配置里换成对应类, 无需改核心代码
- 注意: `type` 配置目前仅用于构建 PDO DSN, 不驱动方言/编译器选择(由上面两个类控制)

## 连接管理(进阶)

**读写统一走连接池**; 同名连接共享一个 Db 单例(`Db::fromConfig` 按「连接名+配置指纹」缓存), 池内会话借出/归还复用。

- **有界**: 闲置会话超过上限(默认 20)直接丢弃, 控制物理连接数
- **脏会话丢弃**: 查询失败, 或执行了修改会话状态的 SQL(`SET`/`USE`/`LOCK`/`CREATE TEMPORARY`)后, 归还时被丢弃不复用, 避免污染其他使用者
- **事务**: `Db::connection()->transaction()` 使用独占会话, 可跨模型共享(见 [Orm](Orm) 事务一节); 独占会话释放时同样重置(回滚残留事务)

⚠️ **PERSISTENT 与会话状态约定**: 配置启用了 `PDO::ATTR_PERSISTENT`, 物理连接由 PHP 持久缓存复用。普通参数化读写不改变会话状态, 池内复用是干净的; 但 **PDO 无法重置物理连接的会话状态**(`SET SESSION`、用户变量、临时表会残留), 因此:

- 需要修改会话状态的 SQL(如 `SET SESSION sql_mode=...`)请使用**独立命名连接**(`\base\Database\Db::fromConfig('other')`)或手动连接, **不要走共享池**
- 池会对这类 SQL 标记脏并尽力丢弃, 但 PERSISTENT 下物理连接可能被 PHP 缓存复用, 不能完全保证干净

## 与旧版(Model)的差异(破坏性更新)

1. 移除 `base\Model`、`base\Database` 门面、`SqlDrive`、`sql\Mysql`; 日常入口改为门面 `AdminService\Db`
2. `whereEx` 改为 `whereGroup`; `order('id DESC')` 字符串形式改为 `order('id','DESC')`
3. `update` 不再自动把 `id` 作为 where; 更新/删除必须显式 `where`
4. 表前缀由编译器按配置统一添加
