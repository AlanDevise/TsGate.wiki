[Home](https://github.com/AlanDevise/TsGate/wiki/Home) · [GitHub](https://github.com/AlanDevise/TsGate)

[English](https://github.com/AlanDevise/TsGate/wiki/EN-Upgrades-and-Migration) | [简体中文](https://github.com/AlanDevise/TsGate/wiki/ZH-Upgrades-and-Migration)

## Explicit backend activation migration

All three backends are disabled by default. Configure the chosen backend directly in `application.yml` and explicitly set its `enable` flag to `true`. No `spring.profiles.active` option or `enable: false` entries for other backends are required. Missing or false flags keep a backend inactive even when connection settings are present. Applications that previously relied on connection-only activation must add the enable flag before upgrading. Spring profiles are optional application configuration tools, not a TsGate requirement.

## Database and component upgrades

Database servers, official Java clients and TsGate have independent versions. Do not automatically update client dependencies whenever a database release appears, or copy the server version number into the component version.

1. Read the official release notes and migration guide. Check changes to protocols, authentication, SQL dialects, data types, batch-write error semantics and the Java baseline.
2. Pin the new client and Docker image versions on an upgrade branch. When rebuilding TsGate, update `iotdb.version` for IoTDB; consuming applications instead use the artifact-level dependency override described below. For InfluxDB 3, update `influxdb3-java.version` and review Arrow / Netty / gRPC / OkHttp / Jackson. For InfluxDB 1.x, update its `influxdb-java` dependency and review OkHttp / Jackson. Inspect the final dependency tree.
3. Test both the current minimum supported server and the target server: writes/queries, native clients, pagination counts, nulls and precision, partial batch failures, recovery after disconnect, concurrent closure, DST windows and row/byte limits. Then run the documented JDK / Boot consumer matrix.
4. Adapt SQL or protocol changes in the backend module first. Retaining an old-version branch or adding capability detection requires tests against both versions. If old-version support cannot be maintained, explicitly raise the baseline and document migration steps in both Wiki languages.
5. Choose the component version using the table below, keeping the seven JAR modules and the standalone BOM aligned. Update compatibility, dependency examples, configuration and change history in both Wiki languages, together with both repository overview READMEs, before release. Retain older artifacts, validate application upgrades in an independent environment and prepare a rollback.

| Component version | When to use it | Example |
|---|---|---|
| PATCH `2.0.x` | Fix preserving supported contracts, or a fully compatible dependency security patch verified by regression tests | Fixing a leaked result handle |
| MINOR `2.x.0` | Backward-compatible features, optional settings, additional supported servers or a lower Java baseline | Adding configurable query protection |
| MAJOR `3.0.0` | Incompatible public API/behavior changes, backend removal or a higher minimum Java / Boot / server version | Requiring Java 21 or dropping IoTDB 2.0.10 |

Even an upstream client PATCH release can affect SQL, memory or runtime dependencies. Select the TsGate version according to actual compatibility rather than mechanically copying upstream versioning.

## GitHub namespace migration

The Maven groupId is now `io.github.alandevise`, selected for the maintainer's `AlanDevise` GitHub identity. Update the parent, `tsgate-bom` import and TsGate dependency groupIds from `com.alandevise.tsdb` to `io.github.alandevise`; artifact names and the working version `2.0.0` are unchanged. All nine POMs (parent, BOM and seven JAR modules) use the new coordinates. Java packages remain `com.alandevise.tsdb.*`, so this Maven change does not require Java import changes. Existing private consumers must update their POMs and rebuild; no relocation artifact is published under the old groupId.

## Approved correctness and lifecycle changes

- Strict cursors use backend physical-column identity consistently. InfluxDB 3 preserves case; IoTDB unquoted columns normalize to lowercase. Pass `nextCursor` unchanged. Missing result cursor columns fail with `QUERY_ERROR`; invalid input cursor keys/order fail with `ARGUMENT_ERROR`. Restart pagination instead of reusing manually altered legacy cursor keys.
- IoTDB cursor time conversion rejects fractional, non-finite and out-of-range numbers before SQL execution. Exact integral values such as `1.0` remain accepted. Correct any input that previously depended on silent truncation.
- IoTDB now follows `NEW -> READY -> CLOSED`: repeated init preserves the exposed pool proxy; failed init can be retried; close is terminal and waits for adapter operations. Replace the former `close() -> init()` pattern with a new adapter/context. Native session callers still coordinate their own operations with shutdown.
- Default aggregate aliases use `Locale.ROOT`; explicit aliases are unchanged. Map result classes are limited to Map, LinkedHashMap, HashMap and TreeMap; unsupported Map types fail before querying, including empty results. TreeMap provides key ordering rather than result-column ordering.

These correctness fixes tighten previously permissive behavior. The default SPI method `normalizeColumnIdentifier` preserves case; backend implementations with folding rules can override it. It does not raise the Java or client baseline. See the current verification entry for actual tested combinations, not the historical counts below.

## TG API name migration

The application-facing annotations and query entry points now use the TsGate `TG` prefix. The following six public types are renamed without deprecated aliases or compatibility wrappers:

| Previous type | Current type | Unchanged package |
|---|---|---|
| `TSDBMeasurement` | `TGMeasurement` | `com.alandevise.tsdb.annotation` |
| `TSDBTime` | `TGTime` | `com.alandevise.tsdb.annotation` |
| `TSDBTag` | `TGTag` | `com.alandevise.tsdb.annotation` |
| `TSDBField` | `TGField` | `com.alandevise.tsdb.annotation` |
| `TSDBTemplate` | `TGTemplate` | `com.alandevise.tsdb.core` |
| `TSDBQueryBuilder<T>` | `TGQueryBuilder<T>` | `com.alandevise.tsdb.core` |

Update annotation usages, imports, field/parameter/return types, constructors, generic declarations and class literals. For example, `import com.alandevise.tsdb.annotation.TSDBMeasurement` becomes `import com.alandevise.tsdb.annotation.TGMeasurement`; `@TSDBMeasurement("telemetry")` becomes `@TGMeasurement("telemetry")`. The annotation attributes and query operations retain their existing meaning. `TGTemplate.query(...)` returns a `TGQueryBuilder<T>`; the new types are not available under a new `com.alandevise.tg` package.

The starters' default template bean name changes from **`tsdbTemplate` to `tgTemplate`**, with no old-name alias. Update `@Resource(name = "tsdbTemplate")`, `@Qualifier("tsdbTemplate")`, bean-name lookups and configuration references. A bare `@Resource` may select by field/property name, so rename such injection points to `tgTemplate` or specify the new name explicitly. Ordinary type-based `@Autowired` injection must use `TGTemplate`; the examples also use `tgTemplate` as the variable name. Keep the `javax.annotation.Resource` or `jakarta.annotation.Resource` import appropriate for the application's Spring generation; this API rename does not change that namespace.

For application-owned template configuration, change the factory return type and constructor to `TGTemplate`. Rename a factory previously named `tsdbTemplate` to `tgTemplate` if it should follow the starter's default name, or retain an explicitly chosen application name and update its injection points consistently. An application-provided `TGTemplate` still makes the starter back off by type. The standard factory shape is:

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

This is a **source- and binary-incompatible API rename**. Recompile all affected consumer modules, annotated POJO libraries and wrappers against the new types; replacing the TsGate JAR beneath already compiled consumers is insufficient. Review reflective class-name references and any packaged old entity classes as well. Do not keep old and new TsGate artifacts together to emulate an alias. Cleanly rebuild and reinstall the aligned modules when refreshing a local artifact cache.

The API rename itself preserved Maven coordinates and the seven module versions; the later namespace migration is documented above. YAML `tsdb.*` prefixes and other public models/SPI retain their existing names, including `TSDBAdapter`, `TSDBRecord`, `TSDBQuery` and `TSDBException`. The renamed API is part of version **2.0.0**. If the old API has already been formally released, including through a private artifact repository, a subsequent release must treat this as a breaking change and raise the MAJOR version rather than only PATCH. Historical test reports retain their original names, counts and source snapshots; see the [validation page](https://github.com/AlanDevise/TsGate/wiki/EN-Compatibility-and-Validation) for current regression results.

## Selecting the IoTDB Java SDK version

TsGate's default official `org.apache.iotdb:iotdb-session` SDK is **2.0.11**. This client version is independent of the server version and TsGate's component version. See the exact completed checks on [Compatibility and validation](https://github.com/AlanDevise/TsGate/wiki/EN-Compatibility-and-Validation); upgrading the SDK alone does not certify every older or future server.

IoTDB's official [Java Native API guide](https://iotdb.apache.org/UserGuide/latest-Table/API/Programming-Java-Native-API_apache.html) recommends matching client and server versions and warns that a newer client can fail against an older server. The older-server checks here are TsGate's specific tested combinations, not a general compatibility endorsement from Apache IoTDB.

When rebuilding **TsGate itself**, its parent POM's `iotdb.version` controls the SDK. For a business application that only depends on the starter, declaring an unrelated `<iotdb.version>` property in the application's POM does **not** replace the version already resolved by TsGate's dependency POM. Manage the actual artifact in the consuming application's `dependencyManagement` instead. The following example pins 2.0.11; replace the application-owned property value with another exact SDK release only after testing it:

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

Inspect the final graph in the business application, not only this repository:

```bash
mvn dependency:tree -Dverbose '-Dincludes=org.apache.iotdb:*,org.apache.tsfile:*,org.apache.thrift:*'
mvn help:effective-pom
```

Ensure `iotdb-session` resolves to the selected version and inspect its `isession`, RPC, Thrift and TSFile dependencies, including omitted/conflicting entries. Start from the dependency versions declared by that SDK's official POM; an application BOM or a nearer dependency can still override them. If such a conflict requires managing another artifact, use the version required for that artifact by the selected SDK. **Do not assign the SDK number to every IoTDB-family or TSFile artifact**: TSFile and other dependencies have their own release numbers. The standalone `tsgate-bom` manages the default `iotdb-session` version; it deliberately lets the selected SDK supply its matching family, so overriding the SDK still requires this check. Maven's [dependency-management rules](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#dependency-management) explain the consumer override.

The dependency graphs checked for this change illustrate why those versions must not be flattened:

| Official Java SDK | IoTDB SDK family | `org.apache.tsfile:tsfile` / `common` | `org.apache.thrift:libthrift` |
|---|---|---|---|
| 2.0.10 | 2.0.10 | 2.3.1 | 0.14.1 |
| 2.0.11 | 2.0.11 | 2.4.0 | 0.23.0 |

The resolved 2.0.11 graph also contains `org.apache.thrift:libthrift:0.23.0`. The archived graph is `.local-test/2026-09-29-iotdb-sdk-upgrade/dependency-tree.log`. These are the inspected combinations, not a rule that future SDKs must use these same transitive versions.

The only additional consumer SDK override validated in this change is **2.0.10**, with the same TsGate JAR compiled against 2.0.11: on server 2.0.10, each setting passed 12 rows in one Tablet, Spring property binding and closure. This is a bounded consumer check, not full regression certification of that SDK. Do not copy the server version into the SDK property: older SDKs such as **2.0.5** lack the `enableIoTDBRpcCompression` builder method now required by this adapter and cannot be substituted directly without implementation changes and validation.

Keep Java 17 and the documented Spring Boot baseline, verify table-model API and runtime linkage, and rerun writes/queries, native pool usage, pagination, error semantics and lifecycle cases. Include a single actual Tablet with at least 10 rows for both relevant RPC-compression settings; tiny batches alone do not exercise the compatibility boundary. For an older incompatible server such as 2.0.2, explicitly set `tsdb.iotdb.table.rpc-compression-enabled: false` as shown in [Configuration](https://github.com/AlanDevise/TsGate/wiki/EN-Configuration). Disabling Tablet RPC encoding is not a general guarantee that the server implements all APIs or SQL used by the adapter.

## Selecting the InfluxDB 3 strict-cursor SQL strategy

The default `tsdb.influxdb.strict-cursor-sql: or` retains existing SQL. For Core 3.0.0 / 3.0.3, explicitly configure `union-all` to use strict-cursor continuation; see [Configuration](https://github.com/AlanDevise/TsGate/wiki/EN-Configuration#influxdb-3-strict-cursor-sql-strategy) and the exact [server/strategy matrix](https://github.com/AlanDevise/TsGate/wiki/EN-Compatibility-and-Validation). Omitted or blank configuration retains `or`; nonblank invalid values fail Spring binding. The adapter captures this setting at construction. There is no server-version probe, automatic fallback or HTTP 500 retry, and native SQL is never rewritten by the switch.

Before changing strategies or upgrading a server, regress both first and subsequent pages with equal timestamps, multiple tags, FIELD-first ordering, mixed directions, explicit projections, business filters and cursor/time-range boundaries. Check page contents and termination, not merely HTTP success. Retain row-limit, response-byte and invalid-cursor checks. Strict cursors combined with aggregation are rejected in `union-all` mode; ordinary aggregation retains its existing behavior.

UNION branches use the same business filters and mutually exclusive lexicographic comparisons, followed by one outer sort and page limit. Branches proven empty by the cursor time and explicit `timeRange` / `startTime` / `endTime` bounds are omitted; this does not analyze arbitrary filter expressions or rewrite native SQL. Up to one branch per completed cursor key can increase scans and sorting; assess realistic data volumes and time ranges before selecting this mode for newer servers that already support `or`. A client dependency upgrade is not required to select the SQL strategy. Passing one server/strategy combination does not certify other releases, other products such as Enterprise, or all native SQL.

## 2.0.0 changes and migration

- Added standalone `tsgate-bom` dependency management, committed test sources and CI configuration. Added unsigned release-artifact and guarded Central release profiles, developer/SCM metadata, source/Javadoc packaging and bundled license notices. Javadoc generation uses delombok and corrected heading nesting. The cursor, lifecycle and result-type fixes are described above.

- Renamed the four POJO annotations to `TGMeasurement`, `TGTime`, `TGTag` and `TGField`, and the application API to `TGTemplate` / `TGQueryBuilder`. The default Spring template bean is `tgTemplate`. There are no old-name aliases: update imports, consumers and name-based injection, then recompile. Packages, Maven coordinates, YAML prefixes and other models/SPI retain their names. See [TG API name migration](https://github.com/AlanDevise/TsGate/wiki/EN-Upgrades-and-Migration#tg-api-name-migration).

- Updated the default IoTDB Java SDK from 2.0.10 to 2.0.11 and added `tsdb.iotdb.table.rpc-compression-enabled`, defaulting to `true`. Existing applications may omit the setting; older incompatible servers such as 2.0.2 require explicit `false`. It controls Tablet RPC payload encoding, not Thrift transport or disk compression, and applies to both initial and replacement pools. SDK/server/compression combinations are certified only by the specific completed tests listed in the compatibility guide.

- Added `tsdb.influxdb.strict-cursor-sql: or|union-all`, defaulting to `or`. Explicit `union-all` changes only structured strict-cursor continuation SQL, preserving key completion, ordering, one-row probing and row/byte limits. The first detail page and other query APIs retain existing behavior; strict cursors combined with aggregation are rejected in UNION mode. No version detection or automatic query retry is added. Core 3.0.0 / 3.0.3 passed 39 Docker cases each with the explicit UNION strategy; Core 3.10.0 / 3.11.5 passed 67 each across both strategies. Those counts include expected legacy-OR errors, as detailed in the compatibility guide; they do not certify all 3.x releases. Historical OR failures remain documented separately from the new validation.

- Expanded the English Javadoc in `tsgate-influxdb1` for constructors, lifecycle, borrowed native clients, write outcomes, query limits and configuration defaults/units. This documentation update does not change runtime behavior or the validated compatibility matrix.

- The brand, repository and startup banner are now TsGate; Maven modules use `tsgate-*`. Added an independent InfluxDB 1.13.1 adapter/starter and extended verified IoTDB server compatibility to 2.0.11.
- Lowered the Java compile/runtime baseline from 25 to 17 and the Spring Boot build baseline from 4.1.0 to 2.7.18, retaining cross-version consumer validation and using no preview syntax.
- Invalid numeric text, integer overflow and invalid boolean text no longer convert silently. Applications relying on erroneous default values now receive explicit exceptions and must correct their data or result types.
- Added native-query row limits and streaming InfluxDB response-byte limits. Calls relying on unbounded results must paginate or explicitly adjust limits.
- InfluxDB initialization is idempotent and retryable after failure. Closure is terminal and waits for operations already inside the adapter; create a new instance after close.
- IoTDB / InfluxDB 3 regional day windows follow the actual local calendar. Regional zones require a time range; sub-day windows crossing offset changes are explicitly rejected. InfluxDB 1.x does not support regional calendar-day windows, and all its window queries require explicit start and end times.
- All three backends now use `tsdb` when `database` is omitted. IoTDB gains this default, and both InfluxDB backends replace the former `cloud_platform` default. Applications retaining their existing database must explicitly configure the relevant `database` property; this change does not migrate data. IoTDB / InfluxDB 1.x still require the target database to exist, and explicitly blank settings still fail validation.
- Starter activation now requires explicit `enable: true`; missing flags and connection-only configuration remain inactive. This replaces the earlier implicit activation rule. When upgrading, add the true flag to the selected backend in `application.yml`. Other backends need no false flags. Multiple true flags and invalid flag values still fail configuration.
- Production Javadoc and comments are in English. The repository keeps English `README.md` and Chinese `README.zh-CN.md` as synchronized project overviews and architecture introductions. Complete usage documentation is maintained in the English and Chinese Wiki pages, with counterpart links on every topic. These remain the only Markdown files in the source repository. The Wiki is maintained in its separate documentation repository. Portable test sources are committed; local execution artifacts, credentials, assessment reports and AGENTS.md remain ignored.
- Project-owned code uses Apache License 2.0, with the copyright attribution retained in `NOTICE`. The logo keeps the main icon and TsGate wordmark and removes the two secondary icons beneath them.
- Terminal closure, query limits and regional-window prerequisites change existing call behavior, so this initial snapshot uses version 2.0.0 (the original implementation was 1.0.0). Regress application calls against these changes before use.

## License

Project-owned code is licensed under the [Apache License 2.0](https://github.com/AlanDevise/TsGate/blob/main/LICENSE); copyright attribution is retained in [NOTICE](https://github.com/AlanDevise/TsGate/blob/main/NOTICE). Use, modification and distribution are subject to the license terms. Third-party dependencies retain their own licenses. The standard text comes from the [Apache Software Foundation](https://www.apache.org/licenses/LICENSE-2.0.txt).

Documentation maintenance covers both repository overview READMEs and both Wiki languages. Keep API behavior, configuration, limits, error semantics, compatibility, upgrades, examples and change history synchronized with adapter changes. See [testing and publishing](https://github.com/AlanDevise/TsGate/wiki/EN-Testing-and-Publishing) for test and release commands.

---

← [Compatibility, validation and readiness](https://github.com/AlanDevise/TsGate/wiki/EN-Compatibility-and-Validation)
