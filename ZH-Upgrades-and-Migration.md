[Home](https://github.com/AlanDevise/TsGate/wiki/Home) · [GitHub](https://github.com/AlanDevise/TsGate)

[English](https://github.com/AlanDevise/TsGate/wiki/EN-Upgrades-and-Migration) | [简体中文](https://github.com/AlanDevise/TsGate/wiki/ZH-Upgrades-and-Migration)

## 显式启用迁移

三个后端默认关闭。业务直接在 `application.yml` 中填写连接参数，并将所需后端的 `enable` 显式设为 `true`；无需配置 `spring.profiles.active`，也无需为其他后端填写 `enable: false`。省略 `enable` 或设置为 `false` 均不启用，即使保留了连接参数。 之前依赖“仅有连接配置即可启用”的应用，升级时须补充 enable 开关。

## 数据库与组件升级

数据库服务端、官方 Java 客户端与 TsGate 是三套独立版本。不要随数据库官方发布自动更新依赖，也不要将服务端版本号直接作为组件版本号。

1. 阅读官方 release notes / migration guide，确认协议、认证、SQL 方言、类型、批量写入错误语义和 Java 基线的变化。
2. 在升级分支锁定新的客户端和 Docker 镜像版本；重新构建 TsGate 时 IoTDB 修改 `iotdb.version`；业务应用应采用下文的实际依赖坐标覆盖方式。InfluxDB 3 修改 `influxdb3-java.version` 并核对 Arrow / Netty / gRPC / OkHttp / Jackson；InfluxDB 1.x 更新其 `influxdb-java` 依赖并核对 OkHttp / Jackson。检查最终 dependency tree。
3. 同时验证当前最低支持服务端和计划升级服务端：写入/查询、原生客户端、分页计数、空值和精度、批次部分失败、连接断开恢复、关闭并发、DST 窗口及数量/字节限制。再执行[兼容性与验证](https://github.com/AlanDevise/TsGate/wiki/ZH-Compatibility-and-Validation)所列 JDK / Boot 消费者矩阵。
4. SQL 或协议变更优先在后端模块适配；保留旧版本分支或能力检测必须有双版本测试。若无法维持旧版支持，应明确提高最低版本，并在中英文 Wiki 中给出迁移步骤。
5. 按下表选组件版本，七个 JAR 模块及独立 BOM 的版本保持一致；同步更新中英文 Wiki 的兼容矩阵、依赖示例、配置与变更记录，以及两份仓库概览 README 后发布。保留旧制品，升级应用前在独立环境验证并准备回退。

| 组件版本 | 使用情形 | 例子 |
|---|---|---|
| PATCH `2.0.x` | 不改变受支持契约的修复，或经回归且完全兼容的依赖安全补丁 | 修复结果句柄泄漏 |
| MINOR `2.x.0` | 向后兼容的新功能、可选配置、增加服务端支持，或降低 Java 基线 | 新增可配置查询保护 |
| MAJOR `3.0.0` | 不兼容公共 API/行为变化，移除后端，或提高最低 Java / Boot / 服务端要求 | 要求 Java 21，移除 IoTDB 2.0.10 支持 |

上游客户端即使只升 PATCH，也可能影响 SQL、内存或运行时依赖；组件版本按实际兼容性决定，不机械照搬上游版本。

## GitHub 命名空间迁移

Maven groupId 改为 `io.github.alandevise`，对应维护者 `AlanDevise` 的 GitHub 身份。业务将 parent、`tsgate-bom` 导入和 TsGate 依赖的 groupId 从 `com.alandevise.tsdb` 改为 `io.github.alandevise`；artifact 名和工作版本 `2.0.0` 保持不变。父 POM、BOM 与七个 JAR 模块，共九个 POM 均采用新坐标。Java 包仍是 `com.alandevise.tsdb.*`，这次 Maven 迁移无需修改 Java import。已有私有消费者需调整 POM 后重新构建；旧 groupId 下不发布 relocation 制品。

## 已确认的正确性与生命周期调整

- 严格游标统一使用后端物理列身份。InfluxDB 3 保留大小写，IoTDB 非引号列名规范为小写；将 `nextCursor` 原样传回。结果缺少游标列报 `QUERY_ERROR`，输入游标键/排序不合法报 `ARGUMENT_ERROR`；不要继续复用手动修改大小写的旧游标，应从第一页重新开始。
- IoTDB 在发送 SQL 前拒绝有小数部分、非有限或超界的时间数值；`1.0` 等精确整数值仍可用。原先依赖静默截断的输入需要修正。
- IoTDB 统一采用 `NEW -> READY -> CLOSED`：重复 init 保留原生池代理，初始化失败可重试，close 为终态且等待适配层操作结束。将原来的 `close() -> init()` 改为创建新 adapter/上下文。原生 session 的直接调用仍需业务协调关闭。
- 默认聚合别名使用 `Locale.ROOT`，显式别名不变；Map 结果类型限定为 Map、LinkedHashMap、HashMap、TreeMap，其他 Map 类型在查询前即拒绝，空结果也校验。TreeMap 提供键排序，不承诺原结果列顺序。

这些正确性修复会收紧原先宽松的行为。SPI 默认方法 `normalizeColumnIdentifier` 保留大小写，有列名折叠规则的后端可以覆盖；Java 和客户端基线不提高。实际验证范围以本轮记录为准，不套用下方历史测试计数。

## TG API 名称迁移

面向业务的注解和查询入口统一采用 TsGate 的 `TG` 前缀。以下六个公共类型直接更名，不保留废弃别名或兼容包装：

| 原类型 | 新类型 | 保持不变的包路径 |
|---|---|---|
| `TSDBMeasurement` | `TGMeasurement` | `com.alandevise.tsdb.annotation` |
| `TSDBTime` | `TGTime` | `com.alandevise.tsdb.annotation` |
| `TSDBTag` | `TGTag` | `com.alandevise.tsdb.annotation` |
| `TSDBField` | `TGField` | `com.alandevise.tsdb.annotation` |
| `TSDBTemplate` | `TGTemplate` | `com.alandevise.tsdb.core` |
| `TSDBQueryBuilder<T>` | `TGQueryBuilder<T>` | `com.alandevise.tsdb.core` |

业务须更新注解使用、import、字段/参数/返回类型、构造调用、泛型声明和 class 引用。例如 `import com.alandevise.tsdb.annotation.TSDBMeasurement` 改为 `import com.alandevise.tsdb.annotation.TGMeasurement`，`@TSDBMeasurement("telemetry")` 改为 `@TGMeasurement("telemetry")`。注解参数和查询操作含义保持不变。`TGTemplate.query(...)` 返回 `TGQueryBuilder<T>`，包路径没有改成 `com.alandevise.tg`。

starter 默认模板 Bean 名从 **`tsdbTemplate` 改为 `tgTemplate`**，不提供旧名称别名。同步修改 `@Resource(name = "tsdbTemplate")`、`@Qualifier("tsdbTemplate")`、按名称取 Bean 及相关配置引用。未显式指定名称的 `@Resource` 可能按字段/属性名选择 Bean，因此这类注入点也应更名为 `tgTemplate` 或显式指定新名称。普通按类型 `@Autowired` 注入须改用 `TGTemplate`，示例变量统一为 `tgTemplate`。`Resource` 的 import 继续按业务 Spring 版本选择 `javax.annotation.Resource` 或 `jakarta.annotation.Resource`，本次 API 更名不改变该命名空间。

业务自定义模板 Bean 须把工厂返回类型和构造调用改为 `TGTemplate`。若原工厂方法名为 `tsdbTemplate`，并希望沿用 starter 的默认名称，应改为 `tgTemplate`；也可以保留业务显式自定义的名称，并让所有注入点与之保持一致。业务提供自己的 `TGTemplate` 后，starter 仍按类型退让，不会再创建一个模板。标准工厂形态如下：

```java
import com.alandevise.tsdb.core.TGTemplate;
import com.alandevise.tsdb.adapter.TSDBAdapter;
import com.alandevise.tsdb.metadata.TSDBMetadataResolver;
import org.springframework.context.annotation.Bean;

@Bean
TGTemplate tgTemplate(TSDBAdapter adapter, TSDBMetadataResolver metadataResolver) {
    return new TGTemplate(adapter, metadataResolver);
}
```

这是**源码和二进制不兼容的 API 更名**。所有受影响的消费者模块、带注解 POJO 的公共库及业务封装都须对照新类型重新编译，不能只替换 TsGate JAR 而继续使用旧版已编译代码。反射字符串中的类名及打包的旧实体类也须检查。不要同时保留新旧 TsGate 制品来模拟兼容别名；更新本地制品缓存时，应清理构建产物并重新构建、安装版本一致的模块。

API 更名本身保留了 Maven 坐标和七个模块版本；后续命名空间迁移另见上文。YAML `tsdb.*` 前缀及其他公共模型/SPI 名称均保持不变，包括 `TSDBAdapter`、`TSDBRecord`、`TSDBQuery`、`TSDBException`。更名后的 API 属于 **2.0.0** 版本。若旧 API 已经正式发布（包括通过私有制品库发布），后续发布应按破坏性变更提升 MAJOR，不能只升 PATCH。历史测试报告保留原名称、计数与源码快照，当前回归结果见[兼容性与验证](https://github.com/AlanDevise/TsGate/wiki/ZH-Compatibility-and-Validation)。

## 选择 IoTDB Java SDK 版本

TsGate 默认使用官方 `org.apache.iotdb:iotdb-session` SDK **2.0.11**。客户端版本、数据库服务端版本和 TsGate 组件版本分别管理。准确的已完成验证见[兼容性与验证](https://github.com/AlanDevise/TsGate/wiki/ZH-Compatibility-and-Validation)；仅升级 SDK 不代表覆盖所有旧服务端或未来版本。

IoTDB 官方 [Java 原生接口指南](https://iotdb.apache.org/zh/UserGuide/latest-Table/API/Programming-Java-Native-API_apache.html) 建议客户端与服务端版本匹配，并提醒高版本客户端连接低版本服务端存在兼容风险。这里连接旧服务端的实测是 TsGate 的特定组合验证，不是 Apache IoTDB 对该类组合的全面兼容背书。

**重新构建 TsGate 本身**时，其父 POM 的 `iotdb.version` 控制 SDK。对于只引入 starter 的业务应用，单独在业务 POM 中声明同名 `<iotdb.version>` 属性，**不会**替换 TsGate 依赖 POM 已解析的版本。应在业务应用的 `dependencyManagement` 中管理实际依赖坐标。下面示例锁定 2.0.11；应用自有版本属性可以改为其他精确 SDK 版本，但必须先完成兼容测试：

```xml
<properties>
    <app.iotdb-sdk.version>2.0.11</app.iotdb-sdk.version>
</properties>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.apache.iotdb</groupId>
            <artifactId>iotdb-session</artifactId>
            <version>${app.iotdb-sdk.version}</version>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>io.github.alandevise</groupId>
        <artifactId>tsgate-iotdb-spring-boot-starter</artifactId>
        <version>2.0.0</version>
    </dependency>
</dependencies>
```

在业务项目内检查最终依赖图，而不只是检查本仓库：

```bash
mvn dependency:tree -Dverbose '-Dincludes=org.apache.iotdb:*,org.apache.tsfile:*,org.apache.thrift:*'
mvn help:effective-pom
```

确认 `iotdb-session` 实际解析为指定版本，并检查其 `isession`、RPC、Thrift 与 TSFile 依赖，以及被省略或冲突覆盖的条目。依赖组合应以所选 SDK 的官方 POM 为起点；业务 BOM 或路径更近的依赖仍可能覆盖这些版本。如果冲突要求显式管理其他制品，应采用所选 SDK 对该制品要求的版本。**不要把所有 IoTDB family 或 TSFile 制品都硬套成 SDK 的版本号**：TSFile 等依赖有独立的发布版本。独立的 `tsgate-bom` 管理默认 `iotdb-session` 版本，并刻意让所选 SDK 带入配套依赖，因此覆盖 SDK 后仍需核对依赖图。业务侧覆盖依据见 Maven [依赖管理规则](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#dependency-management)。

本次核对的依赖组合说明这些版本不能混为一个数字：

| 官方 Java SDK | IoTDB SDK family | `org.apache.tsfile:tsfile` / `common` | `org.apache.thrift:libthrift` |
|---|---|---|---|
| 2.0.10 | 2.0.10 | 2.3.1 | 0.14.1 |
| 2.0.11 | 2.0.11 | 2.4.0 | 0.23.0 |

2.0.11 的实际依赖图还包含 `org.apache.thrift:libthrift:0.23.0`；归档见 `.local-test/2026-09-29-iotdb-sdk-upgrade/dependency-tree.log`。这些是本次已核对的组合，不代表未来 SDK 的传递依赖也应固定使用这些版本。

本次额外验证过的消费者 SDK 覆盖版本只有 **2.0.10**，使用同一份按 2.0.11 编译的 TsGate JAR；连接服务端 2.0.10 时，两种设置分别通过单 Tablet 12 行、Spring 属性绑定与关闭。这是限定范围的消费者验证，不是该 SDK 的全量回归认证。不要直接把服务端版本填入 SDK 属性：例如更早的 SDK **2.0.5** 不具备本适配器现已调用的 `enableIoTDBRpcCompression` builder 方法，不能直接替换，须另行调整实现并验证。

保持 Java 17 和已声明的 Spring Boot 基线，确认表模型 API 与运行期链接，再回归写查、原生连接池、分页、错误语义和生命周期。相关 RPC 压缩开关验证必须包含一个实际 Tablet 至少 10 行的用例，小批量不足以覆盖兼容边界。2.0.2 等不兼容旧服务端应按[配置说明](https://github.com/AlanDevise/TsGate/wiki/ZH-Configuration)显式设置 `tsdb.iotdb.table.rpc-compression-enabled: false`；关闭 Tablet RPC 编码并不等于旧服务端实现了适配层使用的全部 API 或 SQL。

## 选择 InfluxDB 3 严格游标 SQL 策略

默认 `tsdb.influxdb.strict-cursor-sql: or` 保留既有 SQL。在 Core 3.0.0 / 3.0.3 上使用严格游标续页时，显式配置 `union-all`；配置示例见[配置说明](https://github.com/AlanDevise/TsGate/wiki/ZH-Configuration#influxdb-3-严格游标-sql-策略)，准确组合见[服务端/策略矩阵](https://github.com/AlanDevise/TsGate/wiki/ZH-Compatibility-and-Validation)。省略或空白配置仍使用 `or`，非空白的非法值会导致 Spring 绑定失败。adapter 在构造时确定策略，不探测服务端版本，不自动降级或在 HTTP 500 后重试，该开关也不改写原生 SQL。

切换策略或升级服务端前，应回归第一页及后续页，覆盖相同时间戳、多 tag、FIELD 优先、混合方向、显式选列、业务过滤及游标/时间范围边界。核对逐页内容和终止条件，不能只检查 HTTP 成功。保留行数、响应字节和无效游标测试。`union-all` 模式拒绝严格游标与聚合组合，普通聚合行为不变。

UNION 各分支携带相同业务条件，使用互斥的字典序比较，再统一做外层排序和分页。能够由游标时间与显式 `timeRange` / `startTime` / `endTime` 边界证明为空的分支会被省略，但不分析任意过滤表达式或改写原生 SQL。补齐后的每个游标键最多产生一个分支，可能增加扫描和排序；在已经支持 `or` 的新版服务端上启用前，应评估真实数据量与时间范围。切换 SQL 策略不要求升级客户端依赖。某个服务端/策略组合通过，不代表其他版本、Enterprise 等其他产品或所有原生 SQL 都得到认证。

## 2.0.0 变更与迁移注意

- 新增独立 `tsgate-bom`、已入库测试源码及 CI 配置；补充无签名发行制品 profile、带保护的 Central 发布 profile、开发者/SCM 元数据、源码/Javadoc 包和许可证材料。Javadoc 构建使用 delombok 并修正标题层级；游标、生命周期与结果类型修复见上文。

- 四个 POJO 注解更名为 `TGMeasurement`、`TGTime`、`TGTag`、`TGField`，业务 API 更名为 `TGTemplate` / `TGQueryBuilder`，Spring 模板默认 Bean 名为 `tgTemplate`。不保留旧名称别名，须更新 import、消费者代码和按名称注入后重新编译。包路径、Maven 坐标、YAML 前缀及其他模型/SPI 名称不变，详见[TG API 名称迁移](https://github.com/AlanDevise/TsGate/wiki/ZH-Upgrades-and-Migration#tg-api-名称迁移)。

- 默认 IoTDB Java SDK 从 2.0.10 升级为 2.0.11，并新增 `tsdb.iotdb.table.rpc-compression-enabled`，默认 `true`。一般应用可省略该设置；2.0.2 等不兼容旧服务端须显式设为 `false`。该参数控制 Tablet RPC 载荷编码，不是 Thrift 传输或磁盘压缩，初始池和替换池均使用它。SDK/服务端/开关组合仅以兼容指南列出的具体已完成测试认证。

- 新增 `tsdb.influxdb.strict-cursor-sql: or|union-all`，默认 `or`。显式 `union-all` 仅改变结构化严格游标续页 SQL，保留键补齐、排序、单行探测与行数/字节上限。明细第一页和其他查询 API 保持原有行为；UNION 模式拒绝严格游标与聚合组合。不增加版本探测或自动查询重试，Core 3.0.0 / 3.0.3 显式 UNION 分别通过 39 项 Docker 测试；Core 3.10.0 / 3.11.5 两种策略各合计通过 67 项。其中包含预期的旧 OR 错误，详见兼容指南，不能认证所有 3.x 版本。旧 OR 失败证据与新验证分别保留。

- 补充 `tsgate-influxdb1` 的简明英文 Javadoc，覆盖构造方法、生命周期、借用原生客户端、写入结果、查询限制及配置默认值/单位。本次文档补充不改变运行行为或已验证兼容矩阵。

- 品牌、仓库名、启动 banner 统一为 TsGate；Maven 模块采用 `tsgate-*` 命名。新增独立 InfluxDB 1.13.1 adapter / starter，IoTDB 服务端兼容扩展到 2.0.11。
- Java 编译/运行基线从 25 降为 17，Spring Boot 构建基线从 4.1.0 降为 2.7.18，保留跨版本消费者验证；无预览语法。
- 修复非法数字、整数越界和非法 boolean 的静默转换；之前依赖错误默认值的业务现在会收到明确异常，应修复数据或承接类型。
- 新增原生 SQL 行数保护和 InfluxDB 流式响应字节保护；以前依赖无界大结果的调用需要分页或显式调整限额。
- InfluxDB 初始化幂等、失败可重试、关闭终态并等待适配层在途操作；关闭后应创建新实例。
- IoTDB / InfluxDB 3 的地区时区日窗口遵循实际本地日历；地区时区要求时间范围，跨偏移变化的小时等窗口明确拒绝。InfluxDB 1.x 暂不支持地区自然日窗口，且所有窗口查询都要求显式起止时间。
- 三个后端在未配置 `database` 时统一使用 `tsdb`；IoTDB 新增此默认值，两个 InfluxDB 后端的原默认值 `cloud_platform` 改为 `tsdb`。继续使用原数据库的应用须显式配置对应的 `database`；本变更不会自动迁移数据。IoTDB / InfluxDB 1.x 仍须提前创建目标数据库，显式空值仍会校验失败。
- starter 改为仅在显式 `enable: true` 时启用；省略开关或只配置连接信息均保持关闭，替代此前的隐式启用规则。升级时在 `application.yml` 中为所选后端补充 true；其他后端无需填写 false。多个 true 或非法开关仍报配置错误。
- 所有生产代码 Javadoc / 注释为英文。仓库中的英文 `README.md` 和中文 `README.zh-CN.md` 保留同步的项目介绍与架构概览；完整使用说明放在中英文 Wiki 页面，各主题提供对应语言跳转。源码仓库仍只发布这两份 Markdown；Wiki 在独立文档仓库中维护。可移植测试源码已入库；本地运行产物、凭据、评估报告和 AGENTS.md 继续忽略。
- 项目自有代码采用 Apache License 2.0，版权归属保留于 `NOTICE`；Logo 保留主图标和 TsGate 字标，移除下方的两个辅助图标。
- 关闭终态、查询上限和地区窗口前提会改变既有调用行为，因此本初始化快照版本为 2.0.0（原实现为 1.0.0）；使用前须按上述变化回归业务调用。

## 许可证

项目自有代码采用 [Apache License 2.0](https://github.com/AlanDevise/TsGate/blob/main/LICENSE)，版权归属见 [NOTICE](https://github.com/AlanDevise/TsGate/blob/main/NOTICE)。使用、修改和分发须遵守许可证条款；第三方依赖仍遵循各自许可证。标准文本来自 [Apache Software Foundation](https://www.apache.org/licenses/LICENSE-2.0.txt)。

文档维护同时覆盖两份仓库概览 README 和中英文 Wiki。适配层代码变化时，API 行为、配置、限制、错误语义、兼容性、升级、示例及变更记录必须保持同步。测试和发行命令见[测试与发布](https://github.com/AlanDevise/TsGate/wiki/ZH-Testing-and-Publishing)。

---

← [兼容性、验证与成熟度](https://github.com/AlanDevise/TsGate/wiki/ZH-Compatibility-and-Validation)
