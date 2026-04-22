# Maven `pom.xml` – Universal Reference Guide

A complete reference of every standard element available in a Maven POM file.  
Not project-specific — applicable to any Maven-based Java project.

---

## What is a POM?

**POM** = Project Object Model.  
It is the fundamental unit of work in Maven. A POM is an XML file (`pom.xml`) that contains project information and configuration details used by Maven to build the project.

Maven Central: https://maven.apache.org/pom.html  
Schema: https://maven.apache.org/xsd/maven-4.0.0.xsd

---

## Table of Contents

1. [Model Version](#1-model-version)
2. [Project Coordinates (GAV)](#2-project-coordinates-gav)
3. [Parent](#3-parent)
4. [Properties](#4-properties)
5. [Modules (Multi-module)](#5-modules-multi-module)
6. [Packaging Types](#6-packaging-types)
7. [Profiles](#7-profiles)
8. [Dependencies](#8-dependencies)
9. [Dependency Management](#9-dependency-management)
10. [Build](#10-build)
11. [Plugins & Plugin Management](#11-plugins--plugin-management)
12. [Reporting](#12-reporting)
13. [Repositories](#13-repositories)
14. [Plugin Repositories](#14-plugin-repositories)
15. [Distribution Management](#15-distribution-management)
16. [SCM (Source Control Management)](#16-scm-source-control-management)
17. [Issue Management](#17-issue-management)
18. [CI Management](#18-ci-management)
19. [Organization](#19-organization)
20. [Developers](#20-developers)
21. [Contributors](#21-contributors)
22. [Mailing Lists](#22-mailing-lists)
23. [Licenses](#23-licenses)
24. [Prerequisites](#24-prerequisites)
25. [Dependency Scopes Reference](#25-dependency-scopes-reference)
26. [Lifecycle Phases Reference](#26-lifecycle-phases-reference)
27. [Common Built-in Properties](#27-common-built-in-properties)
28. [Maven Repository URLs](#28-maven-repository-urls)

---

## 1. Model Version

```xml
<modelVersion>4.0.0</modelVersion>
```

| Element | Value | Description |
|---|---|---|
| `modelVersion` | `4.0.0` | Must be `4.0.0` for all Maven 2/3/4 projects. This is the version of the POM descriptor schema itself. |

---

## 2. Project Coordinates (GAV)

Every Maven project is uniquely identified by its **GAV** — `groupId`, `artifactId`, `version`.

```xml
<groupId>com.example.company</groupId>
<artifactId>my-service</artifactId>
<version>1.0.0-SNAPSHOT</version>
<packaging>jar</packaging>
<name>My Service</name>
<description>Short description of the project.</description>
<url>https://github.com/example/my-service</url>
<inceptionYear>2024</inceptionYear>
```

| Element | Required | Description |
|---|---|---|
| `groupId` | ✅ | Reverse-domain namespace (e.g., `com.company.team`). Inherited from parent if present. |
| `artifactId` | ✅ | Unique name for this artifact within the `groupId`. Used as the base JAR/WAR filename. |
| `version` | ✅ | Version string. `SNAPSHOT` suffix = in-development build. Inherited from parent if present. |
| `packaging` | No | Output type: `jar` (default), `war`, `pom`, `ear`, `maven-plugin`, `ejb`. |
| `name` | No | Human-readable project name. |
| `description` | No | Project purpose description. |
| `url` | No | URL for the project homepage (used in generated site). |
| `inceptionYear` | No | Year the project was started. |

### Version naming conventions

| Pattern | Meaning |
|---|---|
| `1.0.0` | Release version |
| `1.0.0-SNAPSHOT` | Development snapshot |
| `1.0.0-RC1` | Release candidate |
| `1.0.0-BETA` | Beta release |
| `1.0.0-ALPHA` | Alpha release |

---

## 3. Parent

```xml
<parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>2.3.3.RELEASE</version>
  <relativePath/>
</parent>
```

| Element | Description |
|---|---|
| `groupId` | `groupId` of parent POM. |
| `artifactId` | `artifactId` of parent POM. |
| `version` | Exact version of parent POM. |
| `relativePath` | Local path to parent POM. `<relativePath/>` (empty) means Maven searches local/remote. Default is `../pom.xml`. |

**What parent provides:**
- Inherited `groupId` and `version` (can be overridden).
- Managed dependency/plugin versions via BOM.
- Build plugin configuration defaults.
- Compiler version and encoding defaults.

---

## 4. Properties

```xml
<properties>
  <!-- Standard encoding properties -->
  <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>

  <!-- Java version -->
  <java.version>17</java.version>
  <maven.compiler.source>17</maven.compiler.source>
  <maven.compiler.target>17</maven.compiler.target>

  <!-- Custom version properties -->
  <spring.version>6.1.0</spring.version>
  <lombok.version>1.18.34</lombok.version>

  <!-- Resource filtering -->
  <app.env>dev</app.env>
</properties>
```

**Usage in POM**: reference with `${property.name}` syntax.

| Property | Description |
|---|---|
| `project.build.sourceEncoding` | Source file encoding. Prevents platform-dependent build warnings. |
| `project.reporting.outputEncoding` | Report output encoding. |
| `java.version` | Shortcut used by Spring Boot parent to set compiler source/target. |
| `maven.compiler.source` | Java source compatibility version. |
| `maven.compiler.target` | Java bytecode target version. |
| Custom variable | Any `<key>value</key>` accessible as `${key}` in other POM elements. |

---

## 5. Modules (Multi-module)

```xml
<modules>
  <module>core-module</module>
  <module>api-module</module>
  <module>service-module</module>
  <module>web-module</module>
</modules>
```

- Declares submodules for a multi-module (aggregator) project.
- Module value is the relative directory path to the child module directory.
- Parent `packaging` must be `pom` for aggregators.
- Build order is resolved by Maven based on inter-module dependencies.

---

## 6. Packaging Types

| Value | Description |
|---|---|
| `jar` | Default. Packages code as a `.jar`. |
| `war` | Web Application Archive — deployed to servlet containers. |
| `pom` | Used for parent/aggregator POMs with no compiled output. |
| `ear` | Enterprise Application Archive — bundles WAR + EJB + JARs. |
| `maven-plugin` | Packages code as a Maven plugin. |
| `ejb` | Enterprise Java Beans archive. |
| `rar` | Resource Adapter Archive. |
| `aar` | Android Application Archive. |

---

## 7. Profiles

```xml
<profiles>
  <profile>
    <id>dev</id>
    <activation>
      <activeByDefault>true</activeByDefault>
      <!-- OR activate by property, OS, file, JDK -->
      <property>
        <name>env</name>
        <value>dev</value>
      </property>
      <os>
        <name>Windows 10</name>
        <family>windows</family>
        <arch>x86</arch>
        <version>5.1.2600</version>
      </os>
      <file>
        <exists>${basedir}/file.properties</exists>
        <missing>${basedir}/skip.txt</missing>
      </file>
      <jdk>17</jdk>
    </activation>
    <properties>
      <activatedProperties>dev</activatedProperties>
    </properties>
    <dependencies>...</dependencies>
    <build>...</build>
    <repositories>...</repositories>
  </profile>
</profiles>
```

| Element | Description |
|---|---|
| `id` | Unique profile identifier. Activate on CLI with `-P profileId`. |
| `activation.activeByDefault` | `true` = profile active unless another is explicitly activated. |
| `activation.property` | Activate if system/project property equals specified value. |
| `activation.jdk` | Activate if JDK version matches (e.g., `17`, `[1.8,1.9)`). |
| `activation.os` | Activate based on OS family, name, arch. |
| `activation.file` | Activate if file exists or is missing. |

**CLI activation:**
```bash
mvn clean package -P dev
mvn clean package -P prod,feature-x
mvn clean package -P !dev    # deactivate
```

---

## 8. Dependencies

```xml
<dependencies>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <version>3.2.0</version>
    <type>jar</type>
    <scope>compile</scope>
    <optional>false</optional>
    <classifier>jdk17</classifier>
    <exclusions>
      <exclusion>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-tomcat</artifactId>
      </exclusion>
    </exclusions>
  </dependency>
</dependencies>
```

| Element | Required | Description |
|---|---|---|
| `groupId` | ✅ | Dependency group. |
| `artifactId` | ✅ | Dependency artifact name. |
| `version` | See note | Version. Omit if managed by `dependencyManagement` BOM. |
| `type` | No | Type: `jar` (default), `pom`, `war`, `test-jar`, `sources`, `javadoc`. |
| `scope` | No | Controls when dependency is on classpath. Default: `compile`. See Section 25. |
| `optional` | No | `true` = not transitively inherited by dependent projects. |
| `classifier` | No | Distinguishes artifacts with same GAV (e.g., `sources`, `javadoc`, `jdk8`, `jdk17`). |
| `exclusions` | No | Exclude transitive dependencies that conflict. |

---

## 9. Dependency Management

```xml
<dependencyManagement>
  <dependencies>
    <!-- BOM import -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-dependencies</artifactId>
      <version>3.2.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>

    <!-- Direct version management -->
    <dependency>
      <groupId>org.apache.commons</groupId>
      <artifactId>commons-lang3</artifactId>
      <version>3.12.0</version>
    </dependency>
  </dependencies>
</dependencyManagement>
```

- Centralizes version management for all modules.
- Dependencies declared here are **not** added to the project unless explicitly declared in `<dependencies>`.
- BOM import (`scope=import`, `type=pom`) inherits an external bill of materials.
- Child modules inherit declared versions; they can override individually.

---

## 10. Build

```xml
<build>
  <defaultGoal>install</defaultGoal>
  <directory>${project.basedir}/target</directory>
  <finalName>${project.artifactId}-${project.version}</finalName>
  <sourceDirectory>src/main/java</sourceDirectory>
  <testSourceDirectory>src/test/java</testSourceDirectory>
  <outputDirectory>target/classes</outputDirectory>
  <testOutputDirectory>target/test-classes</testOutputDirectory>
  <scriptSourceDirectory>src/main/scripts</scriptSourceDirectory>

  <resources>
    <resource>
      <directory>src/main/resources</directory>
      <filtering>true</filtering>
      <includes>
        <include>**/*.yml</include>
        <include>**/*.properties</include>
      </includes>
      <excludes>
        <exclude>**/*.secret</exclude>
      </excludes>
    </resource>
  </resources>

  <testResources>
    <testResource>
      <directory>src/test/resources</directory>
      <filtering>false</filtering>
    </testResource>
  </testResources>

  <filters>
    <filter>src/main/filters/dev.properties</filter>
  </filters>

  <plugins>...</plugins>
  <pluginManagement>...</pluginManagement>
  <extensions>...</extensions>
</build>
```

| Element | Description |
|---|---|
| `defaultGoal` | Goal/phase that runs if none specified (e.g., `mvn` alone). |
| `directory` | Build output directory. Default: `target`. |
| `finalName` | Name for output JAR/WAR (without extension). |
| `sourceDirectory` | Main Java source path. Default: `src/main/java`. |
| `testSourceDirectory` | Test Java source path. Default: `src/test/java`. |
| `outputDirectory` | Compiled class output. Default: `target/classes`. |
| `testOutputDirectory` | Compiled test class output. Default: `target/test-classes`. |
| `resources` | Non-Java resource files to bundle. `filtering=true` replaces `${property}` tokens. |
| `testResources` | Test resources (same options as `resources`). |
| `filters` | Property files used for resource filtering substitution. |
| `extensions` | Build lifecycle extensions (e.g., wagon providers for non-standard protocols). |

---

## 11. Plugins & Plugin Management

```xml
<build>
  <pluginManagement>
    <!-- Define versions/config centrally — does NOT execute the plugin -->
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.11.0</version>
        <configuration>
          <release>17</release>
          <encoding>UTF-8</encoding>
        </configuration>
      </plugin>
    </plugins>
  </pluginManagement>

  <plugins>
    <!-- This EXECUTES the plugin -->
    <plugin>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-maven-plugin</artifactId>
      <version>3.2.0</version>
      <executions>
        <execution>
          <id>repackage</id>
          <goals>
            <goal>repackage</goal>
          </goals>
          <phase>package</phase>
          <configuration>
            <mainClass>com.example.Application</mainClass>
            <skip>false</skip>
          </configuration>
        </execution>
      </executions>
      <dependencies>
        <!-- Optional plugin-specific dependency -->
      </dependencies>
    </plugin>
  </plugins>
</build>
```

| Element | Description |
|---|---|
| `pluginManagement` | Centrally manage plugin versions and config without executing. Inherited by child modules. |
| `plugins` | Plugins that are bound and executed during the build lifecycle. |
| `groupId` | Plugin group. Default: `org.apache.maven.plugins` (can be omitted for official plugins). |
| `artifactId` | Plugin artifact name. |
| `version` | Plugin version. |
| `executions.execution` | Binds a plugin goal to a lifecycle phase with specific config. |
| `execution.id` | Unique ID to allow multiple executions of same plugin. |
| `execution.goals` | Goal(s) to execute. |
| `execution.phase` | Lifecycle phase to bind this execution to. |
| `configuration` | Plugin-specific settings. |
| `inherited` | `false` = do not pass config to child modules. |

### Commonly used Maven plugins

| Plugin | Purpose | Maven Central |
|---|---|---|
| `maven-compiler-plugin` | Compile Java source code | https://central.sonatype.com/artifact/org.apache.maven.plugins/maven-compiler-plugin |
| `maven-surefire-plugin` | Run unit tests | https://central.sonatype.com/artifact/org.apache.maven.plugins/maven-surefire-plugin |
| `maven-failsafe-plugin` | Run integration tests | https://central.sonatype.com/artifact/org.apache.maven.plugins/maven-failsafe-plugin |
| `maven-jar-plugin` | Package JAR | https://central.sonatype.com/artifact/org.apache.maven.plugins/maven-jar-plugin |
| `maven-war-plugin` | Package WAR | https://central.sonatype.com/artifact/org.apache.maven.plugins/maven-war-plugin |
| `maven-source-plugin` | Attach source JAR | https://central.sonatype.com/artifact/org.apache.maven.plugins/maven-source-plugin |
| `maven-javadoc-plugin` | Generate Javadoc | https://central.sonatype.com/artifact/org.apache.maven.plugins/maven-javadoc-plugin |
| `maven-resources-plugin` | Copy/filter resources | https://central.sonatype.com/artifact/org.apache.maven.plugins/maven-resources-plugin |
| `maven-assembly-plugin` | Create archives (zip/tar) | https://central.sonatype.com/artifact/org.apache.maven.plugins/maven-assembly-plugin |
| `maven-dependency-plugin` | Analyze/copy dependencies | https://central.sonatype.com/artifact/org.apache.maven.plugins/maven-dependency-plugin |
| `maven-deploy-plugin` | Upload artifacts to remote repo | https://central.sonatype.com/artifact/org.apache.maven.plugins/maven-deploy-plugin |
| `maven-install-plugin` | Install artifact to local repo | https://central.sonatype.com/artifact/org.apache.maven.plugins/maven-install-plugin |
| `maven-enforcer-plugin` | Enforce build rules/versions | https://central.sonatype.com/artifact/org.apache.maven.plugins/maven-enforcer-plugin |
| `maven-shade-plugin` | Create uber/fat JAR | https://central.sonatype.com/artifact/org.apache.maven.plugins/maven-shade-plugin |
| `maven-release-plugin` | Automate release lifecycle | https://central.sonatype.com/artifact/org.apache.maven.plugins/maven-release-plugin |
| `maven-clean-plugin` | Remove build directory | https://central.sonatype.com/artifact/org.apache.maven.plugins/maven-clean-plugin |
| `versions-maven-plugin` | Manage version updates | https://central.sonatype.com/artifact/org.codehaus.mojo/versions-maven-plugin |
| `jacoco-maven-plugin` | Code coverage report | https://central.sonatype.com/artifact/org.jacoco/jacoco-maven-plugin |
| `spring-boot-maven-plugin` | Build executable Spring Boot JAR | https://central.sonatype.com/artifact/org.springframework.boot/spring-boot-maven-plugin |
| `jaxb2-maven-plugin` | Generate Java from XSD/WSDL | https://central.sonatype.com/artifact/org.codehaus.mojo/jaxb2-maven-plugin |
| `docker-maven-plugin` | Build/push Docker images | https://central.sonatype.com/artifact/io.fabric8/docker-maven-plugin |

---

## 12. Reporting

```xml
<reporting>
  <outputDirectory>${project.build.directory}/site</outputDirectory>
  <excludeDefaults>false</excludeDefaults>
  <plugins>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-project-info-reports-plugin</artifactId>
      <version>3.4.5</version>
    </plugin>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-surefire-report-plugin</artifactId>
      <version>3.1.2</version>
    </plugin>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-javadoc-plugin</artifactId>
    </plugin>
    <plugin>
      <groupId>org.jacoco</groupId>
      <artifactId>jacoco-maven-plugin</artifactId>
      <version>0.8.10</version>
    </plugin>
  </plugins>
</reporting>
```

- Configures reports generated by `mvn site`.
- `excludeDefaults=false` includes Maven's default report sets.
- Output goes to `target/site/` directory.

---

## 13. Repositories

```xml
<repositories>
  <repository>
    <id>central</id>
    <name>Maven Central</name>
    <url>https://repo.maven.apache.org/maven2</url>
    <releases>
      <enabled>true</enabled>
      <updatePolicy>never</updatePolicy>
      <checksumPolicy>fail</checksumPolicy>
    </releases>
    <snapshots>
      <enabled>false</enabled>
    </snapshots>
    <layout>default</layout>
  </repository>

  <repository>
    <id>spring-milestones</id>
    <name>Spring Milestones</name>
    <url>https://repo.spring.io/milestone</url>
  </repository>

  <repository>
    <id>github-packages</id>
    <url>https://maven.pkg.github.com/OWNER/REPO</url>
  </repository>
</repositories>
```

| Element | Description |
|---|---|
| `id` | Unique repository identifier. |
| `name` | Human-readable name. |
| `url` | Repository URL. |
| `releases.enabled` | Allow downloading release artifacts from this repo. |
| `snapshots.enabled` | Allow downloading SNAPSHOTs from this repo. |
| `updatePolicy` | How often to check for updates: `always`, `daily` (default), `interval:N` (minutes), `never`. |
| `checksumPolicy` | `warn` (default), `fail`, `ignore`. |
| `layout` | `default` (Maven 2/3) or `legacy` (Maven 1). |

### Common repository URLs

| Name | URL |
|---|---|
| Maven Central | https://repo.maven.apache.org/maven2 |
| Maven Central (Sonatype) | https://central.sonatype.com |
| Spring Release | https://repo.spring.io/release |
| Spring Milestone | https://repo.spring.io/milestone |
| Spring Snapshot | https://repo.spring.io/snapshot |
| JCenter (deprecated) | https://jcenter.bintray.com |
| Google Maven | https://maven.google.com |
| GitHub Packages | https://maven.pkg.github.com |
| JitPack | https://jitpack.io |

---

## 14. Plugin Repositories

```xml
<pluginRepositories>
  <pluginRepository>
    <id>central</id>
    <url>https://repo.maven.apache.org/maven2</url>
    <releases>
      <enabled>true</enabled>
    </releases>
    <snapshots>
      <enabled>false</enabled>
    </snapshots>
  </pluginRepository>
</pluginRepositories>
```

- Same structure as `<repositories>` but **only for Maven plugins**.
- Maven looks here when resolving `<plugin>` declarations.

---

## 15. Distribution Management

```xml
<distributionManagement>
  <!-- Snapshot repository -->
  <snapshotRepository>
    <id>nexus-snapshots</id>
    <name>Internal Nexus Snapshots</name>
    <url>https://nexus.example.com/repository/snapshots/</url>
    <uniqueVersion>true</uniqueVersion>
  </snapshotRepository>

  <!-- Release repository -->
  <repository>
    <id>nexus-releases</id>
    <name>Internal Nexus Releases</name>
    <url>https://nexus.example.com/repository/releases/</url>
  </repository>

  <!-- Site deployment -->
  <site>
    <id>website</id>
    <name>Project Documentation Site</name>
    <url>scp://www.example.com/var/www/html/docs</url>
  </site>

  <!-- Redirect pom for relocated artifact -->
  <relocation>
    <groupId>com.new.group</groupId>
    <artifactId>new-artifact</artifactId>
    <version>2.0.0</version>
    <message>Artifact has been relocated to new coordinates.</message>
  </relocation>

  <downloadUrl>https://example.com/downloads</downloadUrl>
  <status>deployed</status>
</distributionManagement>
```

| Element | Description |
|---|---|
| `repository` | Remote repository for release (`mvn deploy`). |
| `snapshotRepository` | Remote repository for SNAPSHOT (`mvn deploy`). |
| `site` | Where `mvn site-deploy` publishes generated documentation. |
| `relocation` | Indicates the artifact has moved to new GAV coordinates. |
| `downloadUrl` | Public download URL for the artifact. |
| `status` | `none`, `converted`, `partner`, `deployed`, `verified`. |

> Credentials for deployment repos go in **`~/.m2/settings.xml`** (never in `pom.xml`):
> ```xml
> <servers>
>   <server>
>     <id>nexus-releases</id>
>     <username>deployer</username>
>     <password>secret</password>
>   </server>
> </servers>
> ```

---

## 16. SCM (Source Control Management)

```xml
<scm>
  <!-- Git -->
  <connection>scm:git:https://github.com/example/project.git</connection>
  <developerConnection>scm:git:git@github.com:example/project.git</developerConnection>
  <url>https://github.com/example/project</url>
  <tag>v1.0.0</tag>
</scm>
```

```xml
<scm>
  <!-- Subversion (SVN) -->
  <connection>scm:svn:https://svn.example.com/repos/project/trunk</connection>
  <developerConnection>scm:svn:https://svn.example.com/repos/project/trunk</developerConnection>
  <url>https://svn.example.com/repos/project</url>
  <tag>HEAD</tag>
</scm>
```

| Element | Description |
|---|---|
| `connection` | Read-only SCM URL (used by CI, anonymous checkout). |
| `developerConnection` | Read/write SCM URL (used by `maven-release-plugin`). |
| `url` | Browser URL to browse the SCM repository. |
| `tag` | Current checkout tag. `HEAD` for trunk/main. Used by `maven-release-plugin`. |

### SCM URL prefix patterns

| VCS | URL Format |
|---|---|
| Git (HTTPS) | `scm:git:https://github.com/org/repo.git` |
| Git (SSH) | `scm:git:git@github.com:org/repo.git` |
| SVN | `scm:svn:https://svn.host/repos/project/trunk` |
| Bitbucket (Git) | `scm:git:https://bitbucket.org/org/repo.git` |
| Azure DevOps | `scm:git:https://dev.azure.com/org/project/_git/repo` |

---

## 17. Issue Management

```xml
<issueManagement>
  <system>GitHub</system>
  <url>https://github.com/example/project/issues</url>
</issueManagement>
```

| Element | Description |
|---|---|
| `system` | Issue tracker system name: `GitHub`, `Jira`, `GitLab`, `Bugzilla`, etc. |
| `url` | URL to the issue tracker. |

---

## 18. CI Management

```xml
<ciManagement>
  <system>Jenkins</system>
  <url>https://jenkins.example.com/job/my-service</url>
  <notifiers>
    <notifier>
      <type>mail</type>
      <address>dev-team@example.com</address>
      <sendOnError>true</sendOnError>
      <sendOnFailure>true</sendOnFailure>
      <sendOnSuccess>false</sendOnSuccess>
      <sendOnWarning>false</sendOnWarning>
    </notifier>
  </notifiers>
</ciManagement>
```

| Element | Description |
|---|---|
| `system` | CI system name: `Jenkins`, `GitHub Actions`, `GitLab CI`, `Azure DevOps`, `TeamCity`, `Bamboo`, `CircleCI`. |
| `url` | URL to the CI build job. |
| `notifiers` | Configure build notification channels. |

---

## 19. Organization

```xml
<organization>
  <name>Example Corporation</name>
  <url>https://www.example.com</url>
</organization>
```

Metadata for the organization that owns the project. Included in generated site and POM metadata.

---

## 20. Developers

```xml
<developers>
  <developer>
    <id>jdoe</id>
    <name>John Doe</name>
    <email>jdoe@example.com</email>
    <url>https://www.jdoe.dev</url>
    <organization>Example Corp</organization>
    <organizationUrl>https://www.example.com</organizationUrl>
    <roles>
      <role>architect</role>
      <role>developer</role>
    </roles>
    <timezone>Asia/Kolkata</timezone>
    <properties>
      <github>johndoe</github>
      <picUrl>https://avatars.githubusercontent.com/johndoe</picUrl>
    </properties>
  </developer>
</developers>
```

| Element | Description |
|---|---|
| `id` | Unique identifier for the developer. |
| `name` | Full name. |
| `email` | Contact email. |
| `url` | Personal/portfolio URL. |
| `organization` | Employer or organization. |
| `roles` | Roles: `architect`, `developer`, `tester`, `analyst`, `pm`, etc. |
| `timezone` | Developer timezone (for scheduling/coordination). |
| `properties` | Arbitrary extra key-value metadata. |

---

## 21. Contributors

```xml
<contributors>
  <contributor>
    <name>Jane Smith</name>
    <email>jane@example.com</email>
    <url>https://github.com/janesmith</url>
    <roles>
      <role>documentation</role>
    </roles>
    <timezone>Europe/London</timezone>
  </contributor>
</contributors>
```

Same structure as `<developers>` but without the `<id>` element. For non-committer contributors.

---

## 22. Mailing Lists

```xml
<mailingLists>
  <mailingList>
    <name>Project Announcements</name>
    <subscribe>announce-subscribe@example.com</subscribe>
    <unsubscribe>announce-unsubscribe@example.com</unsubscribe>
    <post>announce@example.com</post>
    <archive>https://mail-archives.example.com/announce</archive>
    <otherArchives>
      <otherArchive>https://glasscope.example.com/announce</otherArchive>
    </otherArchives>
  </mailingList>
</mailingLists>
```

Documents mailing lists associated with the project. Included in generated site.

---

## 23. Licenses

```xml
<licenses>
  <license>
    <name>Apache License, Version 2.0</name>
    <url>https://www.apache.org/licenses/LICENSE-2.0.txt</url>
    <distribution>repo</distribution>
    <comments>A permissive open-source license.</comments>
  </license>
</licenses>
```

| Element | Description |
|---|---|
| `name` | License name. |
| `url` | URL to license text. |
| `distribution` | `repo` = artifact can be distributed from remote repos; `manual` = must download manually. |
| `comments` | Optional notes. |

### Common license URLs

| License | URL |
|---|---|
| Apache 2.0 | https://www.apache.org/licenses/LICENSE-2.0 |
| MIT | https://opensource.org/licenses/MIT |
| GPL 3.0 | https://www.gnu.org/licenses/gpl-3.0.html |
| LGPL 2.1 | https://www.gnu.org/licenses/lgpl-2.1.html |
| BSD 2-Clause | https://opensource.org/licenses/BSD-2-Clause |
| Eclipse Public License 2.0 | https://www.eclipse.org/legal/epl-2.0/ |

---

## 24. Prerequisites

```xml
<prerequisites>
  <maven>3.6.0</maven>
</prerequisites>
```

Specifies the minimum Maven version required to build this project.  
> Note: For modern Maven, use `maven-enforcer-plugin` with `requireMavenVersion` rule instead.

---

## 25. Dependency Scopes Reference

| Scope | Compile CP | Test CP | Package | Transitively Inherited | Description |
|---|---|---|---|---|---|
| `compile` (default) | ✅ | ✅ | ✅ | ✅ | Always available. Packaged in output artifact. |
| `provided` | ✅ | ✅ | ❌ | ❌ | Available at compile/test time but expected to be provided at runtime by container (e.g., servlet-api in Tomcat). |
| `runtime` | ❌ | ✅ | ✅ | ✅ | Not needed at compile time, but required at runtime and packaged. |
| `test` | ❌ | ✅ | ❌ | ❌ | Only available during test compilation/execution. Not packaged. |
| `system` | ✅ | ✅ | ❌ | ✅ | Like `provided` but you explicitly specify the JAR path via `<systemPath>`. Use sparingly. |
| `import` | N/A | N/A | N/A | N/A | Only for `<type>pom</type>` in `dependencyManagement`. Imports BOM version constraints. |

---

## 26. Lifecycle Phases Reference

### Default lifecycle (used for building)

| Phase | Description |
|---|---|
| `validate` | Validate project is correct and all information is available. |
| `initialize` | Initialize build state (e.g., set properties). |
| `generate-sources` | Generate source code for compilation. |
| `process-sources` | Process source code (e.g., filter resources). |
| `generate-resources` | Generate resources to include in package. |
| `process-resources` | Copy and process resources into destination directory. |
| `compile` | Compile main source code. |
| `process-classes` | Post-process compiled files (e.g., bytecode enhancement). |
| `generate-test-sources` | Generate test source code. |
| `process-test-sources` | Process test source code. |
| `generate-test-resources` | Generate resources for tests. |
| `process-test-resources` | Copy and process test resources. |
| `test-compile` | Compile test source code. |
| `process-test-classes` | Post-process compiled test files. |
| `test` | Run unit tests using a suitable testing framework. |
| `prepare-package` | Perform pre-packaging operations. |
| `package` | Package compiled code into distributable format (JAR, WAR). |
| `pre-integration-test` | Set up environment for integration tests. |
| `integration-test` | Run integration tests. |
| `post-integration-test` | Tear down integration test environment. |
| `verify` | Run checks to verify package is valid. |
| `install` | Install package into local Maven repository. |
| `deploy` | Upload package to remote repository. |

### Clean lifecycle

| Phase | Description |
|---|---|
| `pre-clean` | Executes processes needed prior to project cleaning. |
| `clean` | Remove all files generated by previous build (deletes `target/`). |
| `post-clean` | Executes processes needed to finalize cleaning. |

### Site lifecycle

| Phase | Description |
|---|---|
| `pre-site` | Executes processes needed prior to site generation. |
| `site` | Generate project documentation. |
| `post-site` | Executes processes needed to finalize site, prepare for deployment. |
| `site-deploy` | Deploy generated site to specified web server. |

---

## 27. Common Built-in Properties

| Property | Value | Description |
|---|---|---|
| `${project.groupId}` | Dynamic | Project `groupId`. |
| `${project.artifactId}` | Dynamic | Project `artifactId`. |
| `${project.version}` | Dynamic | Project version. |
| `${project.name}` | Dynamic | Project name. |
| `${project.description}` | Dynamic | Project description. |
| `${project.basedir}` | Dynamic | Root directory of project (where `pom.xml` lives). |
| `${project.build.directory}` | `target` | Build output directory. |
| `${project.build.outputDirectory}` | `target/classes` | Compiled classes directory. |
| `${project.build.testOutputDirectory}` | `target/test-classes` | Compiled test classes directory. |
| `${project.build.sourceDirectory}` | `src/main/java` | Main source directory. |
| `${project.build.testSourceDirectory}` | `src/test/java` | Test source directory. |
| `${project.build.finalName}` | Dynamic | Output file name without extension. |
| `${project.parent.version}` | Dynamic | Parent project version. |
| `${settings.localRepository}` | `~/.m2/repository` | Local Maven repository path. |
| `${maven.home}` | Dynamic | Maven installation directory. |
| `${maven.version}` | Dynamic | Maven version running the build. |
| `${java.version}` | Dynamic | JVM version (from `System.getProperty`). |
| `${env.PATH}` | Dynamic | OS environment variable (prefix `env.`). |
| `${basedir}` | Dynamic | Same as `${project.basedir}`. |

---

## 28. Maven Repository URLs

### Public repositories

| Repository | URL | Notes |
|---|---|---|
| Maven Central | https://repo.maven.apache.org/maven2 | Primary global repository. |
| Maven Central Search | https://central.sonatype.com | UI for searching Central. |
| MVN Repository | https://mvnrepository.com | Alternate search/browse UI. |
| Spring Releases | https://repo.spring.io/release | Spring Framework official releases. |
| Spring Milestones | https://repo.spring.io/milestone | Pre-release Spring versions. |
| Spring Snapshots | https://repo.spring.io/snapshot | Development snapshots. |
| Google Maven | https://maven.google.com | Android/Google libraries. |
| JitPack | https://jitpack.io | Build from GitHub source on demand. |
| Confluent | https://packages.confluent.io/maven | Kafka/Confluent artifacts. |
| Atlassian | https://packages.atlassian.com/mvn | Atlassian products. |
| RedHat | https://maven.repository.redhat.com/ga | Red Hat/JBoss. |

### Private/enterprise repository managers

| Product | URL Template | Notes |
|---|---|---|
| Sonatype Nexus OSS | `https://nexus.company.com/repository/maven-public/` | Most common self-hosted repo manager. |
| JFrog Artifactory | `https://artifactory.company.com/artifactory/libs-release/` | Enterprise artifact management. |
| GitHub Packages | `https://maven.pkg.github.com/ORG/REPO` | Per-repo Maven registry. |
| GitLab Package Registry | `https://gitlab.com/api/v4/projects/PROJECT_ID/packages/maven` | GitLab per-project registry. |
| Azure Artifacts | `https://pkgs.dev.azure.com/ORG/PROJECT/_packaging/FEED/maven/v1` | Azure DevOps feed. |
| AWS CodeArtifact | `https://DOMAIN-ACCOUNT.d.codeartifact.REGION.amazonaws.com/maven/REPO/` | AWS hosted Maven repo. |

---

## 29. Complete Minimal POM Template

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             https://maven.apache.org/xsd/maven-4.0.0.xsd">

  <modelVersion>4.0.0</modelVersion>

  <!-- Coordinates -->
  <groupId>com.example</groupId>
  <artifactId>my-app</artifactId>
  <version>1.0.0-SNAPSHOT</version>
  <packaging>jar</packaging>
  <name>My Application</name>
  <description>Example Maven project.</description>
  <url>https://github.com/example/my-app</url>

  <!-- Parent (optional) -->
  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2.0</version>
    <relativePath/>
  </parent>

  <!-- Properties -->
  <properties>
    <java.version>17</java.version>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>

  <!-- Dependencies -->
  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-test</artifactId>
      <scope>test</scope>
    </dependency>
  </dependencies>

  <!-- Build -->
  <build>
    <plugins>
      <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
      </plugin>
    </plugins>
  </build>

</project>
```

---

## 30. Complete Full POM Template (All Sections)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             https://maven.apache.org/xsd/maven-4.0.0.xsd">

  <modelVersion>4.0.0</modelVersion>

  <parent>
    <groupId>com.example</groupId>
    <artifactId>parent-pom</artifactId>
    <version>1.0.0</version>
    <relativePath>../pom.xml</relativePath>
  </parent>

  <groupId>com.example</groupId>
  <artifactId>my-service</artifactId>
  <version>1.0.0-SNAPSHOT</version>
  <packaging>jar</packaging>
  <name>My Service</name>
  <description>Full Maven POM example.</description>
  <url>https://github.com/example/my-service</url>
  <inceptionYear>2024</inceptionYear>

  <licenses>
    <license>
      <name>Apache License, Version 2.0</name>
      <url>https://www.apache.org/licenses/LICENSE-2.0</url>
      <distribution>repo</distribution>
    </license>
  </licenses>

  <organization>
    <name>Example Corp</name>
    <url>https://www.example.com</url>
  </organization>

  <developers>
    <developer>
      <id>jdoe</id>
      <name>John Doe</name>
      <email>jdoe@example.com</email>
      <roles><role>developer</role></roles>
      <timezone>Asia/Kolkata</timezone>
    </developer>
  </developers>

  <scm>
    <connection>scm:git:https://github.com/example/my-service.git</connection>
    <developerConnection>scm:git:git@github.com:example/my-service.git</developerConnection>
    <url>https://github.com/example/my-service</url>
    <tag>HEAD</tag>
  </scm>

  <issueManagement>
    <system>GitHub</system>
    <url>https://github.com/example/my-service/issues</url>
  </issueManagement>

  <ciManagement>
    <system>GitHub Actions</system>
    <url>https://github.com/example/my-service/actions</url>
  </ciManagement>

  <properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <java.version>17</java.version>
  </properties>

  <modules>
    <module>core</module>
    <module>api</module>
  </modules>

  <dependencyManagement>
    <dependencies>
      <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-dependencies</artifactId>
        <version>3.2.0</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>

  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-test</artifactId>
      <scope>test</scope>
    </dependency>
  </dependencies>

  <build>
    <finalName>${project.artifactId}-${project.version}</finalName>
    <resources>
      <resource>
        <directory>src/main/resources</directory>
        <filtering>true</filtering>
      </resource>
    </resources>
    <pluginManagement>
      <plugins>
        <plugin>
          <groupId>org.apache.maven.plugins</groupId>
          <artifactId>maven-compiler-plugin</artifactId>
          <version>3.11.0</version>
          <configuration>
            <release>17</release>
          </configuration>
        </plugin>
      </plugins>
    </pluginManagement>
    <plugins>
      <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
      </plugin>
    </plugins>
  </build>

  <profiles>
    <profile>
      <id>dev</id>
      <activation><activeByDefault>true</activeByDefault></activation>
      <properties><env>development</env></properties>
    </profile>
    <profile>
      <id>prod</id>
      <properties><env>production</env></properties>
    </profile>
  </profiles>

  <repositories>
    <repository>
      <id>spring-milestones</id>
      <url>https://repo.spring.io/milestone</url>
    </repository>
  </repositories>

  <distributionManagement>
    <repository>
      <id>nexus-releases</id>
      <url>https://nexus.example.com/repository/releases/</url>
    </repository>
    <snapshotRepository>
      <id>nexus-snapshots</id>
      <url>https://nexus.example.com/repository/snapshots/</url>
    </snapshotRepository>
  </distributionManagement>

</project>
```

