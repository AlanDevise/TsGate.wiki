[Project repository](https://github.com/AlanDevise/TsGate) · [English overview](https://github.com/AlanDevise/TsGate/blob/main/README.md) · [中文项目介绍](https://github.com/AlanDevise/TsGate/blob/main/README.zh-CN.md)

## TsGate documentation · 使用文档

TsGate is a Java 17 time-series database adapter for Spring Boot, with `TGTemplate` / `TGQueryBuilder`, four `TG*` POJO annotations and independent IoTDB, InfluxDB 3 and InfluxDB 1.x starters. The repository READMEs introduce the project and its architecture; this Wiki contains the complete bilingual usage guide.

TsGate 是面向 Spring Boot 的 Java 17 时序数据库适配组件，提供 `TGTemplate` / `TGQueryBuilder`、四个 `TG*` POJO 注解及独立的 IoTDB、InfluxDB 3、InfluxDB 1.x starter。仓库 README 保留项目介绍与架构设计，Wiki 提供完整的中英文使用说明。

## Documentation map · 文档目录

| English | 简体中文 |
|---|---|
| [Overview](https://github.com/AlanDevise/TsGate/wiki/EN-Overview) | [项目概览](https://github.com/AlanDevise/TsGate/wiki/ZH-Overview) |
| [Getting started](https://github.com/AlanDevise/TsGate/wiki/EN-Getting-Started) | [开始使用](https://github.com/AlanDevise/TsGate/wiki/ZH-Getting-Started) |
| [Configuration and database selection](https://github.com/AlanDevise/TsGate/wiki/EN-Configuration) | [配置与数据库选择](https://github.com/AlanDevise/TsGate/wiki/ZH-Configuration) |
| [Writes, models and errors](https://github.com/AlanDevise/TsGate/wiki/EN-Writes-and-Errors) | [写入、模型与错误处理](https://github.com/AlanDevise/TsGate/wiki/ZH-Writes-and-Errors) |
| [Fluent queries and aggregation](https://github.com/AlanDevise/TsGate/wiki/EN-Queries) | [链式查询与聚合](https://github.com/AlanDevise/TsGate/wiki/ZH-Queries) |
| [Pagination and native queries](https://github.com/AlanDevise/TsGate/wiki/EN-Pagination-and-Native-Queries) | [分页与原生查询](https://github.com/AlanDevise/TsGate/wiki/ZH-Pagination-and-Native-Queries) |
| [Mapping and backend limits](https://github.com/AlanDevise/TsGate/wiki/EN-Mapping-and-Backend-Limits) | [结果映射与后端边界](https://github.com/AlanDevise/TsGate/wiki/ZH-Mapping-and-Backend-Limits) |
| [Compatibility, validation and readiness](https://github.com/AlanDevise/TsGate/wiki/EN-Compatibility-and-Validation) | [兼容性、验证与成熟度](https://github.com/AlanDevise/TsGate/wiki/ZH-Compatibility-and-Validation) |
| [Upgrades, migration and licensing](https://github.com/AlanDevise/TsGate/wiki/EN-Upgrades-and-Migration) | [升级、迁移与许可证](https://github.com/AlanDevise/TsGate/wiki/ZH-Upgrades-and-Migration) |
| [Testing and publishing](https://github.com/AlanDevise/TsGate/wiki/EN-Testing-and-Publishing) | [测试与发布](https://github.com/AlanDevise/TsGate/wiki/ZH-Testing-and-Publishing) |

## Choose a database · 配置业务数据库

All three backends are disabled by default. Configure the chosen backend directly in `application.yml` and explicitly set its `enable` flag to `true`. No `spring.profiles.active` option or `enable: false` entries for other backends are required. Missing or false flags keep a backend inactive even when connection settings are present. The default database is `tsdb`. Business applications can override it in YAML through `tsdb.iotdb.database`, `tsdb.influxdb.database` or `tsdb.influxdb1.database`, according to the active backend. See [configuration in English](https://github.com/AlanDevise/TsGate/wiki/EN-Configuration) for override priority, blank-value behavior and complete examples.

三个后端默认关闭。业务直接在 `application.yml` 中填写连接参数，并将所需后端的 `enable` 显式设为 `true`；无需配置 `spring.profiles.active`，也无需为其他后端填写 `enable: false`。省略 `enable` 或设置为 `false` 均不启用，即使保留了连接参数。默认数据库为 `tsdb`；业务侧可根据当前后端，在 YAML 中通过 `tsdb.iotdb.database`、`tsdb.influxdb.database` 或 `tsdb.influxdb1.database` 修改。配置优先级、空值规则和完整示例见[中文配置说明](https://github.com/AlanDevise/TsGate/wiki/ZH-Configuration)。

## Compatibility scope · 兼容范围

The verified combinations include IoTDB table model **2.0.2** with explicit `tsdb.iotdb.table.rpc-compression-enabled=false`, and **2.0.10 / 2.0.11** with either setting; the default SDK is 2.0.11. InfluxDB 3 Core **3.0.0 / 3.0.3** requires explicit `tsdb.influxdb.strict-cursor-sql=union-all` for strict cursors; **3.10.0 / 3.11.5** has been tested with both strategies and retains default `or`. InfluxDB OSS **1.13.1** is also verified. These results do not certify untested releases, and the old Core OR failure remains documented. The [English validation page](https://github.com/AlanDevise/TsGate/wiki/EN-Compatibility-and-Validation) separates exact runtime/configuration checks from historical results.

已验证组合包括 IoTDB 表模型 **2.0.2**（须显式 `tsdb.iotdb.table.rpc-compression-enabled=false`）及 **2.0.10 / 2.0.11**（两种设置均通过），默认 SDK 为 2.0.11。InfluxDB 3 Core **3.0.0 / 3.0.3** 的严格游标须显式 `tsdb.influxdb.strict-cursor-sql=union-all`；**3.10.0 / 3.11.5** 两种策略均经过验证，默认仍为 `or`。另已验证 InfluxDB OSS **1.13.1**。上述结果不认证未测版本，旧 Core OR 失败证据仍保留。准确运行时/配置组合及历史结果分别见[中文验证说明](https://github.com/AlanDevise/TsGate/wiki/ZH-Compatibility-and-Validation)。

## Reading conventions · 阅读约定

Each topic has English/Chinese counterpart links, a shared sidebar and previous/next links. GitHub supplies each page's top-level title; the content uses level-two sections and level-three subsections.

每个主题提供中英文对应页面跳转、公共侧边目录和上一页 / 下一页。页面一级标题由 GitHub 提供，正文使用二级主标题和三级子标题。
