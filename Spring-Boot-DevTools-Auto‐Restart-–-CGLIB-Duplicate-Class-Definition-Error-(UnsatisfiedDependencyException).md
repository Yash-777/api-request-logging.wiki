# Spring Boot DevTools Auto-Restart – CGLIB Duplicate Class Definition Error

## Error Breakdown

```
org.springframework.beans.factory.UnsatisfiedDependencyException: 
  Error creating bean with name 'restTemplateLoggingBeanPostProcessor'
  
  ↓ Caused by ↓
  
org.springframework.beans.factory.BeanCreationException:
  Error creating bean with name 'requestLogCollector'
  
  ↓ Caused by ↓
  
org.springframework.aop.framework.AopConfigException:
  Could not generate CGLIB subclass of class com.github.yash777.apirequestlogging.collector.RequestLogCollector
  
  ↓ Caused by ↓
  
org.springframework.cglib.core.CodeGenerationException:
  java.lang.LinkageError: 
    loader 'app' attempted duplicate class definition for 
    com.github.yash777.apirequestlogging.collector.RequestLogCollector$$EnhancerBySpringCGLIB$$9dd96c96
```

---

## What is happening?

### 1. DevTools Auto-Restart Cycle

When you save a file in your IDE:
1. DevTools detects file changes.
2. Stops the current Spring Application Context.
3. Reloads the application in a **different classloader** (the "restart classloader").
4. Spring tries to recreate beans and wire dependencies.

### 2. The CGLIB Proxy Issue

The `api-request-logging-spring-boot-starter` (version 1.1.0) has:
- `RestTemplateLoggingBeanPostProcessor` → depends on
- `RequestLogCollector` → a bean annotated with `@Component` or detected via auto-configuration

Spring AOP/auto-proxy mechanism tries to create a CGLIB bytecode proxy for `RequestLogCollector` because:
- It's a component that Spring wraps/enhances.
- CGLIB is used when the target is not an interface (`ProxyFactory` falls back to CGLIB).

### 3. Why "Duplicate Class Definition"?

```text
Old classloader (before restart)
  └─ RequestLogCollector$$EnhancerBySpringCGLIB$$9dd96c96 (class ID #1)

New classloader (after DevTools restart)
  └─ RequestLogCollector (reloaded)
  
Spring tries to create proxy again:
  └─ RequestLogCollector$$EnhancerBySpringCGLIB$$9dd96c96 (class ID #2)
  
But the old class ID still exists in memory or the class loader hierarchy!
→ "loader 'app' attempted duplicate class definition"
```

The duplicate class definition occurs because:
- DevTools' restart classloader doesn't cleanly isolate the old enhanced class.
- Spring's proxy factory tries to generate the same CGLIB class name again.
- The classloader sees a name collision and throws `LinkageError`.

---

## Why does this happen with `api-request-logging-spring-boot-starter`?

### Root Cause Hypothesis

The `api-request-logging-spring-boot-starter` v1.1.0 likely:
1. Defines beans early in the bootstrap process.
2. Uses AOP/Spring proxy mechanisms (implied by the `BeanPostProcessor` and `RequestLogCollector`).
3. Is not designed with DevTools restart cycles in mind.
4. May not properly handle classloader transitions or bean lifecycle cleanup.

### Classloader Hierarchy During Restart

```
Base classloader (JDK, Maven libs)
  ↓
REST app classloader (instance 1 — before restart)
  ├─ api-request-logging-spring-boot-starter (v1.1.0)
  │  └─ RequestLogCollector$$EnhancerBySpringCGLIB$$... (CGLIB proxy)
  │     [Still partially in memory/metadata]
  ↓
DevTools detects change → triggers restart
  ↓
REST app classloader (instance 2 — new, after DevTools restart)
  ├─ api-request-logging-spring-boot-starter (v1.1.0) reloaded
  │  └─ RequestLogCollector (class reloaded)
  │
  → Spring AOP tries to create proxy again
  → CGLIB proxy scanner finds the **same class name** as before
  → Classloader throws `LinkageError: duplicate class definition`
```

---

## Solutions

### ✅ Solution 1: Disable DevTools Auto-Restart (Recommended for this issue)

In `application.properties` or `application-dev.properties`:

```properties
spring.devtools.restart.enabled=false
```

**Pros:**
- Eliminates the restart classloader cycle entirely.
- No more duplicate class definition errors.

**Cons:**
- You must manually restart the application when code changes (slower development).
- No LiveReload on browser.

---

### ✅ Solution 2: Exclude the problematic library from DevTools restart scanning

In `application.properties`:

```properties
spring.devtools.restart.exclude=api-request-logging-spring-boot-starter-1.1.0.jar
```

Or more broadly:

```properties
spring.devtools.restart.exclude=api-request-logging/**
```

**How it works:**
- Classes in excluded JARs are loaded by the base classloader, not the restart classloader.
- Spring won't try to reload them, avoiding the CGLIB proxy regeneration conflict.

**Pros:**
- Keeps DevTools enabled.
- LiveReload still works for your code changes.

**Cons:**
- Changes to `api-request-logging-starter` config won't reload (usually not an issue for third-party libs).

---

### ✅ Solution 3: Upgrade the library

The issue may be fixed in a newer version. Check for updates:

```bash
mvn dependency:update-check
mvn help:describe -Dartifact=io.github.yash-777:api-request-logging-spring-boot-starter
```

If a newer version exists (e.g., 1.2.0+), update `pom.xml`:

```xml
<dependency>
  <groupId>io.github.yash-777</groupId>
  <artifactId>api-request-logging-spring-boot-starter</artifactId>
  <version>1.2.0</version>  <!-- or latest -->
</dependency>
```

Then rebuild:

```bash
mvn clean package
```

**Pros:**
- May fully resolve the issue if the library author fixed it.
- **No workarounds needed.**

**Cons:**
- New version might have other breaking changes.
- May not have a newer version published.

---

### ✅ Solution 4: Disable CGLIB proxies and use JDK dynamic proxies

In `application.properties`:

```properties
spring.aop.proxy-target-class=false
```

**Why it works:**
- Forces Spring AOP to use JDK dynamic proxies instead of CGLIB.
- JDK proxies don't have the same classloader issues with DevTools.

**Pros:**
- Simpler, no bytecode generation conflict.

**Cons:**
- Only works if `RequestLogCollector` implements an interface.
- If it doesn't, Spring will still fall back to CGLIB → same error.
- May have minor performance implications.

---

### ✅ Solution 5: Use additional DevTools polling/delay configuration

In `application.properties`:

```properties
spring.devtools.restart.poll-interval=2000
spring.devtools.restart.quiet-period=1000
```

**Why it works:**
- Increases the time DevTools waits before restarting.
- Gives Spring more time to clean up the old application context.
- May allow the old CGLIB proxies to be garbage-collected before the new ones are created.

**Pros:**
- Minimal code changes.
- **May prevent timing-related classloader issues.**

**Cons:**
- Not a guaranteed fix; just makes it less likely.
- Slows down the development feedback loop slightly.

---

### ✅ Solution 6: Remove or replace `api-request-logging-spring-boot-starter`

If the library is optional or not critical:

```xml
<!-- Remove this dependency -->
<!-- 
<dependency>
  <groupId>io.github.yash-777</groupId>
  <artifactId>api-request-logging-spring-boot-starter</artifactId>
  <version>1.1.0</version>
</dependency>
-->
```

**Why:**
- No starter = no CGLIB proxy conflicts.

**Alternative:**
- Use a different HTTP logging library (e.g., Spring Cloud Sleuth, Logback, custom filter).

---

### ✅ Solution 7: Use Spring Boot 3.x with newer Spring AOP

If your project is on Spring Boot 2.x, consider upgrading to Spring Boot 3.x:

```xml
<parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>3.2.0</version>
  <relativePath/>
</parent>
```

**Why:**
- Spring 3.x has improved classloader handling in DevTools.
- Better AOP proxy management across restart cycles.

**Cons:**
- Requires Java 17+ (major migration).
- All dependencies must be Spring 3.x compatible.

---

## Recommended Quick Fix

### For immediate relief:

**Add to `application-dev.properties`:**

```properties
# Option A: Disable DevTools restart entirely
spring.devtools.restart.enabled=false

# OR Option B: Exclude the problematic library
spring.devtools.restart.exclude=api-request-logging/**
```

### Then:

```bash
mvn clean package
mvn spring-boot:run -P dev
```

---

## Why DevTools restart causes this issue (deeper explanation)

### Normal application startup:
```
1. JVM loads base classes (JDK, Maven libs)
2. Tomcat/Spring starts
3. Spring creates beans
4. CGLIB generates proxy classes
5. App is running
```

### DevTools restart:
```
1. File changes detected
2. Old Spring context stopped (but base classloaders still live)
3. New "restart classloader" created
4. App code reloaded
5. Spring recreates beans
6. CGLIB tries to generate proxies with same names
7. ❌ BOOM: "duplicate class definition"
8. Spring fails to start
```

The issue is that **CGLIB class names are deterministic** (based on the original class), so when DevTools restarts, it tries to load the same CGLIB proxy class name twice, and the classloader rejects it as a "duplicate definition."

---

## How to verify the fix works

After applying a solution, restart the application:

```bash
mvn spring-boot:run -P dev
```

Look for these **good signs** in the logs:

```
[INFO] Starting MyConsumerApplicaiton ...
[INFO] ...
[INFO] Tomcat started on port 5070
Started MyConsumerApplicaiton in X.XXX seconds
```

**Bad sign** (still broken):

```
org.springframework.beans.factory.UnsatisfiedDependencyException
```

---

## Summary Table

| Solution | Effort | Recommended? | DevTools still works? | Notes |
|---|---|---|---|---|
| 1. Disable restart | 1 line | ✅ **YES** | No, but full restart OK | Slowest but safest |
| 2. Exclude library | 1 line | ✅ **YES** | Yes, with caveat | Best balance |
| 3. Upgrade library | Varies | ⚠️ Maybe | Yes | Check if new version exists |
| 4. Disable CGLIB | 1 line | ⚠️ Maybe | Yes | Only if RequestLogCollector has interface |
| 5. DevTools polling | 2 lines | ⚠️ Maybe | Yes | May reduce frequency of issue |
| 6. Remove library | Varies | ❌ No | Yes | Only if optional |
| 7. Upgrade to Spring 3.x | High effort | ❌ No | Yes | Major migration |

---

## Root Cause Attribution

| Component | Responsibility | Severity |
|---|---|---|
| `api-request-logging-spring-boot-starter` v1.1.0 | Not designed for DevTools restart compatibility | High |
| Spring Boot DevTools | Restart classloader handling could be more robust | Medium |
| CGLIB | Deterministic proxy naming + classloader strictness | Medium |
| Your application | Using both together without exclusion config | Low |

---

## References

- [Spring Boot DevTools Documentation](https://docs.spring.io/spring-boot/docs/2.3.3.RELEASE/reference/html/using-spring-boot.html#using-boot-devtools)
- [Spring AOP CGLIB Proxying](https://docs.spring.io/spring-framework/docs/5.2.9.RELEASE/spring-framework-reference/core.html#aop-proxying)
- [ClassLoader LinkageError](https://docs.oracle.com/javase/8/docs/api/java/lang/LinkageError.html)
- [CGLIB Documentation](https://cglib.sourceforge.net/)

---

## GitHub Open-Source References (How to Find Similar Cases)

Because GitHub code search is often limited for anonymous users, the most reliable way is to use direct search links while signed in.

### A) Code search links (find projects using `spring.devtools.restart.exclude`)

- https://github.com/search?q=spring.devtools.restart.exclude&type=code
- https://github.com/search?q=spring.devtools.restart.exclude%3D&type=code
- https://github.com/search?q=%22spring.devtools.restart.exclude%22+%22application-dev.properties%22&type=code
- https://github.com/search?q=%22spring.devtools.restart.exclude%22+%22application.properties%22&type=code

### B) Issue search links (find `UnsatisfiedDependencyException` + DevTools restart cases)

- https://github.com/search?q=%22UnsatisfiedDependencyException%22+devtools+restart&type=issues
- https://github.com/search?q=%22LinkageError%22+%22EnhancerBySpringCGLIB%22+devtools&type=issues
- https://github.com/search?q=%22Could+not+generate+CGLIB+subclass%22+devtools&type=issues
- https://github.com/search?q=%22duplicate+class+definition%22+spring+devtools&type=issues

### C) Focused search inside Spring repositories

- https://github.com/spring-projects/spring-boot/issues?q=devtools+restart+classloader
- https://github.com/spring-projects/spring-framework/issues?q=CGLIB+proxy+LinkageError

### D) Practical query format to use in GitHub search box

```text
"spring.devtools.restart.exclude" "UnsatisfiedDependencyException" language:Properties
```

```text
"EnhancerBySpringCGLIB" devtools restart exclude
```

```text
"api-request-logging-spring-boot-starter" devtools restart
```

### E) What to verify in each reference project

When you open a candidate repository, confirm these points:
1. It has `spring-boot-devtools` in `pom.xml`.
2. It sets `spring.devtools.restart.exclude=...` in `application*.properties`.
3. The issue/PR description mentions startup failure, CGLIB, or classloader duplicate definition.
4. The fix is either restart exclusion, disabling restart, or library upgrade.

This gives you dependable, real-world comparables for your exact error pattern.


