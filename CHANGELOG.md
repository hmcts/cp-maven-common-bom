# Change Log

All notable changes to this project will be documented in this file, which follows the guidelines
on [Keep a CHANGELOG](http://keepachangelog.com/). This project adheres to
[Semantic Versioning](http://semver.org/).

## [Unreleased]

## [25.104.6] - 2026-12-14
### Changed
- Update the parent `maven-parent-pom` to 25.104.3, whose coveralls plugin now resolves its `jakarta.xml.bind-api`
  dependency (2.3.3)

## [25.104.5] - 2026-11-26
### Changed
- `com.sun.xml.bind:jaxb-impl` 2.3.1 → 4.0.6 and `com.sun.xml.bind:jaxb-core` 2.3.0.1 → 4.0.6, through the new
  `jakarta.jaxb-impl.version` property: the 2.3.x javax JAXB implementation was forced onto Jakarta stacks such as
  `jaxws-rt` 4. 4.0.6 matches `org.glassfish.jaxb:jaxb-runtime` in the platform common-bom. `jaxb.version` and
  `jaxb-core.version` are unchanged, because `javax.xml.bind:jaxb-api` still uses them
  ([PEG-3749](https://hmcts.atlassian.net/browse/PEG-3749))
### Security
- `guava` 33.5.0-jre → 33.8.0-jre: [CVE-2026-102554](https://www.cve.org/CVERecord?id=CVE-2026-102554) (High,
  uncontrolled memory allocation when deserialising `CompactHashMap` / `CompactHashSet` / `MapMakerInternalMap`)
  ([PEG-3749](https://hmcts.atlassian.net/browse/PEG-3749))
- `org.json:json` 20251224 → 20260814: [CVE-2026-59171](https://www.cve.org/CVERecord?id=CVE-2026-59171) (Moderate,
  `JSONTokener` resource exhaustion on unbounded numeric strings)
  ([PEG-3749](https://hmcts.atlassian.net/browse/PEG-3749))

## [25.104.4] - 2026-11-05
### Changed
- Hibernate ORM (`hibernate-core`, `hibernate-envers`, `hibernate-jpamodelgen`) 6.6.1.Final → 7.3.2.Final, the
  version WildFly 40.0.1 ships. Contexts use Hibernate `provided`, so they were compiled and tested on 6.6.1 but ran
  on 7.3.2.
- `hibernate-processor` is now managed too. Hibernate 7 renamed `hibernate-jpamodelgen` to `hibernate-processor`, and
  7.3.2 publishes the old name only as a relocation, so consumers should move to the new name.
- `hibernate-scan-jandex` is now managed. Hibernate 7 moved entity scanning into it, so without it a persistence
  unit's `<jar-file>` finds no entities.

## [25.104.3] - 2026-10-27
### Security
- `jackson` (core, databind, dataformat-csv/xml, datatype-*, module-parameter-names, datatype-jakarta-jsonp)
  2.21.5 → 2.21.8: [CVE-2026-89425](https://www.cve.org/CVERecord?id=CVE-2026-89425),
  [CVE-2026-89407](https://www.cve.org/CVERecord?id=CVE-2026-89407),
  [CVE-2026-91777](https://www.cve.org/CVERecord?id=CVE-2026-91777),
  [CVE-2026-91776](https://www.cve.org/CVERecord?id=CVE-2026-91776),
  [CVE-2026-68497](https://www.cve.org/CVERecord?id=CVE-2026-68497),
  [CVE-2026-83557](https://www.cve.org/CVERecord?id=CVE-2026-83557),
  [CVE-2026-19032](https://www.cve.org/CVERecord?id=CVE-2026-19032).
  `jackson-dataformat-yaml` stays at 2.14.3 and `jackson-annotations` at 2.21.

## [25.104.2] - 2026-09-25
### Security
- `postgresql` 42.7.7 → 42.7.13 through the parent `maven-parent-pom` 25.104.2:
  [CVE-2026-42198](https://www.cve.org/CVERecord?id=CVE-2026-42198),
  [CVE-2026-54291](https://www.cve.org/CVERecord?id=CVE-2026-54291)
- `micrometer` 1.16.4 → 1.16.7: [CVE-2026-40984](https://www.cve.org/CVERecord?id=CVE-2026-40984),
  [CVE-2026-40983](https://www.cve.org/CVERecord?id=CVE-2026-40983) (DoS in the HTTP and gRPC server instrumentation)
- `log4j` 2.25.4 → 2.25.5: [CVE-2026-49844](https://www.cve.org/CVERecord?id=CVE-2026-49844)
- `plexus-utils` 3.6.0 → 3.6.2: [CVE-2025-67030](https://www.cve.org/CVERecord?id=CVE-2025-67030) (directory traversal
  in `extractFile`; build time only)

### Changed
- Updated the parent `maven-parent-pom` to 25.104.2
- `jolokia-client-java` 2.0.0-M3 → 2.0.3, replacing a milestone release with the GA line

## [25.104.1] - 2026-09-11
### Changed
- Updated the parent `maven-parent-pom` to 25.104.1 to take the changes from it

## [25.104.0] - 2026-09-07
First official (non-milestone) release of the Java 25 / WildFly 40 / Jakarta EE 11 line,
consolidating milestones `25.104.0-M1` to `25.104.0-M7` and the never-released Java 21 /
Jakarta EE 10 step that preceded them.

### Added
- `jakarta.el:jakarta.el-api:6.0.1` to `dependencyManagement` — pins the convergence conflict where `jakarta.jakartaee-api:11.0.0` pulls both `6.0.1` (direct) and `6.0.0` (via `cdi-el-api:4.1.0`), resolving a `dependencyConvergence` enforcer failure
- `jakarta.enterprise:jakarta.enterprise.cdi-api` to `dependencyManagement` alongside the existing `jakarta.cdi-api`, both at `${cdi.api.version}`
- Import of `org.junit:junit-bom` in place of individually pinned `junit-jupiter-*` / `junit-vintage-engine` versions, so `junit-platform-launcher` stays aligned with `junit-platform-engine` (a drifting launcher version breaks Surefire/Failsafe test discovery — "OutputDirectoryCreator not available")

### Security
- Bumped `jackson` (core, databind, dataformat-csv/xml, datatype-*, module-parameter-names, datatype-jakarta-jsonp) to `2.21.5` to fix **CVE-2026-54515** (`@JsonIgnoreProperties` case-insensitive bypass in `jackson-databind`). `jackson-dataformat-yaml` stays pinned at `2.14.3` and `jackson-annotations` at `2.21` (snakeyaml 1.x lockstep — see `cp-maven-parent-pom`).
  Detail: https://nvd.nist.gov/vuln/detail/CVE-2026-54515
- Updated `plexus-utils` version to **3.6.0** to fix **security vulnerability CVE-2022-4244**
  Detail: https://nvd.nist.gov/vuln/detail/CVE-2022-4244
- Updated `plexus-utils` version to **3.6.0** to fix **security vulnerability CVE-2022-4245**
  Detail: https://nvd.nist.gov/vuln/detail/CVE-2022-4245
- Updated `wiremock` version to **3.13.2** to fix **security vulnerability CVE-2023-41329** (DNS rebinding attack on WireMock admin API)
  Detail: https://nvd.nist.gov/vuln/detail/CVE-2023-41329
### Changed
- Upgraded to Java 25 / WildFly 40 / Jakarta EE 11 (25.104.x release line)
- Upgraded WildFly: `wildfly.version` `34.0.1.Final` → `40.0.0.Final`
- Upgraded Jakarta EE 11 APIs: `jee.api.version` → `11.0.0`, `cdi.api.version` → `4.1.0`, `persistence-api.version` → `3.2.0`, `servlet.api.version` → `6.1.0`, `jakarta.xml.bind-api.version` → `4.0.2`, `jakarta.json-api.version` → `2.1.3`, `jakarta.annotation-api.version` → `3.0.0`, `jakarta.mail-api.version` → `2.1.3`, `jakarta.transaction-api.version` → `2.0.1`, `jakarta.activation-api.version` → `2.1.3`
- Replaced `javax.activation:activation` with `jakarta.activation:jakarta.activation-api`; replaced `javax.persistence:persistence-api` with `jakarta.persistence:jakarta.persistence-api`
- Added `jackson-datatype-jakarta-jsonp` to managed dependencies; updated JSON-P: `glassfish-json.version` → `2.0.1`, `javax.json.version` → `2.1.3`
- Artemis: changed groupId from `org.apache.activemq` to `org.apache.artemis` (new groupId in WildFly 40 / Artemis 2.x), and bumped `artemis.jms.version` `2.40.0` → `2.54.0` — aligns the managed client/server artifacts (`artemis-jakarta-client`, `artemis-jms-client`, `artemis-core-client`, `artemis-commons`, `artemis-server`, etc.) with the production Artemis 2.54 upgrade and the 2.54.0 local broker in `cpp-developers-docker`. Verified with users-groups full ITs (96/0/0) against a 2.54 broker
- Upgraded RESTEasy: `resteasy.version`, `resteasy-client.version` and `resteasy-multipart-provider.version` `6.2.15.Final` → `7.0.0.Final`; `resteasy-jaxrs.version` `3.15.3.Final` → `4.7.9.Final`
- Upgraded JBoss libraries: `jboss-ejb3-ext-api` → `2.4.0.Final`, `jboss-logging` → `3.6.3.Final`, `jboss-vfs` → `3.3.2.Final`
- `hibernate.version`: `5.4.24.Final` → `6.6.1.Final` (Hibernate ORM 6, matches WildFly 40; group id changed to `org.hibernate.orm`)
- `jackson.version` / `jackson.databind.version`: `2.12.7` → `2.21.5`; added `jackson.version.annotations=2.21`
- `weld.version`: `3.1.4.Final` → `6.0.0.Final` (Weld 6 ships with WildFly 40 and uses `jakarta.inject`); `weld-junit5.version`: `1.2.2.Final` → `4.0.2.Final`
- `reflections.version`: `0.9.10` → `0.10.2`
- `openejb.version`: `8.0.13` → `10.1.4` (Jakarta EE 10 compatible)
- `xbean.version`: `4.11` → `4.30`
- `log4j.version`: `2.17.2` → `2.25.4`
- `slf4j.version`: `2.0.6` → `2.0.17`
- `junit.version`: `5.9.3` → `5.14.3`
- `mockito.version`: `5.3.1` → `5.23.0`
- `wiremock.version`: `3.0.0-beta-10` → `3.13.2`
- `io.restassured.version`: `4.4.0` → `5.5.7` (Jakarta EE namespace compatible)
- `byte-buddy.version`: `1.12.22` → `1.18.8`
- `guava.version`: `32.1.3-jre` → `33.5.0-jre`
- `micrometer.version`: `1.15.0` → `1.16.4`
- `apache.commons-dbcp2.version`: `2.9.0` → `2.14.0`; `commons-codec.version`: `1.17.2` → `1.21.0`; `commons.cli.version`: `1.2` → `1.11.0`; `commons.io.version`: `2.18.0` → `2.21.0`; `commons.lang3.version`: `3.18.0` → `3.20.0`; `commons.logging.version`: `1.2` → `1.3.6`; `commons.validator.version`: `1.5.1` → `1.10.1`
- `parsson.version`: `1.1.0` → `1.1.7`; `johnzon.version`: `1.2.9` → `2.0.2`; `org.json.version`: `20231013` → `20251224`
- `javassist.version`: `3.23.1-GA` → `3.30.2-GA`; `javapoet.version`: `1.6.1` → `1.13.0`; `org.ow2.asm.version`: `9.3` → `9.9.1`
- `classgraph.version`: `4.8.90` → `4.8.184`; `apache.tika.version`: `1.28.3` → `3.3.0`; `cucumber.version`: `7.12.1` → `7.34.3`; `jsonpath.version`: `2.9.0` → `2.10.0`; `jsonassert.version`: `1.5.0` → `1.5.3`
- `awaitility.version`: `4.1.0` → `4.3.0`; `blockhound.version`: `1.0.6.RELEASE` → `1.0.16.RELEASE`; `apache.httpclient.version`: `4.5.13` → `4.5.14`
- `org.owasp.encoder.version`: `1.2.3` → `1.4.0`; `maven-plugin-annotations.version`: `3.7.1` → `3.15.2`; `mvel2.version`: `2.4.12.Final` → `2.5.2.Final`
- Bumped parent `maven-parent-pom` to the released `25.104.0` — picks up Java 25 / Jakarta EE 11 targeting (`java.major.version=25`, `enforcer.java.version.range=[25,)`) and `liquibase.version=5.0.3`
- Not upgraded (intentional): `jackson.dataformat.yaml.version` pinned at `2.14.3` (snakeyaml 1.x required by raml-parser); Maven core/compat/model/plugin-api stay at `3.3.9` (tied to `maven-aether-provider`); `disruptor` at `3.4.4` (4.0.0 breaking API); `hamcrest` at `2.2` (3.0 removes deprecated APIs); `diff.utils` at `1.3.0` (coordinates changed in newer versions)

### Removed
- The `org.jboss.resteasy:resteasy-jaxrs` managed dependency, along with its `jakarta.activation` exclusions — RESTEasy 7 no longer publishes that artifact. `resteasy-jaxrs.version` is now unreferenced by this BOM
- The `org.hamcrest:hamcrest` exclusion from `json-path-assert`

## [17.104.0-M1] - 2025-07-18
### Added
- Add dependency on junit 4 required by deltaspike testing framework
### Security
- Update commons.beanutils version to **1.11.0** to fix **security vulnerability CVE-2025-48734**
  Detail: https://cwe.mitre.org/data/definitions/284.html
- Update resteasy version to **3.15.5.Final** to fix **security vulnerability CVE-2023-0482**
  Detail: https://cwe.mitre.org/data/definitions/378.html
- Update classgraph version to **4.8.112** to fix **security vulnerability CVE-2021-47621**
  Detail: https://cwe.mitre.org/data/definitions/611.html
- Update commons-lang version to **3.18.0** to fix **security vulnerability CVE-2025-48924**
  Detail: https://cwe.mitre.org/data/definitions/674.html

## [17.103.1] - 2025-07-11
### Changed
- Update maven-parent-pom to 17.103.0

## [17.103.0] - 2025-05-28
### Added
  - Add dependencies for Micometer Metrics 1.15.0

## [17.102.1-M1] - 2025-04-08
### Changed
- Github migration to HMCTS Organisation

## [17.102.0] - 2025-02-26
### Added
- Add dependency for commons-codec 1.17.2

## [17.101.1] - 2025-01-09
### Changed
- Update commons.io to 2.18.0 to fix **security vulnerability CVE-2024-47554**
  Detail: https://nvd.nist.gov/vuln/detail/CVE-2024-47554 and https://cwe.mitre.org/data/definitions/400.html

## [17.101.0] - 2025-01-08
### Changed
- Update maven-parent-pom to 17.101.0 
- Update postgresql.driver.version to 42.3.2 (through maven-parent-pom)

## [17.5.2] - 2024-07-16
### Added
- Add junit-jupiter-engine dependency

## [17.6.1] - 2024-07-11
### Added
- Add dependency for weld-junit5 1.2.2.Final
- Add dependency for org.owasp.encoder 1.2.3

## [17.5.1] - 2024-06-21
### Added
- Add dependency for org.ow2.asm version 9.3

## [17.6.0] - 2024-06-20
### Changed
- Bumped version to match master branches of framework post java 17 code
### Added
- Add dependency for weld-junit5 1.2.2.Final

## [17.5.0] - 2024-06-20
### Security
- Update com.jayway.json-path to version 2.9.0 to fix **security vulnerability CWE-787**
  Detail: https://cwe.mitre.org/data/definitions/787.html

## [17.2.2] - 2024-06-12
### Added
- Add maven-sonar-plugin to pluginManagement (through maven-parent-pom)

## [17.2.1] - 2023-11-27
### Added
- Added undefined version property name for jaway rest-assured dependency
- Added dependency on jackson-datatype-joda
             
## [17.2.0] - 2023-11-03
### Changed
- Centralise all generic library dependencies and versions into this common-bom
### Removed
- Removed dependency on apache-drools as it's not used by any of the framework code
### Security
- Update org.json to version 20231013 to fix **security vulnerability CVE-2023-5072**
    Detail: https://nvd.nist.gov/vuln/detail/CVE-2023-5072
- Update plexus-codehaus to version 3.0.24 to fix **security vulnerability CVE-2022-4244**
    Detail: https://nvd.nist.gov/vuln/detail/CVE-2022-4244
- Update apache-tika to version 1.28.3 to fix **security vulnerability CVE-2022-30973**
    Detail: https://nvd.nist.gov/vuln/detail/CVE-2022-30973
- Update google-guava to version 32.0.0-jre to fix **security vulnerability CVE-2023-2976**
    Detail: https://nvd.nist.gov/vuln/detail/CVE-2023-2976

## [17.1.2] - 2023-07-11
### Changed
- Update to JUnit 5
- Update maven-parent-pom to 17.1.0
- Update junit dependencies
  - Cucumber to 7.12.1
  - Mockito to 5.3.1
  - Servlet.api to 4.0.1
  - Wiremock version to 3.0.0-beta-10
### Security
  - Update Guava to 32.0.0-jre
### Removed
  - Removed net.trajano.commons:commons-testing

## [17.0.1] - 2023-06-14
### Security
- Update org.json to version 20230227 to fix **security vulnerability CVE-2022-45688** 
   Detail: https://nvd.nist.gov/vuln/detail/CVE-2022-45688

## [17.0.0] - 2023-05-05
### Changed
- Update to Java 17
### Added
- Add byte-buddy 1.12.22 as a replacement for cglib
### Removed
- Remove illegal-access argument from surefire plugin from plugin management (through parent pom release)
- Remove illegal-access argument from surefire plugin

## [11.0.1] - 2023-02-01
### Changed
- Downgraded maven minimum version to 3.3.9 until the pipeline maven version is updated

## [11.0.0] - 2023-01-25
### Changed
- Update to Java 11
- Updated to JEE 8
- Bumped the version number to 11.0.0 to match the java 11 versions of the framework
- Updated apache.commons-dbcp2 version to 2.9.0
- Updated artemis.jms version to 2.24.0
- Updated awaitility version to 4.1.0
- Updated commons-io to 2.7 to fix security vulnerability in commons-io
- Updated commons.lang3 version to 3.12.0
- Updated deltaspike version to 1.9.6
- Updated glassfish-json version to 1.1.4
- Updated guava version to 30.1-jre
- Updated hamcrest version to 2.2
- Updated httpclient to version 4.5.13
- Updated Jackson version to 2.10.5.1
- Updated jaxb version to 2.3.1
- Updated jaxb-core version to 2.3.0.1
- Updated jboss-logging version to 3.5.0.Final
- Updated jsonassert version to 1.2.3
- Updated jsonpath version to 2.6.0
- Updated log4j.version to 2.17.2
- Updated mockito version to 4.11.0
- Updated of liquibase to 4.10.0
- Updated OpenEjb to version 8.0.6 to match JEE 8.0
- Updated openejb version to 8.0.13
- Updated restassured version to 4.4.0
- Updated RestEasy to version 3.12.1.Final which matches the version that Wildfly 20.6.1 uses
- Updated resteasy-client version to 4.5.7.Final
- Updated slf4j version to 2.0.6
- Updated slf4j/log4j bridge jar from slf4j-log4j12 to slf4j-reload4j
- Updated snakeyaml to version 1.26
- Updated weld.version to 3.1.4.Final
- Updated wildfly.version to 26.1.2.Final
- Moved snakeyaml.version to maven-parent-pom as it is now a liquibase dependency
### Added
- Dependency for io.rest-assured:rest-assured
- com.lmax.disruptor version 3.4.4 required by Jmx Command Client
- Added dependency for deltaspike-test-control-module-impl
- Added dependency for xbean-asm7-shaded version 4.11
- Jaxb libraries needed for java 11 as they're no longer included by default -->
  - com.sun.xml.bind:jaxb-core
  - javax.xml.bind:jaxb-api
  - com.sun.xml.bind:jaxb-impl
- Added classgraph as a replacement for reflections.org
### Removed
- Removed all old hamcrest libraries
- Removed log4j-over-slf4j as it is now replaced by slf4j-reload4j
### Security
- Updates to various libraries to address security alerts:
  - Updated to log4j2. All log4j 1 libraries removed or updated
  - hibernate version to 5.4.24.Final
  - jackson.databind version to 2.12.7.1
  - jackson libraries to 2.12.7
  - wildfly to version 26.1.2.Final
  - artemis to version 2.20.0
  - resteasy-client to version 4.7.7.Final
  - log4j2 version to 2.17.2 to fix critical security violation
  
## [7.1.1] - 2020-10-14
### Changed
- Updated various library dependencies to fix security vulnerabilities:
    - junit:                4.12 ->   4.13.1      https://github.com/advisories/GHSA-269g-pwp5-87pp
    - commons.beanutils:    1.9.2 ->   1.9.4       https://github.com/advisories/GHSA-6phf-73q6-gh87
    - commons.guava:        19.0 ->   29.0-jre    https://github.com/advisories/GHSA-mvr2-9pj6-7w5j
    - apache.tika:          1.20 ->   1.22        https://github.com/advisories/GHSA-mm7m-xg4h-6m52

## [7.1.0] - 2020-09-23
### Changed
- Updated parent maven-parent-pom to version 2.0.0
- Moved to new Cloudsmith.io repository for hosting maven artifacts
- Updated encrypted properties in travis.yaml to point to cloudsmith

## [7.0.3] - 2020-06-02
### Changed
- Update Drools to 6.5.0.Final

## [7.0.2] - 2020-05-27
### Added
- Cucumber version and dependencies

## [7.0.1] - 2020-05-21
### Changed
- added dependencies required by Embedded Artemis in framework-libraries

## [7.0.0] - 2020-05-20
### Added
- Added diff.utils version 1.3.0
- Added jolt version 0.1.1
### Changed
- Jumped version to 7.0.0 to match Framework and associated libraries

## [2.5.0] - 2020-02-17
### Removed
- 1.5.1 of org.everit.json.schema dependency, this is causing conflicts

## [2.4.0] - 2019-07-11
### Added
- Added commons.cli version 1.2
### Changed
- wildfly-client-all now has default exclusions to allow for running Jmx Clients

## [2.3.0] - 2019-06-25
### Changed
- Revert jackson version 2.9.8 to 2.8.11
- Update jackson.databind to version 2.8.11.3
- Update jackson-dataformat-csv to version 2.8.11

## [2.2.0] - 2019-05-13
### Changed
- Updated apache tika to version 1.20

## [2.1.0] - 2019-05-13
### Changed
- Update jackson to version 2.9.8

## [2.0.2] - 2019-05-01
### Changed
- Revert Deltaspike version to 1.6.1, due to issues with Deltaspike when testing

## [2.0.1] - 2019-05-01
### Changed
- Revert Deltaspike version to 1.6.1, due to issues with Deltaspike when testing

## [1.31.0] - 2019-04-30
## Removed
- org.elasticsearch.client:rest:5.2.2
- org.elasticsearch:elasticsearch:5.2.2
- org.elasticsearch.plugin:transport-netty4-client:5.2.2

## [1.30.0] - 2019-02-07
## Added
- io.github.classgraph:classgraph:4.6.32

## [1.29.0] - 2019-02-01
## Changed
- Update Deltaspike version 1.7.0

## [1.28.0] - 2018-07-25
### Changed
- Update Jackson dataformat YAML to Jackson version 2.8.11

## [1.27.0] - 2018-06-20
### Changed
- Upgrade Apache Tika to 1.18

## [1.26.0] - 2018-05-16
### Changed
- Downgraded Jackson version to 2.8.11 to fix bug with single argument constructors

## [1.25.0] - 2018-05-15
### Changed
- Updated Jackson version to 2.9.5

## [1.24.0] - 2018-04-13
### Added
- jackson-dataformat-yaml 2.8.7

## [1.23.0] - 2018-04-09
### Added
- jglue-cdi-unit version 4.0.1
- jboss.weld.se version 2.4.5.Final

## [1.22.0] - 2017-11-06
### Added
- javax.mail version 1.5.0

## [1.21.0] - 2017-11-01
### Changed
- Updates to fix OWASP vulnerabilities
    - Exclude johnzon-core from artemis-jms-client
### Added
- Updates to fix OWASP vulnerabilities
    - johnzon-core version 1.0.0 dependency

## [1.20.0] - 2017-10-31
### Changed
- Updates to fix OWASP vulnerabilities
    - Update artemis-jms to 1.5.5
    - glassfish-json to 1.0.4

## [1.19.0] - 2017-10-18
### Changed
- org.json:json to version 20170516

## [1.18.0] - 2017-09-26
### Added
- jboss-vfs
- github repo based everit

## [1.17.0] - 2017-07-28
### Changed
- Updated to use parent
  POM [1.6.0](https://github.com/CJSCommonPlatform/maven-parent-pom/releases/tag/release-1.6.0)
- Use bintray for releases
- Improve Travis build process (use common one)

## [1.16.0] - 2017-06-14
### Changed
- Upgrade to use parent
  POM [1.5.0](https://github.com/CJSCommonPlatform/maven-parent-pom/releases/tag/release-1.5.0)
- Revert Wiremock to 1.x for backwards compatibility
- Upgrade JSON Schema library to 1.5.1 so forked version is no longer required
- Upgrade RAML parser to 0.8.18
- Exclude logging dependencies where appropriate

## [1.15.0] - 2017-04-28
### Changed
- Upgrade to use parent
  POM [1.4.1](https://github.com/CJSCommonPlatform/maven-parent-pom/releases/tag/release-1.4.1)
- Uplift wiremock to the forked version

## [1.14.0] - 2017-03-15
### Added
- add Http Mime

## [1.13.0] - 2017-03-10
### Added
- Add Apache Tika

## [1.12.0] - 2017-03-02
### Removed
- Remove JBoss exclusions

## [1.11.0] - 2017-03-02
- Failed release; do not use

## [1.10.0] - 2017-02-22
### Added
- Uplift RESTEasy version and exclude conflicting dependencies

## [1.9.0] - 2017-02-14
### Added
- Add maven-plugin-annotations

## [1.8.0] - 2017-02-13
### Added
- dependency on rest easy-multipart
- dependencies used by raml maven plugin

## [1.7.0] - 2017-02-10
### Added
- maven-plugin-testing-harness
- maven-compat
- maven-core

## [1.6.0] - 2017-01-19
### Added
- Postgres driver, apache.commons-dbcp2 and hamcrest library versions

## [1.5.1] - 2016-12-15
### Changed
- Update org.json version to 20160810

## [1.5.0] - 2016-12-01
### Changed
- Depend on MoJ forked json schema library as it has fix for date-time format

## [1.4.0] - 2016-11-14
### Added
- Add hamcrest regex library
### Changed
- Resolved logging transitive dependency conflicts

## [1.3.0] - 2016-11-02
### Added
- Add jolokia dependencies
### Changed
- Dependencies to resolve maven enforcer conflicts
- Property ordering and removing duplicate declarations

## [1.2.0] - 2016-10-05
### Changed
- Changed artemis.jms.client.version from 1.2.0 to 1.3.0
### Added
- Add artemis.jms.version 1.3.0
- Add artemis-ra library
- Add artemis-jms-server library
- Add artemis-service-extensions library
- Add wildfly-client-all library
- Add javassist version
- Add hamcrest date library
- Dropwizard metrics core
- Weld 2.4.0.Final
- JCommander 1.48

## [1.1.0] - 2016-08-18
### Added
- Add java 8 matchers version

## [1.0.0] - 2016-07-28
### Added
- Initial release of common BOM
