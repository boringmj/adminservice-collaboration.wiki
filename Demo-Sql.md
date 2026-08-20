### 时间
2026/08/21(新 DBAL 版, 替代旧的 Model 用法)
### 数据库示例
新数据库层基于 `Query` 流式构建器 + `Db` 门面, 旧的 `Model` 用法已移除(破坏性更新)。\
完整可运行的示例在 `AdminService/app/demo/controller/DatabaseDemo.php`, 访问:
```
http://localhost:8000/demo/DatabaseDemo        // 完整示例(返回所有 SQL 与结果)
http://localhost:8000/demo/DatabaseDemo/demo   // 简洁示例
```
测试数据脚本: `AdminService/app/demo/sql/database.sql`(建 `admin_service_users` / `admin_service_orders` 表并插入数据, 表前缀 `admin_service_`)。

### 使用前提
1. 在 `.env` 或 `AdminService/config/database.php` 中配置数据库连接(`database.connections.default`)
2. 执行 `AdminService/app/demo/sql/database.sql` 创建示例表
3. 启动服务: `php start`

### 方言与编译器绑定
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

### 连接管理
**读写统一走连接池**; 同名连接共享一个 Db 单例(`Db::fromConfig` 按「连接名+配置指纹」缓存), 池内会话借出/归还复用。

- **有界**: 闲置会话超过上限(默认 20)直接丢弃, 控制物理连接数
- **脏会话丢弃**: 查询失败, 或执行了修改会话状态的 SQL(`SET`/`USE`/`LOCK`/`CREATE TEMPORARY`)后, 归还时被丢弃不复用, 避免污染其他使用者
- **事务**: `Db::transaction()` 使用独占会话, 可跨模型共享(见 [Orm](Orm) 事务一节); 独占会话释放时同样重置(回滚残留事务)

⚠️ **PERSISTENT 与会话状态约定**: 配置启用了 `PDO::ATTR_PERSISTENT`, 物理连接由 PHP 持久缓存复用。普通参数化读写不改变会话状态, 池内复用是干净的; 但 **PDO 无法重置物理连接的会话状态**(`SET SESSION`、用户变量、临时表会残留), 因此:
- 需要修改会话状态的 SQL(如 `SET SESSION sql_mode=...`)请使用**独立命名连接**(`Db::fromConfig('other')`)或手动连接, **不要走共享池**
- 池会对这类 SQL 标记脏并尽力丢弃, 但 PERSISTENT 下物理连接可能被 PHP 缓存复用, 不能完全保证干净

### 基本用法
```php
use base\Database\Db;
use base\Database\Query\Query;

$db=Db::fromConfig();           // 默认连接
// $db=Db::fromConfig('log');   // 切换命名连接
```

### 查询
```php
// 查询全部字段
$result=$db->query(Query::select()->from('users'));
$rows=$result->getResults()->toArray();       // 行数组
$result->getResults()->count();               // 行数
$result->getResults()->isEmpty();             // 是否为空

// 查询指定字段(逗号分隔字符串 / 数组 / 多次调用)
$db->query(Query::select()->from('users')->field('id,name'));
$db->query(Query::select()->from('users')->field(array('id','name')));

// 字段别名与表限定
$db->query(Query::select()->from('users','u')
    ->field('u.id')
    ->field(array('u.name'=>'nickname')));

// 去重 / 排序 / 分页 / 分组
$db->query(Query::select()->from('users')->distinct()->field('status'));
$db->query(Query::select()->from('users')->order('id','DESC'));
$db->query(Query::select()->from('users')->limit(10));
$db->query(Query::select()->from('users')->limit(10,20));  // LIMIT 10 OFFSET 20
$db->query(Query::select()->from('users')->offset(20));
$db->query(Query::select()->from('users')->group('status'));
```

### 条件(where)
```php
// 比较操作符: =, >, <, >=, <=, !=, <>, LIKE, NOT LIKE
Query::select()->from('users')->where('id',1);
Query::select()->from('users')->where('age',18,'>=');
Query::select()->from('users')->where('name','张%','LIKE');

// IN / NOT IN / BETWEEN / IS NULL(传 null 值自动转为 IS NULL)
Query::select()->from('users')->whereIn('status',array(1,2,3));
Query::select()->from('users')->whereNotIn('status',array(4,5));
Query::select()->from('users')->whereBetween('age',18,60);
Query::select()->from('users')->whereBetween('age',18,60,true); // NOT BETWEEN
Query::select()->from('users')->whereNull('deleted_at');
Query::select()->from('users')->whereNull('deleted_at',true);   // IS NOT NULL
Query::select()->from('users')->where('deleted_at',null);       // 自动 IS NULL

// 链式条件默认 AND; 嵌套分组用 whereGroup
Query::select()->from('users')
    ->where('status',1)
    ->whereGroup('OR',function($q) {
        $q->where('age',30,'<')->where('name','张%','LIKE');
    });   // WHERE status = ? AND (age < ? OR name LIKE ?)

// 带表限定的条件
Query::select()->from('users','u')->where('u.id',1);
```

### 单条查询
```php
// find 自动附加 LIMIT 1
$db->query(Query::find()->from('users')->where('id',1));
```

### 写入
```php
// 插入单行 / 多行(一次 INSERT 多组 VALUES)
$db->query(Query::insert(array('name'=>'张三','age'=>20,'status'=>1))->from('users'));
$db->query(Query::insert(array(
    array('name'=>'李四','age'=>21,'status'=>1),
    array('name'=>'王五','age'=>22,'status'=>1),
))->from('users'));
// 插入后获取自增主键
$result=$db->query(Query::insert(array('name'=>'张三','age'=>20,'status'=>1))->from('users'));
$newId=$result->getLastInsertId();

// 更新 / 删除(必须带 where 条件)
$db->query(Query::update(array('name'=>'张三三','age'=>21))->from('users')->where('id',1));
$db->query(Query::delete()->from('users')->where('status',0));
// 按主键删除
$db->query(Query::delete()->from('users')->whereIn('id',array(10,11)));
```

### 聚合统计
```php
$db->query(Query::count()->from('users'));                                  // COUNT(*)
$db->query(Query::count()->from('users')->distinct()->field('status'));     // COUNT(DISTINCT status)
$db->query(Query::count()->from('users')->group('status'));                 // 分组统计
```

### 关联查询
```php
// 字段对字段
$db->query(Query::select()->from('users','u')
    ->join('left','orders o',array(array('u.id','=','o.user_id')))
    ->field('u.id')
    ->field('o.id','order_id'));
// 关联条件标量右值(绑定为参数)
$db->query(Query::select()->from('users','u')
    ->join('inner','orders o',array(array('u.status','=',1))));
```

### 行锁(需在事务内生效)
```php
Query::select()->from('users')->where('id',1)->lock();          // FOR UPDATE
Query::select()->from('users')->where('id',1)->lock('shared');  // LOCK IN SHARE MODE
```

### 事务
```php
// 事务作用域: 回调内所有查询在同一个连接上执行, 抛异常自动回滚, 支持嵌套(保存点)
$db->transaction(function($tx) {
    $tx->query(Query::insert(array('name'=>'事务A','age'=>30,'status'=>1))->from('users'));
    $tx->query(Query::update(array('status'=>2))->from('users')->where('id',1));
    $tx->transaction(function($tx) {   // 嵌套事务
        $tx->query(Query::insert(array('name'=>'内层','age'=>32,'status'=>1))->from('users'));
    });
});

// 手动事务
$db->beginTransaction();
$db->query(Query::insert(array('name'=>'手动','age'=>33,'status'=>1))->from('users'));
$db->commit();   // 或 $db->rollBack();
```

### 原生 SQL
```php
// 构建器无法表达的语句(DDL / SHOW / SET 等)
$result=$db->raw('SHOW TABLES');
$db->raw('SET SESSION ...');
```

### 错误处理
```php
// 执行失败时 Result 的 success 为 false, error 携带错误信息(不抛异常)
$result=$db->query(Query::select()->from('not_exist_table'));
if(!$result->isSuccess())
    echo $result->getError();   // SQLSTATE[42S02]: ... Table doesn't exist
// 连接配置缺失会抛 base\Database\Exception\ConfigException
// 连接失败会抛 base\Database\Exception\ConnectionException
```

### 与旧版(Model)的差异(破坏性更新)
1. 移除 `base\Model`、`base\Database` 门面、`SqlDrive`、`sql\Mysql`
2. `whereEx` 改为 `whereGroup`; `order('id DESC')` 字符串形式改为 `order('id','DESC')`
3. `update` 不再自动把 `id` 作为 where; 更新/删除必须显式 `where`
4. `getLastSql` 移除, 改从 `Result::getSql()` 获取
5. 表前缀由编译器按配置统一添加
