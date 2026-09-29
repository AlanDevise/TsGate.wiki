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

[The CI workflow](https://github.com/AlanDevise/TsGate/actions/workflows/ci.yml) runs JDK 17 / Boot 2.7.18, JDK 21 / Boot 3.5.14 and JDK 25 / Boot 4.1.0 unit combinations on matching source changes and pull requests. Java 17 also builds and inspects unsigned release artifacts. The workflow uses read-only repository permissions, pinned action revisions and seven-day report retention. Run representative Docker regression manually with `workflow_dispatch` and `run_docker=true`.

The [validated source snapshot](https://github.com/AlanDevise/TsGate/commit/fa09048b2858d270279eef35acee489d590adb35) passed all three combinations and the Java 17 unsigned artifact audit in [GitHub Actions](https://github.com/AlanDevise/TsGate/actions/runs/36565383568). Local validation passed **638 unit cases per combination and 111 Docker integration cases**, with zero failures, errors or skips. That remote run did not request Docker; its database evidence comes from local execution. Test success does not establish that an artifact has been published to Central.

## Building release artifacts

Run with JDK 17 and Maven 3.9+:

```bash
mvn -Prelease-artifacts clean verify
```

The unsigned build generates seven binary JARs, seven source JARs and seven Javadoc JARs, including LICENSE/NOTICE materials, plus the parent and standalone BOM POMs. Javadoc uses delomboked sources so generated public members have working links. Ordinary JARs and source attachments contain production material and exclude test classes, fixture credentials and local reports.

## Publishing to Maven Central

The `central-release` profile adds PGP signing and the Central Portal publishing plugin. It keeps uploads disabled by default with `central.skipPublishing=true` and uses `autoPublish=false`. Uploading, passing Portal validation and publishing a release are separate steps.

Before uploading, configure:

- A Central Portal account with the verified `io.github.alandevise` namespace. The namespace corresponds to the maintainer's GitHub identity. [Namespace verification](https://central.sonatype.org/register/namespace/)
- Portal publishing-token credentials in a Maven settings server whose id is `central`. The checked-in `.mvn/central-settings.xml.example` references `CENTRAL_TOKEN_USERNAME` and `CENTRAL_TOKEN_PASSWORD`; keep actual token values outside Git. Portal publishing tokens differ from GitHub tokens. [Portal tokens](https://central.sonatype.org/publish/generate-portal-token/)
- A maintainer-controlled PGP signing key and retrievable public key. Keep private key material and passphrases in secure local storage or CI secrets. [Signing requirements](https://central.sonatype.org/publish/requirements/gpg/)
- Final coordinates/version, developer and SCM metadata, the complete parent/BOM/module artifacts, source/Javadoc attachments, signatures and checksums. [Central requirements](https://central.sonatype.org/publish/requirements/)

With those prerequisites configured, upload the signed build using the selected Maven settings file:

```bash
mvn -s /path/to/settings.xml -Pcentral-release clean deploy \
  -Dcentral.skipPublishing=false
```

`autoPublish=false` leaves a validated deployment in the Portal for manual publication. Record the source commit and deployment outcome for the release; do not overwrite an already published version. An offline invocation or `skipPublishing=true` does not upload, and unsigned diagnostic builds do not satisfy Central's signing requirements. See [the Central Maven plugin](https://central.sonatype.org/publish/publish-portal-maven/).

### TsGate 2.0.0 upload verification

The signed `2.0.0` upload passed Central Portal validation on September 29, 2026 and is in `VALIDATED` state, awaiting publication. The release build passed 638 unit tests. The uploaded bundle contains nine modules (the parent, BOM and seven JAR modules); all 30 artifact signatures and four checksum types were independently verified. No credentials or private keys are included.

Public signing-key fingerprint: `D7FB5E1158537706FB2023D62DCFFB6B26BE7EB5`. The RSA4096 signing key expires on September 28, 2028 UTC. Retrieve the [public key from Ubuntu keyserver](https://keyserver.ubuntu.com/pks/lookup?op=get&search=0xD7FB5E1158537706FB2023D62DCFFB6B26BE7EB5) to verify release signatures.
