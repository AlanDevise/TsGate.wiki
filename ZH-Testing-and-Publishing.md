[Home](https://github.com/AlanDevise/TsGate/wiki/Home) · [GitHub](https://github.com/AlanDevise/TsGate)

[English](https://github.com/AlanDevise/TsGate/wiki/EN-Testing-and-Publishing) | [简体中文](https://github.com/AlanDevise/TsGate/wiki/ZH-Testing-and-Publishing)

## 运行测试

可移植测试源码和可复用配置已纳入各模块 `src/test/`。本地报告、机器专属夹具及凭据保留在 Git 忽略的 `.local-test/` 中。准备 Java 17+、Maven 3.9+ 和 Python 3，在仓库根目录执行；集成测试另需 Docker：

```bash
python3 tsgate-core/src/test/scripts/run-tests.py unit --spring-boot 2.7.18
python3 tsgate-core/src/test/scripts/run-tests.py unit --spring-boot 2.7.18 --release-artifacts
python3 tsgate-core/src/test/scripts/run-tests.py docker --spring-boot 2.7.18
```

通过 `JAVA_HOME` 选择 JDK。依赖缓存齐全时可使用 `--offline --maven-repo /path/to/cache`，复用已有数据库镜像时可使用 `--pull never`。报告写入新建的 `.local-test/ci/` 子目录，也可用 `--output` 选择其他新的输出目录。准确数据库版本、运行时组合及验证边界见[兼容性与验证](https://github.com/AlanDevise/TsGate/wiki/ZH-Compatibility-and-Validation)。

### GitHub Actions

[CI 工作流](https://github.com/AlanDevise/TsGate/actions/workflows/ci.yml)在匹配的源码改动和 Pull Request 上执行 JDK 17 / Boot 2.7.18、JDK 21 / Boot 3.5.14、JDK 25 / Boot 4.1.0 三个单测组合。所有任务均选择 `temurin` 发行版。Java 17 发行任务检查运行时的 `java.vendor = Eclipse Adoptium` 和 `java.specification.version = 17`，执行制品检查脚本的回归测试，并构建和检查无签名发行制品，包括生成的第三方许可证材料。工作流使用只读仓库权限、固定 action 提交及七天报告保留期。代表版本 Docker 回归通过 `workflow_dispatch` 手动选择 `run_docker=true` 执行。

[源码快照 `636e33b`](https://github.com/AlanDevise/TsGate/commit/636e33b4bf8ddb2de563509f89e7d97c9ea8a949)已在 [GitHub Actions](https://github.com/AlanDevise/TsGate/actions/runs/36571265243) 中通过三个 JDK / Spring Boot 组合，包括 Temurin 17 工具链检查、14 项制品检查脚本回归测试及无签名发行制品检查。本次运行未请求 Docker，数据库回归证据另见[兼容性指南](https://github.com/AlanDevise/TsGate/wiki/ZH-Compatibility-and-Validation)。

## 构建发行制品

发行构建使用 Eclipse Temurin **17.0.14+7**、Maven 3.9+ 和 Python 3。显式选择 Temurin 安装目录，使 Maven 和 Javadoc 使用同一套工具链：

```bash
export JAVA_HOME=/path/to/temurin-17.0.14+7
export PATH="$JAVA_HOME/bin:$PATH"
java -version
mvn -version
mvn -Prelease-artifacts clean verify
python3 scripts/verify-release-artifacts.py --project-root . \
  --output .local-test/release-artifacts.json
```

这是生成发行附件时选择的 JDK 发行版，组件的 Java 17 基线保持不变。无签名构建生成二进制、源码和 Javadoc JAR 各七个，包含 LICENSE/NOTICE 材料，另有父 POM 与独立 BOM POM。Javadoc 从 delombok 后的源码生成，使自动生成的公共成员具有有效文档链接。普通 JAR 和源码附件只包含生产材料，不包含测试类、夹具凭据或本地报告。

保留 Javadoc 生成器提供的 `legal/` 目录，以及生成的 JavaScript 和样式资源中的版权、许可声明。这些第三方材料保留各自的许可证；TsGate 的 Apache-2.0 `LICENSE` 和 `NOTICE` 适用于项目自有代码。制品检查脚本检查全部 21 个 JAR，包括必需的第三方 Javadoc 许可证文件，并拒绝包含 Oracle 专有、保密或 OTN 许可标记的制品。检查失败时应使用指定的 Temurin 工具链重新构建，不应通过删除声明或改写许可头来使检查通过。

## 发布到 Maven Central

`central-release` profile 增加 PGP 签名和 Central Portal 发布插件，默认通过 `central.skipPublishing=true` 禁止上传，并使用 `autoPublish=false`。上传、通过 Portal 验证和正式发布是不同步骤。

上传前配置以下材料：

- Central Portal 账号及已验证的 `io.github.alandevise` 命名空间，该命名空间对应维护者的 GitHub 身份。[命名空间验证](https://central.sonatype.org/register/namespace/)
- Maven settings 中 id 为 `central` 的 server 及 Portal 发布 token。已入库的 `.mvn/central-settings.xml.example` 引用 `CENTRAL_TOKEN_USERNAME` 与 `CENTRAL_TOKEN_PASSWORD`，真实 token 不得提交到 Git。Portal 发布 token 与 GitHub token 不同。[Portal token](https://central.sonatype.org/publish/generate-portal-token/)
- 维护者控制的 PGP 签名密钥及可获取的公钥，私钥及口令存放在本地安全存储或 CI Secrets。[签名要求](https://central.sonatype.org/publish/requirements/gpg/)
- 最终坐标/版本、开发者与 SCM 元数据、完整父 POM/BOM/模块制品、源码/Javadoc、签名及校验和。[Central 要求](https://central.sonatype.org/publish/requirements/)

上述材料配置完成并选用同一套 Temurin 17 工具链后，先构建和检查签名制品，再上传。第一条命令保留默认的 `central.skipPublishing=true`：

```bash
mvn -s /path/to/settings.xml -Pcentral-release clean verify
python3 scripts/verify-release-artifacts.py --project-root . \
  --output .local-test/signed-release-artifacts.json

mvn -s /path/to/settings.xml -Pcentral-release deploy \
  -Dcentral.skipPublishing=false
```

`autoPublish=false` 使用由用户管理的部署，使验证通过的部署留在 Portal 等待手动发布。为发行记录对应源码提交及部署结果。替换尚未发布的部署时，先在本地记录中保留其标识，上传并验证重新构建、重新签名的包，再从 Portal 移除被替换的待发布部署。不覆盖已经发布的版本。离线执行或 `skipPublishing=true` 均不上传，无签名诊断构建也不满足 Central 签名要求。参见 [Central Maven 插件](https://central.sonatype.org/publish/publish-portal-maven/)。

### TsGate 2.0.0 上传验证

`2.0.0` 替换包于 2026 年 9 月 29 日使用 Eclipse Temurin **17.0.14+7** 重新构建并签名。清理后重新执行的发行构建通过 **638 项单测**，失败、错误和跳过均为零。全部 **21 个 JAR** 通过项目许可证和生成资源检查。每个 Javadoc JAR 均保留生成器提供的五份 `legal/` 文件：`LICENSE`、`ADDITIONAL_LICENSE_INFO`、`ASSEMBLY_EXCEPTION`、`jquery.md` 和 `jqueryUI.md`，保留 OpenJDK GPLv2 与 Classpath Exception，以及适用的第三方 MIT 声明。原始制品中的 28 处 Oracle 专有或 OTN 标记在替换包中均已消除。

上传包包含九个模块（父 POM、BOM 和七个 JAR 模块），全部 **30 份 PGP 签名**及**四种校验和**已独立验证。其中 78 个编译类、45 个 Java 源文件和九份 POM 与前次上传逐字节一致；本次重新构建未改变适配层行为或依赖。

TsGate **2.0.0 已正式发布到 Maven Central**。部署 `8e8970f0-14c9-4e5c-97af-3ed9270bce57` 于 2026 年 9 月 29 日经手动发布后进入 **`PUBLISHED`** 状态。九个 POM 和核心 JAR 均已从公共仓库下载，其 SHA-256 与签名上传包一致。[已发布的 BOM](https://repo.maven.apache.org/maven2/io/github/alandevise/tsgate-bom/2.0.0/tsgate-bom-2.0.0.pom)。

公钥指纹：`D7FB5E1158537706FB2023D62DCFFB6B26BE7EB5`。RSA4096 签名密钥有效至 2028 年 9 月 28 日 UTC，可从 [Ubuntu keyserver 获取公钥](https://keyserver.ubuntu.com/pks/lookup?op=get&search=0xD7FB5E1158537706FB2023D62DCFFB6B26BE7EB5)验证发行签名。
