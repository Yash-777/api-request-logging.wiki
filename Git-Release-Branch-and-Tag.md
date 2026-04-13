#### Git workflow — both the CLI commands and the GitHub UI steps.

Complete step-by-step

<table>
  <tr>
    <th><code>Part A — Git commands (run locally)</code></th>
    <th><code>Part B — GitHub UI (create the Release with notes)</code></th>
  </tr>
<tr>
<td><pre lang="bash">
# 1. Make sure you are on main and it's up to date
git checkout main
git pull origin main
<br/>
# 2. Create the 1.0.1 branch from current main
git checkout -b 1.0.1
<br/>
# 3. Make your pom.xml version change (1.0.0 → 1.0.1) and any other fixes,
#    then commit
git add pom.xml README.md          # add whatever changed
git commit -m "fix: skip spring-boot-maven-plugin repackage to produce plain library JAR
<br/>
Version 1.0.0 was accidentally packaged as a Spring Boot fat JAR.
Classes were placed under BOOT-INF/classes/ instead of the JAR root,
causing FileNotFoundException for ApiRequestLoggingAutoConfiguration
in consumer applications.
<br/>
Fixed by adding <skip>true</skip> to the repackage execution in
spring-boot-maven-plugin. Plain library JARs must have classes at
the root so Spring's auto-configuration scanner can find them."
<br/>
# 4. Push the branch to GitHub
git push origin 1.0.1
<br/>
# 5. Create an annotated tag on this branch
git tag -a v1.0.1 -m "v1.0.1 — fix fat JAR packaging"
<br/>
# 6. Push the tag
git push origin v1.0.1
</pre></td>
<td><pre lang="java">
 * Go to your repository → Releases tab → click Draft a new release
 * In Choose a tag — select v1.0.1 (the tag you just pushed)
 * In Target — select branch 1.0.1 (not main)
 * Set Release title to: v1.0.1 — plain library JAR fix
 * Paste the release notes below into the body
 * Click Publish release
</pre>
<a href="https://github.com/Yash-777/api-request-logging/releases/new">Relase: https://github.com/Yash-777/api-request-logging/releases/new</a>
<img width="358" height="438" alt="image" src="https://github.com/user-attachments/assets/39b717be-5f53-4c54-953c-e280ef8ac859" />
<br/>
<a href="https://github.com/Yash-777/api-request-logging/releases/tag/v1.0.1">Published: https://github.com/Yash-777/api-request-logging/releases/tag/v1.0.1</a>
</td>
</tr>
<tr>
<td colspan="2">
Release notes to paste
<pre lang="makdown">
## What changed
<br/>
### Bug fix — fat JAR packaging (#1)
Version `1.0.0` was accidentally packaged as a Spring Boot executable fat JAR.
All classes were placed under `BOOT-INF/classes/` instead of at the root of
the JAR. Spring Boot's auto-configuration scanner expects classes at the JAR
root and cannot find them inside `BOOT-INF/classes/`, causing:
```
java.io.FileNotFoundException: class path resource
  [com/github/yash777/apirequestlogging/autoconfigure/
   ApiRequestLoggingAutoConfiguration.class]
  cannot be opened because it does not exist
```
**Fix:** Added `<skip>true</skip>` to the `repackage` execution in
`spring-boot-maven-plugin`. The JAR is now a plain library JAR with
classes at the root, as required for Spring Boot starter libraries.
<br/>
## Upgrade
Replace `1.0.0` with `1.0.1` in your `pom.xml`:
```xml
&lt;dependency&gt;
    &lt;groupId&gt;io.github.yash-777&lt;/groupId&gt;
    &lt;artifactId&gt;api-request-logging-spring-boot-starter&lt;/artifactId&gt;
    &lt;version&gt;1.0.1&lt;/version&gt;
&lt;/dependency&gt;
```
No other changes are required — the API, properties, and behaviour are identical.
<br/>
## Links
- [Maven Central](https://central.sonatype.com/artifact/io.github.yash-777/api-request-logging-spring-boot-starter/1.0.1)
- [Direct download](https://repo1.maven.org/maven2/io/github/yash-777/api-request-logging-spring-boot-starter/1.0.1/)
</pre></td>
</tr>
</table>

> Why annotated tag (-a) instead of lightweight tag

`git tag v1.0.1` creates a lightweight tag — just a pointer to a commit, no metadata. `git tag -a v1.0.1 -m "..."` creates an annotated tag which stores the tagger name, date, and message. GitHub shows annotated tags more prominently and they are the convention for release tags. Always use `-a` for release tags.

Branch `1.0.1` vs tag `v1.0.1` — the naming convention <sup>[spring-boot](https://github.com/spring-projects/spring-boot)</sup>

Object | Name | Reason
-- | -- | --
**Branch** | `1.0.1` | Bare version number — this is the line of code for that version
**Tag** | `v1.0.1` | Prefixed with v — this is the immutable snapshot used in release URLs and Maven coordinates

GitHub Releases associates a release with a tag (`v1.0.1`) and a target branch (`1.0.1`) separately — that's exactly what step 2 and 3 of the UI let you set independently.

Form Local - Sourcetree git terminal

```git

srika@DESKTOP-AQ6ANC1 MINGW64 /c/Yashwanth/WorkSetup/API_Request_Logging (main)
$ git pull origin main
From https://github.com/Yash-777/api-request-logging
 * branch            main       -> FETCH_HEAD
Already up to date.

srika@DESKTOP-AQ6ANC1 MINGW64 /c/Yashwanth/WorkSetup/API_Request_Logging (main)
$ git checkout -b 1.0.1
Switched to a new branch '1.0.1'

srika@DESKTOP-AQ6ANC1 MINGW64 /c/Yashwanth/WorkSetup/API_Request_Logging (1.0.1)
$ git push origin 1.0.1
Total 0 (delta 0), reused 0 (delta 0), pack-reused 0
remote:
remote: Create a pull request for '1.0.1' on GitHub by visiting:
remote:      https://github.com/Yash-777/api-request-logging/pull/new/1.0.1
remote:
To https://github.com/Yash-777/api-request-logging.git
 * [new branch]      1.0.1 -> 1.0.1

srika@DESKTOP-AQ6ANC1 MINGW64 /c/Yashwanth/WorkSetup/API_Request_Logging (1.0.1)
$ git tag -a v1.0.1 -m "v1.0.1 — fix fat JAR packaging"

srika@DESKTOP-AQ6ANC1 MINGW64 /c/Yashwanth/WorkSetup/API_Request_Logging (1.0.1)
$ git push origin v1.0.1
Enumerating objects: 1, done.
Counting objects: 100% (1/1), done.
Writing objects: 100% (1/1), 188 bytes | 188.00 KiB/s, done.
Total 1 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/Yash-777/api-request-logging.git
 * [new tag]         v1.0.1 -> v1.0.1
```

-----

> https://github.com/Yash-777/api-request-logging/releases/tag/v1.1.0

```
v1.1.0 — AOP controller capture, RestTemplate auto-logging, SLF4J, secret masking,
         multipart skip, error indicators, demo filter dispatch showcase
```



