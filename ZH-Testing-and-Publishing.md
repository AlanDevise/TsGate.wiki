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

[CI 工作流](https://github.com/AlanDevise/TsGate/actions/workflows/ci.yml)在匹配的源码改动和 Pull Request 上执行 JDK 17 / Boot 2.7.18、JDK 21 / Boot 3.5.14、JDK 25 / Boot 4.1.0 三个单测组合，Java 17 同时构建并检查无签名发行制品。工作流使用只读仓库权限、固定 action 提交及七天报告保留期。代表版本 Docker 回归通过 `workflow_dispatch` 手动选择 `run_docker=true` 执行。

[已验证的源码快照](https://github.com/AlanDevise/TsGate/commit/fa09048b2858d270279eef35acee489d590adb35)在 [GitHub Actions](https://github.com/AlanDevise/TsGate/actions/runs/36565383568) 中通过三个单测组合及 Java 17 无签名制品检查。本地验证通过**每个组合 638 项单测及 111 项 Docker 集成测试**，失败、错误和跳过均为零。该次远端运行未请求 Docker，数据库证据来自本地执行。测试通过不代表制品已发布到 Central。

## 构建发行制品

使用 JDK 17 和 Maven 3.9+：

```bash
mvn -Prelease-artifacts clean verify
```

无签名构建生成二进制、源码和 Javadoc JAR 各七个，包含 LICENSE/NOTICE 材料，另有父 POM 与独立 BOM POM。Javadoc 从 delombok 后的源码生成，使自动生成的公共成员具有有效文档链接。普通 JAR 和源码附件只包含生产材料，不包含测试类、夹具凭据或本地报告。

## 发布到 Maven Central

`central-release` profile 增加 PGP 签名和 Central Portal 发布插件，默认通过 `central.skipPublishing=true` 禁止上传，并使用 `autoPublish=false`。上传、通过 Portal 验证和正式发布是不同步骤。

上传前配置以下材料：

- Central Portal 账号及已验证的 `io.github.alandevise` 命名空间，该命名空间对应维护者的 GitHub 身份。[命名空间验证](https://central.sonatype.org/register/namespace/)
- Maven settings 中 id 为 `central` 的 server 及 Portal 发布 token。已入库的 `.mvn/central-settings.xml.example` 引用 `CENTRAL_TOKEN_USERNAME` 与 `CENTRAL_TOKEN_PASSWORD`，真实 token 不得提交到 Git。Portal 发布 token 与 GitHub token 不同。[Portal token](https://central.sonatype.org/publish/generate-portal-token/)
- 维护者控制的 PGP 签名密钥及可获取的公钥，私钥及口令存放在本地安全存储或 CI Secrets。[签名要求](https://central.sonatype.org/publish/requirements/gpg/)
- 最终坐标/版本、开发者与 SCM 元数据、完整父 POM/BOM/模块制品、源码/Javadoc、签名及校验和。[Central 要求](https://central.sonatype.org/publish/requirements/)

上述材料配置完成后，使用选定的 Maven settings 文件上传签名构建：

```bash
mvn -s /path/to/settings.xml -Pcentral-release clean deploy \
  -Dcentral.skipPublishing=false
```

`autoPublish=false` 使验证通过的部署留在 Portal 等待手动发布。为发行记录对应源码提交及部署结果，不覆盖已发布的版本。离线执行或 `skipPublishing=true` 均不上传，无签名诊断构建也不满足 Central 签名要求。参见 [Central Maven 插件](https://central.sonatype.org/publish/publish-portal-maven/)。

### TsGate 2.0.0 上传验证

`2.0.0` 签名制品已于 2026 年 9 月 29 日通过 Central Portal 校验，状态为 `VALIDATED`，等待正式发布。发行构建通过 638 项单测；上传包包含九个模块（父 POM、BOM 和七个 JAR 模块），30 份制品签名及四种校验和均已独立验证。包内不含凭据或私钥。

公钥指纹：`D7FB5E1158537706FB2023D62DCFFB6B26BE7EB5`。RSA4096 签名密钥有效至 2028 年 9 月 28 日 UTC，可从 [Ubuntu keyserver 获取公钥](https://keyserver.ubuntu.com/pks/lookup?op=get&search=0xD7FB5E1158537706FB2023D62DCFFB6B26BE7EB5)验证发行签名。
