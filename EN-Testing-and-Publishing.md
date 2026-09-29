[Home](https://github.com/AlanDevise/TsGate/wiki/Home) · [GitHub](https://github.com/AlanDevise/TsGate)

[English](https://github.com/AlanDevise/TsGate/wiki/EN-Testing-and-Publishing) | [简体中文](https://github.com/AlanDevise/TsGate/wiki/ZH-Testing-and-Publishing)

## Running tests

Portable test sources and reusable configuration are committed under each module's `src/test/`. Local reports, machine-specific fixtures and credentials remain ignored under `.local-test/`. Run from the repository root with Java 17+, Maven 3.9+ and Python 3; Docker is required for integration tests:

```bash
python3 tsgate-core/src/test/scripts/run-tests.py unit --spring-boot 2.7.18
python3 tsgate-core/src/test/scripts/run-tests.py unit --spring-boot 2.7.18 --release-artifacts
python3 tsgate-core/src/test/scripts/run-tests.py docker --spring-boot 2.7.18
```

Select the JDK with `JAVA_HOME`. Use `--offline --maven-repo /path/to/cache` with a complete dependency cache, or `--pull never` to reuse existing database images. Reports are written to a fresh `.local-test/ci/` directory; `--output` can select another new directory. See [compatibility and validation](https://github.com/AlanDevise/TsGate/wiki/EN-Compatibility-and-Validation) for exact database versions, runtime combinations and test boundaries.

### GitHub Actions

[The CI workflow](https://github.com/AlanDevise/TsGate/actions/workflows/ci.yml) runs JDK 17 / Boot 2.7.18, JDK 21 / Boot 3.5.14 and JDK 25 / Boot 4.1.0 unit combinations on matching source changes and pull requests. All jobs select the `temurin` distribution. The Java 17 release job verifies that the runtime reports `java.vendor = Eclipse Adoptium` and `java.specification.version = 17`, runs the artifact verifier's regression tests, and builds and inspects unsigned release artifacts, including generated third-party license materials. The workflow uses read-only repository permissions, pinned action revisions and seven-day report retention. Run representative Docker regression manually with `workflow_dispatch` and `run_docker=true`.

The [source snapshot `636e33b`](https://github.com/AlanDevise/TsGate/commit/636e33b4bf8ddb2de563509f89e7d97c9ea8a949) passed all three JDK / Spring Boot combinations in [GitHub Actions](https://github.com/AlanDevise/TsGate/actions/runs/36571265243), including the Temurin 17 toolchain check, 14 artifact-verifier regression tests and unsigned release artifact audit. This run did not request Docker; database regression evidence remains in the [compatibility guide](https://github.com/AlanDevise/TsGate/wiki/EN-Compatibility-and-Validation).

## Building release artifacts

Use Eclipse Temurin **17.0.14+7**, Maven 3.9+ and Python 3 for release builds. Select the Temurin installation explicitly so Maven and Javadoc use the same toolchain:

```bash
export JAVA_HOME=/path/to/temurin-17.0.14+7
export PATH="$JAVA_HOME/bin:$PATH"
java -version
mvn -version
mvn -Prelease-artifacts clean verify
python3 scripts/verify-release-artifacts.py --project-root . \
  --output .local-test/release-artifacts.json
```

This selects the distribution used to produce release attachments; the library's Java 17 baseline remains unchanged. The unsigned build generates seven binary JARs, seven source JARs and seven Javadoc JARs, including LICENSE/NOTICE materials, plus the parent and standalone BOM POMs. Javadoc uses delomboked sources so generated public members have working links. Ordinary JARs and source attachments contain production material and exclude test classes, fixture credentials and local reports.

Keep the Javadoc generator's `legal/` directory and the copyright/license headers on generated JavaScript and stylesheet resources. Those third-party materials retain their own licenses; TsGate's Apache-2.0 `LICENSE` and `NOTICE` cover project-owned code. The artifact verifier checks all 21 JARs, including required third-party Javadoc license files, and rejects Oracle proprietary/confidential or OTN license markers. Do not remove notices or rewrite license headers to make a failing artifact pass; rebuild it with the selected Temurin toolchain.

## Publishing to Maven Central

The `central-release` profile adds PGP signing and the Central Portal publishing plugin. It keeps uploads disabled by default with `central.skipPublishing=true` and uses `autoPublish=false`. Uploading, passing Portal validation and publishing a release are separate steps.

Before uploading, configure:

- A Central Portal account with the verified `io.github.alandevise` namespace. The namespace corresponds to the maintainer's GitHub identity. [Namespace verification](https://central.sonatype.org/register/namespace/)
- Portal publishing-token credentials in a Maven settings server whose id is `central`. The checked-in `.mvn/central-settings.xml.example` references `CENTRAL_TOKEN_USERNAME` and `CENTRAL_TOKEN_PASSWORD`; keep actual token values outside Git. Portal publishing tokens differ from GitHub tokens. [Portal tokens](https://central.sonatype.org/publish/generate-portal-token/)
- A maintainer-controlled PGP signing key and retrievable public key. Keep private key material and passphrases in secure local storage or CI secrets. [Signing requirements](https://central.sonatype.org/publish/requirements/gpg/)
- Final coordinates/version, developer and SCM metadata, the complete parent/BOM/module artifacts, source/Javadoc attachments, signatures and checksums. [Central requirements](https://central.sonatype.org/publish/requirements/)

With those prerequisites configured and the same Temurin 17 toolchain selected, build and inspect the signed release before uploading. The first command retains the default `central.skipPublishing=true`:

```bash
mvn -s /path/to/settings.xml -Pcentral-release clean verify
python3 scripts/verify-release-artifacts.py --project-root . \
  --output .local-test/signed-release-artifacts.json

mvn -s /path/to/settings.xml -Pcentral-release deploy \
  -Dcentral.skipPublishing=false
```

`autoPublish=false` uses a user-managed deployment and leaves a validated deployment in the Portal for manual publication. Record the source commit and deployment outcome for the release. When replacing an unpublished deployment, retain its identifier in local records, upload and validate the rebuilt and re-signed bundle, then remove the superseded pending deployment from the Portal. Do not overwrite an already published version. An offline invocation or `skipPublishing=true` does not upload, and unsigned diagnostic builds do not satisfy Central's signing requirements. See [the Central Maven plugin](https://central.sonatype.org/publish/publish-portal-maven/).

### TsGate 2.0.0 upload verification

The replacement `2.0.0` bundle was rebuilt and signed with Eclipse Temurin **17.0.14+7** on September 29, 2026. The clean release build passed **638 unit tests**, with zero failures, errors or skips. All **21 JARs** passed the project-license and generated-resource audit. Each Javadoc JAR retains all five generator-provided notice files under `legal/`: `LICENSE`, `ADDITIONAL_LICENSE_INFO`, `ASSEMBLY_EXCEPTION`, `jquery.md` and `jqueryUI.md`. These preserve the OpenJDK GPLv2 with Classpath Exception and the applicable third-party MIT notices. All 28 Oracle proprietary/OTN markers present in the original artifacts are absent from the replacement bundle.

The bundle contains nine modules (the parent, BOM and seven JAR modules). All **30 PGP signatures** and **four checksum types** were independently verified. Its 78 compiled classes, 45 Java source files and nine POMs are byte-for-byte identical to the preceding upload; the rebuild does not change adapter behavior or dependencies.

TsGate **2.0.0 is published to Maven Central**. Deployment `8e8970f0-14c9-4e5c-97af-3ed9270bce57` reached **`PUBLISHED`** after manual publication on September 29, 2026. All nine POMs and the core JAR were downloaded from the public repository and their SHA-256 hashes matched the signed upload. [Published BOM](https://repo.maven.apache.org/maven2/io/github/alandevise/tsgate-bom/2.0.0/tsgate-bom-2.0.0.pom).

Public signing-key fingerprint: `D7FB5E1158537706FB2023D62DCFFB6B26BE7EB5`. The RSA4096 signing key expires on September 28, 2028 UTC. Retrieve the [public key from Ubuntu keyserver](https://keyserver.ubuntu.com/pks/lookup?op=get&search=0xD7FB5E1158537706FB2023D62DCFFB6B26BE7EB5) to verify release signatures.
