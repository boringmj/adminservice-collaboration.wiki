# 请求与响应 DTO

DTO(数据传输对象)用于把请求数据装配为类型化对象、把响应数据投影为显式字段。请求与响应各有一个契约接口, 框架只识别契约, 不按类名或目录自动推断。

## 请求 DTO

控制器形参的类型实现 `base\Dto\RequestDtoInterface` 时, 框架从当前请求数据装配该对象, 不再走容器自动装配:

```php
use base\Attribute\MapFrom;
use base\Dto\RequestDtoInterface;

final class Pagination implements RequestDtoInterface {
    public function __construct(
        public int $page=1,
        #[MapFrom('page_size')]
        public int $size=10,
        public string $keyword=''
    ) {
    }
}

#[Route('GET','/demo/dto/echo')]
public function echo(Pagination $query): array {
    return array('page'=>$query->page);
}
```

装配规则:

- 只装配构造函数参数; 未标注 `#[MapFrom]` 时参数名就是请求键名; 构造函数参数不能声明为可变参数
- 形参类型必须是具体 DTO 类; 接口类型即使继承 `RequestDtoInterface` 也会在装配期报错, 不静默回落到容器自动装配; 构造参数不接受交叉类型与包含交叉分支的 DNF 类型声明
- 构造参数可加 `#[MapFrom('请求键')]` 改请求键名; 参数名仍是 DTO 字段名, 规则与错误键使用字段名; 空键、同一构造函数内重复映射在元数据构建期报错
- 数据区默认按 `param()` 的 `ALL_PARAM` 语义检索: 属性区(路由占位符)优先, 再按 `request.default.param.order` 检索输入区; JSON 请求体是否参与与 `param()` 一致, 由 `request.default.param.input` 决定(默认合并进 POST)
- 类级 `#[Source(\base\Request::GET_PARAM|\base\Request::POST_PARAM)]` 可限定数据区, 复用 `Request` 的位掩码; 声明后属性区不再参与
- 构造参数可加 `#[Source(掩码)]` 覆盖类级数据区; 嵌套层忽略参数级 `Source`
- 缺键取构造函数默认值或 `null`; 既无默认值也不可空的参数记为字段错误
- 标量按参数解析器的弱类型规则转换; 具体 `BackedEnum` 枚举类用 `tryFrom()` 按值转换, 非法值记为字段错误; `BackedEnum` / `UnitEnum` / `Enum` 接口与无 backing 枚举不能用于 DTO 参数
- 构造函数参数类型实现 `RequestDtoInterface` 时, 从同名子数组递归装配; 子字段的缺失、类型与规则错误都带 `父字段.子字段` 前缀
- 嵌套字段的值必须是关联数组; 列表形式与非数组值记为类型错误
- 缺键使用默认对象或调用方直接传入实例时, 同样按子 DTO 规则校验该实例
- 嵌套深度上限由 `request.default.dto.max_depth` 控制, 默认 `8`; 超过上限记为字段错误
- 嵌套 DTO 的类级 `#[Source]` 不参与子数组取值, 数据区语义只对顶层生效
- 数组字段用 `array` 类型加 `#[DtoArray(元素类::class)]` 声明; 请求值必须是顺序数组, 元素从同名子数组装配
- DTO 数组元素错误键为 `字段.索引.子字段`, 如 `items.0.name`
- 未声明 `#[DtoArray]` 的结构字段(如 `array` 类型)按请求原值传入
- 请求数据不会自动装配进 ORM 模型; 需要转换时可选实现 `base\Dto\RequestDtoModelInterface`, 见「模型绑定」
- 没有活动请求的场合(如命令行)解析 DTO 形参时抛异常

```php
final class OrderList implements RequestDtoInterface {
    public function __construct(
        #[DtoArray(OrderItem::class)]
        public array $items=array()
    ) {
    }
}
```

## 请求校验

实现 `base\Dto\RequestDtoValidationInterface` 的静态 `rules()` 与 `messages()`, 规则写法与 `Validator` 一致:

```php
final class Login implements RequestDtoInterface,RequestDtoValidationInterface {
    public function __construct(public string $username='',public string $password='') {
    }

    public static function rules(): array {
        return array('username'=>'required|min_length:3','password'=>'required|min_length:6');
    }

    public static function messages(): array {
        return array('username.required'=>'用户名不能为空');
    }
}
```

- 校验数据包含构造函数参数与规则中声明的其他字段; 缺键时校验看到的是实际生效的默认值
- 错误一次性收集, 以 `AdminService\Http\ValidationException` 抛出, 状态码 422
- JSON 请求正文为 `{"error":{"status":422,"message":"...","errors":{"字段名":["消息"]}}}`; 纯文本正文只输出首个错误; 全部字段错误写入日志
- 嵌套字段的错误键使用 `父字段.子字段`, 如 `contact.name`

同一 DTO 需要按接口场景复用规则时, 实现 `base\Dto\RequestDtoSceneValidationInterface` 的 `scenes()`(场景名 => 字段列表), 并在控制器形参上加 `#[Scene('场景名')]`:

```php
final class UserForm implements RequestDtoInterface,RequestDtoSceneValidationInterface {
    public function __construct(public string $name='',public string $token='') {
    }

    public static function rules(): array {
        return array('name'=>'required','token'=>'required');
    }

    public static function messages(): array {
        return array();
    }

    public static function scenes(): array {
        return array('create'=>array('name','token'),'update'=>array('name'));
    }
}
```

- 场景只缩小校验字段, 不改变规则
- 未知场景、场景字段缺少规则、DTO 未实现场景契约都会抛异常

## 上传文件

构造函数参数类型为 `base\AbstractUploadFiles` 时按参数名读取单字段上传, 类型为 `base\AbstractUploadFilesForm` 时读取整个上传表单:

```php
final class AvatarForm implements RequestDtoInterface,RequestDtoValidationInterface {
    public function __construct(
        public AbstractUploadFiles $avatar
    ) {
    }

    public static function rules(): array {
        return array('avatar'=>'required|min:1');
    }

    public static function messages(): array {
        return array();
    }
}
```

- 上传字段只在顶层 DTO 生效, 嵌套 DTO 中使用会抛异常
- 校验数据是文件数量; 单字段缺文件且不可空时记为必填错误, 可空时为 `null`
- 上传类型不能与其他类型组成联合类型, 也不接受参数级 `#[Source]`

## 响应 DTO

返回值实现 `base\Dto\ResponseDtoInterface` 时由 `json_encode` 调用 `jsonSerialize()` 编码, 默认实现 `ResponseDtoTrait` 转发到 `toArray()`:

```php
use base\Dto\ResponseDtoInterface;
use base\Dto\ResponseDtoTrait;

final class UserSummary implements ResponseDtoInterface {

    use ResponseDtoTrait;

    public function __construct(
        private int $id,
        private string $name,
        private string $password
    ) {
    }

    public function toArray(): array {
        return array('id'=>$this->id,'name'=>$this->name);
    }
}
```

- 契约继承 `JsonSerializable`; 顶层、嵌套与数组中的响应 DTO 都由 `json_encode` 调用 `jsonSerialize()` 递归转换
- 输出字段完全由 `toArray()` 决定, 框架不反射导出属性, 内部字段不会因为遗漏排除而输出
- 循环引用由 `json_encode` 报错, 处理器抛出序列化异常
- 未实现契约的普通对象仍按公开属性编码; 实现 `JsonSerializable` 的对象不需要本契约
- 接口在 2026/12/11 起继承 `JsonSerializable`, 现有实现需 `use ResponseDtoTrait;` 或自行实现 `jsonSerialize(): array`

## 模型绑定

请求 DTO 与响应 DTO 可通过可选契约连接到现有 `base\Orm\Model`; 未实现时维持原有行为。绑定只构造或填充模型, 不自动保存。

请求 DTO 实现 `base\Dto\RequestDtoModelInterface` 并使用 `base\Dto\RequestDtoModelTrait`:

```php
use base\Attribute\MapFrom;
use base\Attribute\MapTo;
use base\Dto\RequestDtoModelInterface;
use base\Dto\RequestDtoModelTrait;

final class UserCreateDto implements RequestDtoInterface,RequestDtoModelInterface {

    use RequestDtoModelTrait;

    public function __construct(
        #[MapFrom('user_name')]
        #[MapTo('name')]
        public string $displayName='',
        public int $age=0
    ) {
    }

    protected static function modelClass(): string {
        return User::class;
    }
}

$model=$dto->toModel();      // 新建模型并填充, 未保存
$dto->fillModel($model);     // 填充已有模型, 未保存
```

- `toModel()` 按 `modelClass()` 创建模型并调用 `fillModel()`; 目标类必须可实例化且继承 `base\Orm\Model`
- 默认按构造函数参数名读取同名属性作为模型属性名; `#[MapFrom]` 只影响请求键, 不重命名模型属性
- 构造参数可加 `#[MapTo('模型属性名')]` 改写写入的模型属性名; 同一模型属性被多个 DTO 字段映射时抛 `LogicException`; 空字段名与首尾空白在注解构造时拒绝, 注解只在请求模型绑定 DTO 构造参数可用, 元数据构建与预热时校验
- 填充走 `Model::fill()`, 继续受 `$fillable` 白名单约束; DTO 中的 `null` 字段照常写入
- 默认转换 `BackedEnum` 为 backing 值并递归转换数组; 其他对象(嵌套 DTO、UnitEnum、上传对象等)抛 `InvalidArgumentException`, 可重写 `toModelData()` 自定义字段名、过滤字段或转换嵌套值
- 模型类无效或需要构造参数、构造参数缺少同名实例属性、属性为静态或未初始化、可变参数构造参数时抛 `LogicException`

响应 DTO 实现 `base\Dto\ResponseDtoModelInterface` 并使用 `base\Dto\ResponseDtoModelTrait`:

```php
use base\Attribute\MapFrom;
use base\Dto\ResponseDtoModelInterface;
use base\Dto\ResponseDtoModelTrait;

final class UserSummaryDto implements ResponseDtoInterface,ResponseDtoModelInterface {

    use ResponseDtoTrait;
    use ResponseDtoModelTrait;

    public function __construct(
        private int $id,
        #[MapFrom('name')]
        private string $displayName=''
    ) {
    }

    public function toArray(): array {
        return array('id'=>$this->id,'name'=>$this->displayName);
    }
}

$dto=UserSummaryDto::fromModel($model);   // 读取模型属性
$dto=UserSummaryDto::fromArray(array('id'=>'7','name'=>'alice'));
```

- `fromModel()` 读取 `Model::getAttributes()`, 按构造函数参数名取字段; 构造参数可加 `#[MapFrom('模型属性名')]` 指定读取的模型属性键; 缺键依次使用参数默认值、可空 `null`, 否则抛 `InvalidArgumentException`
- 响应 DTO 构造参数使用 `#[MapTo]` 抛 `LogicException`; 字段改名使用 `#[MapFrom]` 或自行实现 `fromModel()`; 两个字段映射到同一源键时抛 `LogicException`; 可变参数与重复源键、`MapTo` 位置在元数据构建/预热期也会校验
- 标量按弱类型规则转换(整数字符串与有限数值字符串转 int、数字字符串转 float、标量转 string / bool); `BackedEnum` 按 backing 值转换; 其他类类型要求已是实例; 支持联合、交叉类型与 nullable; 联合类型无精确匹配时按 int → float → string → bool 顺序转换
- 非法枚举值、类型不匹配、非空字段显式为 `null`、可变参数构造函数抛异常; 转换失败信息写明 DTO 类名与字段名; 映射键缺失时同时写明源键名
- `fromArray()` 为 trait 提供的便捷入口, 同样按 `#[MapFrom]` 读取映射键; 需要处理关联或复杂转换时可直接实现 `fromModel()`
- 输出字段仍完全由 `toArray()` 决定

## 与实体的边界

请求 DTO 只负责传输与校验, 响应 DTO 只负责输出投影; 模型绑定是可选显式转换, 不自动写入数据库。写入模型、查询实体仍由业务代码显式完成; 路径参数解析为 ORM 实体属于长期搁置项, 见 [待规划与观察项](待规划)。

## 示例

演示应用提供以下路由, `GET /demo/dto` 返回完整索引:

- `GET /demo/dto`: 示例索引
- `GET /demo/dto/echo?page=2&page_size=20&keyword=框架`: 返回 `application/json`, 正文由 `UserSummaryDto::toArray()` 决定
- `GET /demo/dto/echo?page=0`: 返回 `422`; 带 `Accept: application/json` 时正文包含 `error.errors`
- `GET /demo/dto/nested?username=alice&contact[name]=张三&contact[phone]=13800000000`: 嵌套 DTO 从 `contact` 子数组装配; 缺少 `contact.name` 时返回 `422`, 错误键为 `contact.name`
- `GET /demo/dto/array?contacts[0][name]=张三&contacts[0][phone]=13800000000`: DTO 数组按索引子数组装配
- `GET /demo/dto/nested-response`: 嵌套响应 DTO 递归序列化
- `POST /demo/dto/scene/create`, JSON 正文 `{"user_name":"alice","token":"t","status":"open"}`: create 场景同时校验令牌与枚举状态
- `POST /demo/dto/scene/update`, JSON 正文 `{"user_name":"alice"}`: update 场景跳过令牌校验
- `POST /demo/dto/source?from_get=Q`, JSON 正文 `{"from_post":"P"}`: 类级只读查询串, `from_post` 字段单独读表单体
- `POST /demo/dto/upload`, `multipart/form-data`, 文件字段 `file`: 上传文件装配, 校验数据为文件数量
- `GET /demo/dto/model?user_name=alice&age=20&status=1&token=ignored`: 请求 DTO 通过 `#[MapFrom('user_name')]` 与 `#[MapTo('name')]` 映射后转为 `app\demo\model\User` 实例(未保存), 响应 DTO 通过 `#[MapFrom('name')]` 读取并输出; `token` 不在模型 `$fillable` 中, 不进入模型属性

源码见 `AdminService/app/demo/controller/DtoDemo.php` 与 `AdminService/app/demo/dto/`。

\
\
\
[<返回类型](返回类型) | [错误处理>](错误处理)
