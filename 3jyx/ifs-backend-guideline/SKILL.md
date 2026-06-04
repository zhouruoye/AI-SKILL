---
name: backend-dev-convention
description: Java Spring Boot后端开发规范指南。仅适用于使用 com.paut.ifs:ifs-sdk-parent 作为父项目的项目（如 financial、ifs-platform、tender-mgt、workflow 等）。当用户需要编写Java后端代码、创建新模块、设计API接口、编写Service/Mapper/Entity类、设计数据库表结构、编写SQL语句，或询问项目代码规范时使用此skill。确保代码风格与现有项目保持一致，包括命名规范、注释规范、分层架构、数据库设计规范等。
---

# Java Spring Boot后端开发规范

> ⚠️ **作用范围限制**: 本规范仅适用于使用 `com.paut.ifs:ifs-sdk-parent` 作为父项目的项目。请在使用前检查项目的 pom.xml 文件，确认父项目为 `ifs-sdk-parent`。

本规范基于当前项目的实际代码风格总结，用于指导新代码的编写，确保与现有代码库保持一致。

## 技术栈

- **框架**: Spring Boot + Spring Cloud Alibaba
- **持久层**: MyBatis
- **服务注册**: Nacos
- **缓存**: Redis
- **消息队列**: RocketMQ
- **搜索引擎**: Elasticsearch
- **构建工具**: Maven
- **Java版本**: JDK 8+

## 项目分层结构

```
project-name/
├── project-name-api/          # API层 - Controller接口定义
├── project-name-business/     # 业务层 - Service业务逻辑
├── project-name-contract/     # 契约层 - DTO/Enum/接口定义
├── project-name-job/          # 定时任务模块
└── project-name-integration/  # 集成层 - 外部系统对接
```

## 命名规范

### 类命名
- **Controller**: `{模块}Controller`，如 `PaymentMgtController`
- **Service**: `{模块}Service`，如 `PaymentMerchantService`
- **Mapper**: `{模块}Mapper`，如 `PaymentMerchantMapper`
- **Entity**: `{模块}Entity`，如 `PaymentMerchantEntity`
- **SearchEntity**: `{模块}SearchEntity`，用于查询条件封装
- **Enum**: `{模块}Enum`，如 `PaymentOrderPayTypeEnum`
- **DTO**: `{模块}DTO` 或 `{模块}ReqDTO`/`{模块}RespDTO`

### 方法命名
- 查询: `select{实体}By{条件}`, `search{模块}List`, `get{模块}`
- 新增: `insert{实体}`, `create{模块}`
- 修改: `update{实体}`
- 删除: `delete{实体}By{条件}`
- 计数: `search{模块}Count`, `count{模块}`

### 变量命名
- 常量: `UPPER_SNAKE_CASE`，如 `MERCHANT_KEY`
- 成员变量: `camelCase`，如 `paymentMerchantMapper`
- 局部变量: `camelCase`，如 `searchEntity`

## 代码风格

### 注解使用

**Controller层**:
```java
@Slf4j
@RestController
@Validated
@Api(tags = "模块名称")
@RequestMapping("v1/{模块路径}/")
public class XxxController {

    @Autowired
    private XxxService xxxService;

    @Auth(value = {AuthKeyConstant.XXX})
    @ApiOperation(value = "操作描述", notes = "操作描述")
    @PostMapping("/action")
    public ReturnType actionMethod(@NotNull @RequestBody XxxEntity entity) {
        // 业务逻辑
    }
}
```

**Service层**:
```java
@Service
@Slf4j
public class XxxService {

    @Autowired
    private XxxMapper xxxMapper;

    /**
     * 方法描述
     *
     * @param param 参数说明
     * @return 返回值说明
     */
    public ReturnType method(param) {
        // 业务逻辑
    }
}
```

**Mapper层**:
```java
@Repository
public interface XxxMapper {

    /**
     * 方法描述
     *
     * @param param 参数说明
     * @return 返回值说明
     */
    ReturnType selectXxxByProperty(XxxSearchEntity searchEntity);
}
```

**Entity层**:
```java
@Data
public class XxxEntity extends BaseEntity {

    /**
     * 字段描述
     */
    private String fieldName;
}
```

**Enum层**:
```java
@JsonSerialize(using = CustomerIntegerEnumSerializer.class)
@JsonDeserialize(using = JSONUtil.CustomerIntegerEnumDeserializer.class)
public enum XxxEnum implements BaseEnum {
    /**
     * 枚举值描述
     */
    VALUE(1, "描述");

    XxxEnum(Integer value, String desc) {
        this.value = value;
        this.desc = desc;
    }

    private Integer value;
    private String desc;

    @Override
    public Integer getValue() {
        return value;
    }

    @Override
    public String getDesc() {
        return desc;
    }

    public static XxxEnum getByValue(Integer value) {
        if (value == null) {
            return null;
        }
        for (XxxEnum e : XxxEnum.values()) {
            if (e.value.equals(value)) {
                return e;
            }
        }
        return null;
    }
}
```

### 注释规范

**类注释**:
```java
/**
 * 类功能描述
 *
 * @author : 作者名
 * @date : 2024/01/01
 * @time : 下午3:32
 */
```

**方法注释**:
```java
/**
 * 方法功能描述
 *
 * @param param1 参数1描述
 * @param param2 参数2描述
 * @return 返回值描述
 */
```

**字段注释**:
```java
/**
 * 字段功能描述
 */
private String fieldName;
```

### Lombok注解
- `@Data`: 用于Entity类，自动生成getter/setter
- `@Slf4j`: 用于需要日志的类
- `@Builder`: 用于构建器模式
- `@NoArgsConstructor`/`@AllArgsConstructor`: 按需使用

## Controller开发规范

### 接口设计
- RESTful风格设计
- URL使用小写字母和连字符
- 版本号放在URL前缀: `/v1/xxx`
- 使用HTTP方法区分操作: GET查询, POST新增/复杂查询, PUT修改, DELETE删除

### 参数处理
- 查询参数使用 `@RequestParam`
- 路径参数使用 `@PathVariable`
- 请求体使用 `@RequestBody`
- 使用 `@Validated` 进行参数校验
- 必填参数添加 `@NotNull` 注解

### 返回值
- 查询单个对象: 直接返回实体或Optional
- 查询列表: 返回 `List<Entity>`
- 分页查询: 返回 `PageResponse<Entity>`
- 新增/修改/删除: 返回 `void` 或操作结果

### 权限控制
- 使用 `@Auth` 注解进行权限控制
- 权限常量定义在 `AuthKeyConstant` 或各模块的 `XxxAuthConstant` 中

## Service开发规范

### 业务逻辑
- 业务逻辑放在Service层，Controller只做参数校验和结果封装
- 复杂业务逻辑拆分为多个私有方法
- 使用 `AssertUtil` 进行业务校验
- 异常使用 `BusinessException` 抛出

### 缓存使用
- 使用Guava Cache进行本地缓存
- 缓存过期时间根据业务场景设置
- 缓存key使用常量定义

### 日志记录
- 使用 `@LogRecord` 注解记录业务操作日志
- 使用 `RecordLogUtil` 记录详细日志信息

## Mapper开发规范

### SQL映射
- 使用MyBatis注解方式定义SQL
- 复杂SQL放在XML映射文件中
- 查询方法命名: `select{实体}By{条件}`, `search{模块}List`
- 新增方法命名: `insert{实体}`
- 修改方法命名: `update{实体}`
- 删除方法命名: `delete{实体}By{条件}`

### 参数处理
- 单个参数使用 `@Param` 注解
- 多个参数封装为SearchEntity

## 数据库建表规范

### 表名规范
- 表名使用小写字母和下划线: `{模块}_{功能描述}`
- 例如: `payment_merchant`, `kyb_lu_loan_order`
- 多租户表可添加租户前缀: `zc_{业务}_{表名}`

### 字段命名
- 字段名使用小写字母和下划线: `{功能}_{类型}`
- 常用字段命名:
  - 主键: `sys_no` (BIGINT)
  - 外键: `{关联表}_sys_no`
  - 状态: `common_status`
  - 创建信息: `in_user_sys_no`, `in_user_name`, `in_date`
  - 编辑信息: `edit_user_sys_no`, `edit_user_name`, `edit_date`
  - 租户: `tenant_code`

### 必备字段（每个表必须包含）
```sql
sys_no              BIGINT          NOT NULL COMMENT '系统编号' PRIMARY KEY,
in_user_sys_no      BIGINT          NOT NULL COMMENT '创建用户id',
in_user_name        VARCHAR(50)     NOT NULL COMMENT '创建用户名',
in_date             DATETIME(3)     NOT NULL DEFAULT CURRENT_TIMESTAMP(3) COMMENT '创建时间',
edit_user_sys_no    BIGINT          NOT NULL COMMENT '编辑用户id',
edit_user_name      VARCHAR(50)     NOT NULL COMMENT '编辑用户名',
edit_date           DATETIME(3)     NOT NULL DEFAULT CURRENT_TIMESTAMP(3) COMMENT '编辑时间',
common_status       INT             NOT NULL DEFAULT 1 COMMENT '系统状态:0=无效,1=正常,-999=删除'
```

### 数据类型选择
- **主键/外键**: `BIGINT(20)`
- **状态/类型**: `TINYINT(4)` 或 `INT`
- **金额**: `DECIMAL(20, 4)`
- **利率/费率**: `DECIMAL(8, 6)`
- **短文本**: `VARCHAR(50)`
- **中等文本**: `VARCHAR(100)` - `VARCHAR(200)`
- **长文本**: `VARCHAR(500)` 或 `TEXT`
- **时间**: `DATETIME(3)` (带毫秒精度)
- **布尔值**: `BIT(1)` 或 `TINYINT(1)`
- **编号/编码**: `VARCHAR(50)` - `VARCHAR(100)`

### 建表模板
```sql
CREATE TABLE {数据库名}.{表名} (
    sys_no              BIGINT          NOT NULL COMMENT '系统编号',
    -- 业务字段 --
    business_field      VARCHAR(100)    NOT NULL COMMENT '业务字段描述',
    
    -- 公共字段 --
    in_user_sys_no      BIGINT          NOT NULL COMMENT '创建用户id',
    in_user_name        VARCHAR(50)     NOT NULL COMMENT '创建用户名',
    in_date             DATETIME(3)     NOT NULL DEFAULT CURRENT_TIMESTAMP(3) COMMENT '创建时间',
    edit_user_sys_no    BIGINT          NOT NULL COMMENT '编辑用户id',
    edit_user_name      VARCHAR(50)     NOT NULL COMMENT '编辑用户名',
    edit_date           DATETIME(3)     NOT NULL DEFAULT CURRENT_TIMESTAMP(3) COMMENT '编辑时间',
    common_status       INT             NOT NULL DEFAULT 1 COMMENT '系统状态:0=无效,1=正常,-999=删除',
    tenant_code         VARCHAR(10)     DEFAULT 'pazc' NOT NULL COMMENT '租户代码',
    
    PRIMARY KEY (sys_no) USING BTREE,
    KEY idx_{字段名} ({字段名}) USING BTREE
) ENGINE = InnoDB
  DEFAULT CHARSET = utf8mb4 
  COMMENT = '表注释';
```

### 索引规范
- 主键索引: `PRIMARY KEY (sys_no) USING BTREE`
- 普通索引: `KEY idx_{字段名} ({字段名}) USING BTREE`
- 唯一索引: `UNIQUE KEY udx_{字段名} ({字段1}, {字段2}) USING BTREE`
- 索引命名: `idx_` 前缀 + 字段名, 唯一索引 `udx_` 前缀

### DDL文件规范
- 文件命名: `ddl_{序号}_{数据库名}.{表名}.sql`
- 例如: `ddl_01_zc_financial_db.payment_merchant.sql`
- 修改表结构: `ddl_{序号}_{数据库名}.{表名}-alter.sql`
- 文件位置: `doc/sql/{feature分支名}/`

### 修改表结构规范
```sql
-- 添加字段
ALTER TABLE `{数据库名}.{表名}`
    ADD COLUMN `{字段名}` {类型} {是否可空} DEFAULT {默认值} COMMENT '{字段注释}';

-- 修改字段
ALTER TABLE `{数据库名}.{表名}`
    MODIFY COLUMN `{字段名}` {新类型} {是否可空} DEFAULT {默认值} COMMENT '{字段注释}';

-- 添加索引
CREATE INDEX `idx_{字段名}` ON `{表名}` (`{字段名}`);

-- 添加唯一索引
CREATE UNIQUE INDEX `udx_{字段名}` ON `{表名}` (`{字段1}`, `{字段2}`);
```

## 测试规范

### 测试基类
- 继承 `BaseTest` 基类
- 使用 `@SpringBootTest` + `@RunWith(SpringRunner.class)`
- 使用 `MockMvc` 进行API测试

### 测试方法
- 测试方法使用 `@Test` 注解
- 方法名以 `test` 开头或描述测试场景
- 使用 `Assert` 进行断言

## Checkstyle规则

- 文件长度不超过2500行
- 每行不超过250个字符
- 方法不超过100行
- 避免使用 `*` 导入
- 类和方法必须有Javadoc注释
- 常量使用大写命名
- 包名全小写

## 常用工具类

- `AssertUtil`: 业务校验工具
- `JSONUtil`: JSON序列化/反序列化
- `UserUtil`: 用户信息工具
- `RecordLogUtil`: 日志记录工具
- `PageUtil`: 分页处理工具
- `IdGeneratorService`: ID生成服务

## 示例代码

### Controller示例
```java
@Slf4j
@RestController
@Validated
@Api(tags = "支付配置")
@RequestMapping("v1/financing/payment/mgt/")
public class PaymentMgtController {

    @Autowired
    private PaymentMerchantService paymentMerchantService;

    @Auth(value = AuthKeyConstant.FINANCIAL_PAY_METHOD_CONFIG_MGT)
    @ApiOperation(value = "获取商户配置", notes = "获取商户配置")
    @GetMapping("/getAllMerchants")
    public List<PaymentMerchantEntity> getAllMerchants(@RequestParam(required = false) String tenantCode) {
        if (StringUtils.isNotEmpty(tenantCode)) {
            ZcApplicationContext.setCurrentTenantCode(tenantCode);
        }
        return paymentMerchantService.getAllPaymentMerchantList();
    }
}
```

### Service示例
```java
@Service
@Slf4j
public class PaymentMerchantService {

    @Autowired
    private PaymentMerchantMapper paymentMerchantMapper;

    private Cache<String, List<PaymentMerchantEntity>> cache;

    @PostConstruct
    public void init() {
        cache = CacheBuilder.newBuilder()
                .expireAfterWrite(1, TimeUnit.MINUTES)
                .build();
    }

    /**
     * 获取所有商户列表
     *
     * @return 商户列表
     */
    public List<PaymentMerchantEntity> getAllPaymentMerchantList() {
        try {
            List<PaymentMerchantEntity> dataList = cache.get(getCacheKey(), this::getPaymentMerchantsFromDB);
            return dataList == null ? EMPTY : dataList;
        } catch (ExecutionException e) {
            log.error("load payment config error ", e);
        }
        return EMPTY;
    }
}
```
