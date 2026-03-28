<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Publishing to Maven Central — Complete Step-by-Step Guide</h1>
<blockquote>
<p><strong>Project:</strong> <a href="https://github.com/Yash-777/api-request-logging"><code>api-request-logging-spring-boot-starter</code></a>
<strong>Author:</strong> Yashwanth · <a href="https://github.com/Yash-777">github.com/Yash-777</a>
<strong>Portal:</strong> <a href="https://central.sonatype.com/">central.sonatype.com</a> (OSSRH is decommissioned — do NOT follow old tutorials)
<strong>Reference:</strong> Proven via <a href="https://repo.maven.apache.org/maven2/io/github/Yash-777/SeleniumWebDrivers/1.0.0/">SeleniumWebDrivers 1.0.0 on Central</a></p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#prerequisites">Prerequisites</a></li>
<li><a href="https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#phase-1--create-a-sonatype-central-portal-account">Phase 1 — Create a Sonatype Central Portal Account</a></li>
<li><a href="https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#phase-2--register-and-verify-your-namespace">Phase 2 — Register and Verify Your Namespace</a></li>
<li><a href="https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#phase-3--install-gpg-and-generate-your-signing-key">Phase 3 — Install GPG and Generate Your Signing Key</a></li>
<li><a href="https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#phase-4--generate-a-portal-token-and-configure-settingsxml">Phase 4 — Generate a Portal Token and Configure settings.xml</a></li>
<li><a href="https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#phase-5--configure-your-pomxml">Phase 5 — Configure Your pom.xml</a></li>
<li><a href="https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#phase-6--local-build-and-smoke-test">Phase 6 — Local Build and Smoke Test</a></li>
<li><a href="https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#phase-7--test-gpg-signing-before-deploy">Phase 7 — Test GPG Signing Before Deploy</a></li>
<li><a href="https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#phase-8--deploy-to-maven-central">Phase 8 — Deploy to Maven Central</a></li>
<li><a href="https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#phase-9--verify-your-artifact-on-maven-central">Phase 9 — Verify Your Artifact on Maven Central</a></li>
<li><a href="https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#phase-10--full-maven-release-workflow">Phase 10 — Full Maven Release Workflow</a></li>
<li><a href="https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#appendix-a--gpg-configuration-files--advanced-setup">Appendix A — GPG Configuration Files &amp; Advanced Setup</a></li>
<li><a href="https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#appendix-b--encrypting-passwords-in-settingsxml">Appendix B — Encrypting Passwords in settings.xml</a></li>
<li><a href="https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#appendix-c--creating-a-github-release-after-deploy">Appendix C — Creating a GitHub Release After Deploy</a></li>
<li><a href="https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#appendix-d--maven-exceptions--known-errors">Appendix D — Maven Exceptions &amp; Known Errors</a></li>
<li><a href="https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#appendix-e--annotated-pomxml-walkthrough">Appendix E — Annotated pom.xml Walkthrough</a></li>
<li><a href="https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#appendix-f--github-actions-cicd">Appendix F — GitHub Actions CI/CD</a></li>
<li><a href="https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#appendix-g--pre-release-checklist">Appendix G — Pre-Release Checklist</a></li>
<li><a href="https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#quick-reference--all-commands">Quick Reference — All Commands</a></li>
<li><a href="https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#reference-links">Reference Links</a></li>
</ul>
<hr>
<h2>Prerequisites</h2>
<p>Before starting, ensure you have these tools installed and accounts ready:</p>

Item | Details
-- | --
Java JDK 8+ | https://adoptium.net — Eclipse Temurin JDK 17 LTS (free)
Apache Maven 3.8+ | https://maven.apache.org/download.cgi
Git | https://git-scm.com/downloads
GnuPG (GPG) 2.2+ | Windows: https://www.gnupg.org/download · macOS: brew install gnupg · Ubuntu: sudo apt install gnupg
GitHub account | https://github.com/signup
Sonatype Central Portal account | https://central.sonatype.com (free for OSS)
Your project | https://github.com/Yash-777/api-request-logging — must compile cleanly


<hr>
<p><em>Generated March 2026 · Based on proven <a href="https://repo.maven.apache.org/maven2/io/github/Yash-777/SeleniumWebDrivers/1.0.0/">SeleniumWebDrivers 1.0.0</a> release experience</em></p></body></html><!--EndFragment-->
</body>
</html># Publishing to Maven Central — Complete Step-by-Step Guide

> **Project:** [`[api-request-logging-spring-boot-starter](https://github.com/Yash-777/api-request-logging)`](https://github.com/Yash-777/api-request-logging)
> **Author:** Yashwanth · [[github.com/Yash-777](https://github.com/Yash-777)](https://github.com/Yash-777)
> **Portal:** [[central.sonatype.com](https://central.sonatype.com/)](https://central.sonatype.com) (OSSRH is decommissioned — do NOT follow old tutorials)
> **Reference:** Proven via [[SeleniumWebDrivers 1.0.0 on Central](https://repo.maven.apache.org/maven2/io/github/Yash-777/SeleniumWebDrivers/1.0.0/)](https://repo.maven.apache.org/maven2/io/github/Yash-777/SeleniumWebDrivers/1.0.0/)

---

## Table of Contents

- [[Prerequisites](https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#prerequisites)](#prerequisites)
- [[Phase 1 — Create a Sonatype Central Portal Account](https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#phase-1--create-a-sonatype-central-portal-account)](#phase-1--create-a-sonatype-central-portal-account)
- [[Phase 2 — Register and Verify Your Namespace](https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#phase-2--register-and-verify-your-namespace)](#phase-2--register-and-verify-your-namespace)
- [[Phase 3 — Install GPG and Generate Your Signing Key](https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#phase-3--install-gpg-and-generate-your-signing-key)](#phase-3--install-gpg-and-generate-your-signing-key)
- [[Phase 4 — Generate a Portal Token and Configure settings.xml](https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#phase-4--generate-a-portal-token-and-configure-settingsxml)](#phase-4--generate-a-portal-token-and-configure-settingsxml)
- [[Phase 5 — Configure Your pom.xml](https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#phase-5--configure-your-pomxml)](#phase-5--configure-your-pomxml)
- [[Phase 6 — Local Build and Smoke Test](https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#phase-6--local-build-and-smoke-test)](#phase-6--local-build-and-smoke-test)
- [[Phase 7 — Test GPG Signing Before Deploy](https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#phase-7--test-gpg-signing-before-deploy)](#phase-7--test-gpg-signing-before-deploy)
- [[Phase 8 — Deploy to Maven Central](https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#phase-8--deploy-to-maven-central)](#phase-8--deploy-to-maven-central)
- [[Phase 9 — Verify Your Artifact on Maven Central](https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#phase-9--verify-your-artifact-on-maven-central)](#phase-9--verify-your-artifact-on-maven-central)
- [[Phase 10 — Full Maven Release Workflow](https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#phase-10--full-maven-release-workflow)](#phase-10--full-maven-release-workflow)
- [[Appendix A — GPG Configuration Files & Advanced Setup](https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#appendix-a--gpg-configuration-files--advanced-setup)](#appendix-a--gpg-configuration-files--advanced-setup)
- [[Appendix B — Encrypting Passwords in settings.xml](https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#appendix-b--encrypting-passwords-in-settingsxml)](#appendix-b--encrypting-passwords-in-settingsxml)
- [[Appendix C — Creating a GitHub Release After Deploy](https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#appendix-c--creating-a-github-release-after-deploy)](#appendix-c--creating-a-github-release-after-deploy)
- [[Appendix D — Maven Exceptions & Known Errors](https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#appendix-d--maven-exceptions--known-errors)](#appendix-d--maven-exceptions--known-errors)
- [[Appendix E — Annotated pom.xml Walkthrough](https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#appendix-e--annotated-pomxml-walkthrough)](#appendix-e--annotated-pomxml-walkthrough)
- [[Appendix F — GitHub Actions CI/CD](https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#appendix-f--github-actions-cicd)](#appendix-f--github-actions-cicd)
- [[Appendix G — Pre-Release Checklist](https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#appendix-g--pre-release-checklist)](#appendix-g--pre-release-checklist)
- [[Quick Reference — All Commands](https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#quick-reference--all-commands)](#quick-reference--all-commands)
- [[Reference Links](https://claude.ai/chat/221f5f41-7dd1-461d-ad45-c1a72d7c9a25#reference-links)](#reference-links)

---

## Prerequisites

Before starting, ensure you have these tools installed and accounts ready:

| Item | Details |
|---|---|
| **Java JDK 8+** | https://adoptium.net — Eclipse Temurin JDK 17 LTS (free) |
| **Apache Maven 3.8+** | https://maven.apache.org/download.cgi |
| **Git** | https://git-scm.com/downloads |
| **GnuPG (GPG) 2.2+** | Windows: https://www.gnupg.org/download · macOS: `brew install gnupg` · Ubuntu: `sudo apt install gnupg` |
| **GitHub account** | https://github.com/signup |
| **Sonatype Central Portal account** | https://central.sonatype.com (free for OSS) |
| **Your project** | https://github.com/Yash-777/api-request-logging — must compile cleanly |

Verify tools are installed:

```bash
java -version
mvn -version
git --version
gpg --version
```

> **⚠️ WARNING — OSSRH is Decommissioned**
> Many older blog posts and YouTube videos reference `issues.sonatype.org` (JIRA) and `oss.sonatype.org`. That system (OSSRH) has been permanently shut down and replaced by the **Sonatype Central Portal** (`central.sonatype.com`). This guide uses only the new portal workflow.

---

## Phase 1 — Create a Sonatype Central Portal Account

The Sonatype Central Portal is the gateway that validates and publishes your artifacts to Maven Central. Registration is free for open-source projects.

**Step 1 — Go to the sign-up page:**

👉 https://central.sonatype.com/register

You can sign up with either email/password **or via GitHub OAuth** (recommended — it auto-verifies your namespace).

**Step 2 — Sign up with GitHub (Recommended):**

1. Click **"Sign in with GitHub"** on the registration page
2. Authorize Sonatype to access your GitHub account
3. Sonatype automatically provisions a verified namespace: `io.github.yash-777`
4. You skip the manual namespace verification step entirely

> **✅ TIP:** When you authenticate via GitHub, Sonatype automatically verifies `io.github.<your-github-username>`. This saves you from the DNS TXT record or temporary repository verification step.

**Step 3 — Verify your email:**

- Check your inbox for a confirmation email from Sonatype
- Click the verification link
- Log in at https://central.sonatype.com

---

## Phase 2 — Register and Verify Your Namespace

A namespace is your `groupId` prefix — it uniquely identifies you in Maven Central. For GitHub users this is `io.github.<your-username>`.

**Step 1 — Navigate to Namespace Registration:**

1. Log in to https://central.sonatype.com
2. Click your username/email in the top-right corner
3. Click **"View Namespaces"** from the dropdown
4. Click **"Add Namespace"**

**Step 2 — Enter your namespace:**

```
io.github.yash-777
```

Click **"Submit"**. The namespace will appear in **"Unverified"** state.

**Step 3 — Verify via GitHub (Temporary Repository Method):**

1. Sonatype shows you a **Verification Key** — a random string like `ABCDEF123456`
2. Go to your GitHub account and create a new **PUBLIC** repository
3. Name the repository **exactly** as the Verification Key value (e.g. `ABCDEF123456`)
4. Go back to `central.sonatype.com` → click **"Verify Namespace"**
5. Sonatype checks that `github.com/Yash-777/<VerificationKey>` exists
6. Status changes to **"Verified"** within a few minutes
7. After verification, delete the temporary repository

> **ℹ️ INFO:** Check https://central.sonatype.com/namespace/io.github.Yash-777 — if it already shows "Verified" (auto-verified via GitHub OAuth), skip the temporary repository step entirely.

---

## Phase 3 — Install GPG and Generate Your Signing Key

All artifacts uploaded to Maven Central must be cryptographically signed with GPG/PGP. You need a key pair: a private key (kept secret) and a public key (shared with the world).

### 3.1 — Install GnuPG

| Operating System | Installation |
|---|---|
| **Windows** | Download **Gpg4win** from https://www.gnupg.org/download/ → Run installer → GPG added to PATH automatically. Install location: `C:\Program Files\Gpg4win`. **GnuPG component is mandatory** — it is checked by default. |
| **macOS** | `brew install gnupg` (requires [[Homebrew](https://brew.sh/)](https://brew.sh)) |
| **Ubuntu / Debian** | `sudo apt update && sudo apt install gnupg -y` |
| **Fedora / RHEL** | `sudo dnf install gnupg2 -y` |
| **Arch Linux** | `sudo pacman -S gnupg` |

After installation, verify:

```
C:\Softwares>gpg --version
gpg (GnuPG) 2.5.18
libgcrypt 1.12.1
Copyright (C) 2025 g10 Code GmbH
License GNU GPL-3.0-or-later <https://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Home: C:\Users\srika\AppData\Roaming\gnupg
Supported algorithms:
Pubkey: RSA, Kyber, ELG, DSA, ECDH, ECDSA, EDDSA
Cipher: IDEA, 3DES, CAST5, BLOWFISH, AES, AES192, AES256, TWOFISH,
        CAMELLIA128, CAMELLIA192, CAMELLIA256
Hash: SHA1, RIPEMD160, SHA256, SHA384, SHA512, SHA224
Compression: Uncompressed, ZIP, ZLIB, BZIP2
```

### 3.2 — Generate Your GPG Key Pair

Run:

```bash
gpg --full-generate-key
```

Answer the interactive prompts:

| Prompt | Enter |
|---|---|
| Key type? | `1` (RSA and RSA) |
| Key size? | `4096` |
| Key valid for? | `0` (does not expire) — or `2y` for 2 years |
| Is this correct? | `y` |
| Real name: | `Yashwanth` |
| Email address: | `yashwanth.merugu@gmail.com` |
| Comment: | *(press Enter — leave blank)* |
| Change...Okay? | `O` (uppercase O) |
| Passphrase: | Choose a strong passphrase — **save it securely** |

**Real session output (Windows, GnuPG 2.5.18):**

```
C:\Softwares>gpg --full-generate-key
gpg (GnuPG) 2.5.18; Copyright (C) 2025 g10 Code GmbH

Please select what kind of key you want:
   (1) RSA and RSA
   (2) DSA and Elgamal
   (3) DSA (sign only)
   (4) RSA (sign only)
   (9) ECC (sign and encrypt) *default*
  (10) ECC (sign only)
  (14) Existing key from card
  (16) ECC and Kyber
Your selection? 1
RSA keys may be between 1024 and 4096 bits long.
What keysize do you want? (3072) 4096
Requested keysize is 4096 bits
Please specify how long the key should be valid.
         0 = key does not expire
      <n>  = key expires in n days
      <n>w = key expires in n weeks
      <n>m = key expires in n months
      <n>y = key expires in n years
Key is valid for? (0) 0
Key does not expire at all
Is this correct? (y/N) y

GnuPG needs to construct a user ID to identify your key.

Real name: Yashwanth
Email address: yashwanth.merugu@gmail.com
Comment:
You selected this USER-ID:
    "Yashwanth <yashwanth.merugu@gmail.com>"

Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit? O

gpg: revocation certificate stored as
     'C:\Users\srika\AppData\Roaming\gnupg\openpgp-revocs.d\
      32971A7B801E6A0F61F7C5BF54673F57962DC34B.rev'
public and secret key created and signed.

pub   rsa4096 2026-03-28 [SC]
      32971A7B801E6A0F61F7C5BF54673F57962DC34B
uid                      Yashwanth <yashwanth.merugu@gmail.com>
sub   rsa4096 2026-03-28 [E]
      58ABA4D53C5A95AF9C3A64C4D3E67DA56728873F
```

> **⚠️ WARNING — Save your Key ID and Passphrase safely**
> The **Key ID** is the 16-character hex string from `--list-secret-keys --keyid-format=long`. You will need it in `settings.xml`. Your **passphrase** must be stored securely — without it you cannot sign artifacts.

### 3.3 — List Your Keys to Find the Key ID

```
C:\Softwares>gpg --list-keys
[keyboxd]
---------
pub   rsa4096 2026-03-28 [SC]
      32971A7B801E6A0F61F7C5BF54673F57962DC34B
uid           [ultimate] Yashwanth <yashwanth.merugu@gmail.com>
sub   rsa4096 2026-03-28 [E]
      58ABA4D53C5A95AF9C3A64C4D3E67DA56728873F


C:\Softwares>gpg --list-secret-keys --keyid-format=long
[keyboxd]
---------
sec   rsa4096/54673F57962DC34B 2026-03-28 [SC]
              ^^^^^^^^^^^^^^^^
              This is YOUR KEY ID — 16 hex chars after the /
      32971A7B801E6A0F61F7C5BF54673F57962DC34B
uid                 [ultimate] Yashwanth <yashwanth.merugu@gmail.com>
ssb   rsa4096/D3E67DA56728873F 2026-03-28 [E]
      58ABA4D53C5A95AF9C3A64C4D3E67DA56728873F
```

**Your Key ID is: `54673F57962DC34B`** (the 16 chars after `rsa4096/` on the `sec` line)

### 3.4 — Publish Your Public Key to Keyservers

Maven Central must be able to find your public key to verify signatures. Send it to multiple keyservers:

```
C:\Softwares>gpg --keyserver keyserver.ubuntu.com --send-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B
gpg: sending key 54673F57962DC34B to hkp://keyserver.ubuntu.com

C:\Softwares>gpg --keyserver keys.openpgp.org --send-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B
gpg: sending key 54673F57962DC34B to hkp://keys.openpgp.org

C:\Softwares>gpg --keyserver pgp.mit.edu --send-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B
gpg: sending key 54673F57962DC34B to hkp://pgp.mit.edu
gpg: keyserver send failed: No keyserver available   ← pgp.mit.edu is flaky, ignore this error
```

> **ℹ️ INFO:** `pgp.mit.edu` frequently returns errors — this is expected. As long as `keyserver.ubuntu.com` and `keys.openpgp.org` succeed, you are good.

### 3.5 — Export and Backup Your Secret Key

```
# Export to a binary file (keep this safe — NOT in git)
C:\Softwares>gpg --export-secret-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B > C:\Softwares\my-gpg-secret-key.gpg

# Export as ASCII text (for GitHub Actions secrets)
C:\Softwares>gpg --armor --export-secret-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B > C:\Softwares\private-key-text.txt
```

> **Note (Windows):** `~/my-gpg-secret-key.gpg` will fail on Windows because `~` is a Linux shortcut. Use a full path like `C:\Softwares\my-gpg-secret-key.gpg`.
> The `base64` command is also not available natively on Windows — use the `--armor` flag instead, which produces a readable ASCII text file.

To re-import on a new machine:

```bash
gpg --import my-gpg-secret-key.gpg
```

---

## Phase 4 — Generate a Portal Token and Configure settings.xml

Maven needs: (1) your Sonatype credentials to upload artifacts, and (2) your GPG config to sign them. Both are stored in `~/.m2/settings.xml` — **never** in `pom.xml`.

### 4.1 — Generate a Sonatype Central Portal Token

1. Log in to https://central.sonatype.com
2. Click your username/email → **"View Account"**
3. Scroll to **"User Token"** section → click **"Generate User Token"** (the token name used: `api-request-logging-publisher`)
4. Copy both the **Username Token** and **Password Token** — the password is shown **once only**

> **⚠️ WARNING:** The token gives anyone who has it the ability to publish under your namespace. Never commit it to GitHub or share it.

### 4.2 — Create or Edit `~/.m2/settings.xml`

| OS | Path |
|---|---|
| **Windows** | `C:\Users\<YourName>\.m2\settings.xml` |
| **macOS / Linux** | `~/.m2/settings.xml` |

Paste this complete content, replacing placeholder values:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!--
  ~/.m2/settings.xml
  ⚠  NEVER commit this file to Git — it contains credentials.

  HOW THIS CONNECTS TO pom.xml:
  ══════════════════════════════════════════════════════════════════
  <server id="central">           ← pom.xml: <distributionManagement>
    username/password (token)          <repository><id>central</id>
                                       central-publishing-maven-plugin
                                       <publishingServerId>central</publishingServerId>

  <server id="Yash@CentralPortal"> ← settings.xml profile property:
    passphrase (GPG passphrase)        gpg.passphraseServerId=Yash@CentralPortal
                                       → pom.xml maven-gpg-plugin reads it

  <server id="github-scm">        ← pom.xml:
    username/password (GitHub PAT)     <project.scm.id>github-scm</project.scm.id>
                                       maven-release-plugin uses for git push

  <profile id="release">          ← pom.xml: <profiles><profile id="release">
    gpg.keyname                        maven-gpg-plugin <keyname>${gpg.keyname}
    gpg.passphraseServerId             maven-gpg-plugin <passphraseServerId>${gpg.passphraseServerId}
  ══════════════════════════════════════════════════════════════════
-->
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
          https://maven.apache.org/xsd/settings-1.0.0.xsd">

  <servers>

    <!--
      SERVER 1 — Sonatype Central Portal upload credentials
      ───────────────────────────────────────────────────────
      id MUST MATCH pom.xml:
        <distributionManagement><repository><id>central</id>
        central-publishing-maven-plugin <publishingServerId>central</publishingServerId>
        <properties><sonatype.central.serverId>central</sonatype.central.serverId>

      How to get the token:
        central.sonatype.com → View Account → User Token → Generate User Token
        Token name used: api-request-logging-publisher
    -->
    <server>
      <id>central</id>
      <username>SONATYPE_TOKEN_USERNAME_HERE</username>
      <!--
        Plain text:  your-token-password
        Encrypted:   {COQLCE6DU6GtcS5P+sxpxqS5l7bnO9jBDkm5YU43OA=}
        To encrypt:  mvn --encrypt-password
      -->
      <password>SONATYPE_TOKEN_PASSWORD_HERE</password>
    </server>


    <!--
      SERVER 2 — GPG Passphrase
      ───────────────────────────────────────────────────────
      id MUST MATCH settings.xml profile property:
        <gpg.passphraseServerId>Yash@CentralPortal</gpg.passphraseServerId>

      Resolution chain:
        pom.xml maven-gpg-plugin reads ${gpg.passphraseServerId}
          → profile below resolves it to "Yash@CentralPortal"
          → Maven reads <passphrase> from THIS server entry

      This is the passphrase you chose during: gpg --full-generate-key
    -->
    <server>
      <id>Yash@CentralPortal</id>
      <!--
        Plain text:  your-gpg-passphrase
        Encrypted:   {XyvlhXaGx3XDwHZh7q0V6LhH5lEXbX+d5LQ1FHSP0Qk=}
        To encrypt:  mvn --encrypt-password
      -->
      <passphrase>YOUR_GPG_KEY_PASSPHRASE_HERE</passphrase>
    </server>


    <!--
      SERVER 3 — GitHub SCM (for maven-release-plugin)
      ───────────────────────────────────────────────────────
      id MUST MATCH pom.xml:
        <properties>
          <project.scm.id>github-scm</project.scm.id>
      Reference: https://stackoverflow.com/a/28284333/5081877

      How to get a GitHub PAT:
        GitHub → Settings → Developer Settings →
        Personal Access Tokens → Tokens (classic) →
        Generate new token → scope: repo (full)
        Format: ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
    -->
    <server>
      <id>github-scm</id>
      <username>Yash-777</username>
      <password>ghp_YOUR_GITHUB_PERSONAL_ACCESS_TOKEN_HERE</password>
    </server>

  </servers>


  <!--
    PROFILES — injects GPG key identity into the build
    ═══════════════════════════════════════════════════
    WHY here and not in pom.xml:
      • gpg.keyname is developer-specific — each person has their own key
      • Passphrase pointer is a secret — must never be in version-controlled pom.xml
      • Multiple developers can each have their own settings.xml with their own key

    The profile id "release" MUST MATCH pom.xml:
      <profiles><profile><id>release</id>
  -->
  <profiles>
    <profile>
      <id>release</id>
      <properties>

        <!--
          YOUR GPG KEY ID (16-character hex)
          ─────────────────────────────────────────────────────────
          READ BY pom.xml (release profile, maven-gpg-plugin):
            <configuration>
              <keyname>${gpg.keyname}</keyname>
            </configuration>

          HOW TO FIND IT:
            gpg --list-secret-keys --keyid-format=long
            Look for: sec rsa4096/54673F57962DC34B  ← the part after /

          YOUR ACTUAL KEY ID (from your session output):
            Full fingerprint : 32971A7B801E6A0F61F7C5BF54673F57962DC34B
            Short Key ID     : 54673F57962DC34B   ← use this
        -->
        <gpg.keyname>54673F57962DC34B</gpg.keyname>


        <!--
          GPG PASSPHRASE SERVER ID (pointer — not the actual passphrase)
          ─────────────────────────────────────────────────────────
          READ BY pom.xml (release profile, maven-gpg-plugin):
            <configuration>
              <passphraseServerId>${gpg.passphraseServerId}</passphraseServerId>
            </configuration>

          This value MUST MATCH the <server><id> in SERVER 2 above.
          Maven resolution:
            ${gpg.passphraseServerId}
              → "Yash@CentralPortal"    (from this property)
              → <server id="Yash@CentralPortal">  (from SERVER 2 above)
              → reads <passphrase>YOUR_GPG_KEY_PASSPHRASE_HERE</passphrase>

          DO NOT CHANGE unless you also rename the <server><id> in SERVER 2.
        -->
        <gpg.passphraseServerId>Yash@CentralPortal</gpg.passphraseServerId>

      </properties>
    </profile>
  </profiles>

</settings>
```

---

## Phase 5 — Configure Your pom.xml

Maven Central has strict metadata requirements. Every item below is required — validation will fail if any are missing.

### 5.1 — Required POM Metadata Checklist

| POM Element | Requirement |
|---|---|
| `<groupId>` | Must match your verified namespace: `io.github.yash-777` |
| `<artifactId>` | `api-request-logging-spring-boot-starter` |
| `<version>` | Must **NOT** end in `-SNAPSHOT` for Central releases. Use: `1.0.0` |
| `<name>` | Recommended: `${project.groupId}:${project.artifactId}` |
| `<description>` | A meaningful description |
| `<url>` | `https://github.com/Yash-777/api-request-logging` |
| `<licenses>` | At least one with `<name>`, `<url>`, `<distribution>repo</distribution>` |
| `<developers>` | At least one with `<name>` and `<email>` |
| `<scm>` | `<connection>`, `<developerConnection>`, and `<url>` — all required |
| `<inceptionYear>` | Year the project started: `2025` |

### 5.2 — Key pom.xml Properties

Note that `gpg.keyname` and `gpg.passphraseServerId` are **intentionally absent from pom.xml** — they live in `~/.m2/settings.xml` because they are developer-specific secrets:

```xml
<properties>
  <java.version>8</java.version>
  <maven.compiler.source>8</maven.compiler.source>
  <maven.compiler.target>8</maven.compiler.target>
  <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>

  <!-- Plugin versions — pinned for reproducible builds -->
  <maven-compiler-plugin.version>3.13.0</maven-compiler-plugin.version>
  <maven-source-plugin.version>3.3.1</maven-source-plugin.version>
  <maven-javadoc-plugin.version>3.6.3</maven-javadoc-plugin.version>
  <maven-gpg-plugin.version>3.2.4</maven-gpg-plugin.version>
  <maven-release-plugin.version>3.0.1</maven-release-plugin.version>
  <maven-surefire-plugin.version>3.2.5</maven-surefire-plugin.version>
  <central-publishing-plugin.version>0.9.0</central-publishing-plugin.version>

  <!-- GPG signing — key identity and passphrase server are in ~/.m2/settings.xml
       The maven-gpg-plugin reads ${gpg.keyname} and ${gpg.passphraseServerId}
       which are injected from the <profile id="release"> in settings.xml.
       This keeps secrets out of version-controlled source code. -->

  <!-- SCM auth — maps to <server id="github-scm"> in settings.xml
       Used by maven-release-plugin to push release tags to GitHub.
       See: https://stackoverflow.com/a/28284333/5081877 -->
  <project.scm.id>github-scm</project.scm.id>

  <!-- Central Portal server id — must match distributionManagement + plugin -->
  <sonatype.central.serverId>central</sonatype.central.serverId>
</properties>
```

### 5.3 — SCM Block (required)

```xml
<scm>
  <url>https://github.com/Yash-777/api-request-logging</url>
  <connection>scm:git:https://github.com/Yash-777/api-request-logging.git</connection>
  <developerConnection>scm:git:https://github.com/Yash-777/api-request-logging.git</developerConnection>
  <!-- release plugin replaces HEAD with the actual tag name during release:prepare -->
  <tag>HEAD</tag>
</scm>
```

### 5.4 — Release Profile (in pom.xml)

The `release` profile activates GPG signing and Central publishing **only** when you pass `-P release`. Normal `mvn install` never requires a GPG key:

```xml
<profiles>
  <profile>
    <id>release</id>
    <build>
      <plugins>

        <!-- GPG signing — signs all artifacts (.jar, -sources.jar, -javadoc.jar, .pom)
             ${gpg.keyname} and ${gpg.passphraseServerId} are resolved from
             settings.xml <profile id="release"> <properties> -->
        <plugin>
          <groupId>org.apache.maven.plugins</groupId>
          <artifactId>maven-gpg-plugin</artifactId>
          <version>${maven-gpg-plugin.version}</version>
          <executions>
            <execution>
              <id>sign-artifacts</id>
              <phase>verify</phase>
              <goals><goal>sign</goal></goals>
              <configuration>
                <keyname>${gpg.keyname}</keyname>
                <passphraseServerId>${gpg.passphraseServerId}</passphraseServerId>
                <!-- Suppresses interactive PIN dialog — required for CI/CD -->
                <gpgArguments>
                  <arg>--pinentry-mode</arg>
                  <arg>loopback</arg>
                </gpgArguments>
              </configuration>
            </execution>
          </executions>
        </plugin>

        <!-- Sonatype Central Portal publishing
             Replaces the legacy nexus-staging-maven-plugin (oss.sonatype.org — DEAD).
             publishingServerId → <server id="central"> in settings.xml
             autoPublish=true  → auto-promotes without manual Portal UI click
             waitUntil=published → blocks until artifact is fully live on Central -->
        <plugin>
          <groupId>org.sonatype.central</groupId>
          <artifactId>central-publishing-maven-plugin</artifactId>
          <version>${central-publishing-plugin.version}</version>
          <extensions>true</extensions>
          <configuration>
            <publishingServerId>${sonatype.central.serverId}</publishingServerId>
            <autoPublish>true</autoPublish>
            <waitUntil>published</waitUntil>
            <checksums>all</checksums>
            <deploymentName>${project.artifactId}-${project.version}</deploymentName>
          </configuration>
        </plugin>

      </plugins>
    </build>
  </profile>
</profiles>
```

---

## Phase 6 — Local Build and Smoke Test

```bash
# Navigate to your project
cd /path/to/api-request-logging

# Clean compile
mvn clean compile

# Run all tests
mvn clean test

# Install to local ~/.m2 repository (no GPG, no upload)
mvn clean install

# Run the demo app
mvn spring-boot:run
# Test: curl -X POST http://localhost:8080/api-request-logging-demo/api/orders \
#      -H "Content-Type: application/json" \
#      -H "X-Request-ID: test-001" \
#      -d '{"customerId":"C-101","itemName":"Laptop","amount":999.99}'
# Stop: Ctrl+C
```

---

## Phase 7 — Test GPG Signing Before Deploy

```bash
# Build + sign all artifacts locally (no upload)
mvn clean verify -P release
```

After this, check `target/` — you should see `.asc` signature files:

```
target/
├── api-request-logging-spring-boot-starter-1.0.0.jar
├── api-request-logging-spring-boot-starter-1.0.0.jar.asc        ← GPG signature
├── api-request-logging-spring-boot-starter-1.0.0-sources.jar
├── api-request-logging-spring-boot-starter-1.0.0-sources.jar.asc
├── api-request-logging-spring-boot-starter-1.0.0-javadoc.jar
└── api-request-logging-spring-boot-starter-1.0.0-javadoc.jar.asc
```

> **⚠️ If GPG prompts for passphrase interactively:** The `<passphraseServerId>` in `settings.xml` profile does not match the `<server><id>` above it, OR the `<passphrase>` tag is wrong. Double-check both match exactly: `Yash@CentralPortal`.

---

## Phase 8 — Deploy to Maven Central

```bash
mvn clean deploy -P release
```

A successful deploy looks like:

```
[INFO] --- central-publishing-maven-plugin:0.9.0:publish ---
[INFO] Using Central baseUrl: https://central.sonatype.com
[INFO] Using credentials from server id central in settings.xml
[INFO] Staging 6 files...
[INFO] Created bundle: target/central-publishing/central-bundle.zip
[INFO] Going to upload central-bundle.zip
[INFO] Uploaded bundle successfully, deploymentId: 9590fb21-a026-...
[INFO] Waiting until Deployment is validated...
[INFO] Deployment has been validated.
[INFO] Auto-publishing deployment...
[INFO] Deployment is PUBLISHED.
[INFO] BUILD SUCCESS
```

Monitor at: https://central.sonatype.com/publishing/deployments

Status flow: `Validating` → `Validated` → `Publishing` → `Published`

> **⚠️ Once Published — Immutable Forever.** Once your artifact is published to Maven Central it **CANNOT** be deleted, modified, or replaced. If you made a mistake, publish a new version (e.g. `1.0.1`).

---

## Phase 9 — Verify Your Artifact on Maven Central

After a successful publish, your artifact appears on Maven Central within ~30 minutes.

**Search:**

```
https://central.sonatype.com/search?q=io.github.yash-777
```

**Direct repository URL:**

```
https://repo.maven.apache.org/maven2/io/github/yash-777/api-request-logging-spring-boot-starter/1.0.0/
```

**Test as a dependency in another project:**

```xml
<dependency>
  <groupId>io.github.yash-777</groupId>
  <artifactId>api-request-logging-spring-boot-starter</artifactId>
  <version>1.0.0</version>
</dependency>
```

---

## Phase 10 — Full Maven Release Workflow

The `maven-release-plugin` automates version bumping, Git tagging, and deploying in one command pair.

| Command | What It Does |
|---|---|
| `mvn release:prepare -P release` | Checks for uncommitted changes. Prompts for release + next dev version. Updates `pom.xml`. Commits and **tags** in Git. Pushes tag to GitHub. |
| `mvn release:perform -P release` | Checks out the tagged commit. Runs `mvn deploy -P release` on the tagged code. Uploads to Maven Central. |
| `mvn release:rollback` | Undoes a failed `prepare` (removes tag, restores `pom.xml`). |
| `mvn release:clean` | Removes `release.properties` and backup pom files. |

```bash
# Step 1: Ensure clean working directory
git status

# Step 2: Prepare the release
mvn release:prepare -P release
# Prompts:
#   "What is the release version?"  → accept: 1.0.0
#   "What is SCM release tag?"      → accept: api-request-logging-spring-boot-starter/1.0.0
#   "What is the new dev version?"  → accept: 1.0.1-SNAPSHOT

# Step 3: Deploy the tagged release
mvn release:perform -P release

# Rollback if prepare failed:
mvn release:rollback
mvn release:clean
```

> **Tag format:** `api-request-logging-spring-boot-starter/1.0.0` — visible on your GitHub Releases page.

---

## Appendix A — GPG Configuration Files & Advanced Setup

### A.1 — GPG Home Directory

| OS | Path |
|---|---|
| **Windows** | `C:\Users\<YourName>\AppData\Roaming\gnupg\` |
| **macOS** | `~/.gnupg/` |
| **Linux** | `~/.gnupg/` |

Key files inside:

| File | Purpose |
|---|---|
| `pubring.kbx` | Public keyring |
| `private-keys-v1.d/` | Private key files |
| `openpgp-revocs.d/` | Revocation certificates — use if key is compromised |
| `gpg.conf` | Main GPG config — set default keyserver, digest algorithm |
| `gpg-agent.conf` | Passphrase caching and pinentry program settings |

### A.2 — Recommended `~/.gnupg/gpg.conf`

```ini
# Use SHA-512 as digest algorithm
cert-digest-algo SHA512
personal-digest-preferences SHA512 SHA384 SHA256

# Default keyserver
keyserver hkps://keyserver.ubuntu.com

# Show fingerprints in listings
with-fingerprint

# Longer key ID format
keyid-format 0xlong

# Suppress version in ASCII output
no-emit-version
```

### A.3 — Recommended `~/.gnupg/gpg-agent.conf`

```ini
# Cache passphrase for 1 hour
default-cache-ttl 3600
max-cache-ttl 28800

# CRITICAL for Maven: allows --pinentry-mode loopback
# Required for maven-gpg-plugin to supply passphrase non-interactively
allow-loopback-pinentry
```

Reload agent after changes:

```bash
gpg-connect-agent reloadagent /bye
# or:
gpgconf --kill gpg-agent
gpgconf --launch gpg-agent
```

### A.4 — Fix GPG Home Directory Permissions (Linux/macOS)

```bash
chmod 700 ~/.gnupg
chmod 600 ~/.gnupg/*
```

### A.5 — Key Expiry and Renewal

```bash
gpg --edit-key 54673F57962DC34B
# Inside gpg> prompt:
gpg> expire
# New expiry: 2y
gpg> key 1
gpg> expire
# New expiry: 2y
gpg> save

# Re-send updated public key to keyservers:
gpg --keyserver keyserver.ubuntu.com --send-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B
gpg --keyserver keys.openpgp.org --send-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B
```

---

## Appendix B — Encrypting Passwords in settings.xml

Storing plain-text passwords in `settings.xml` is a security risk. Maven supports built-in encryption:

**Step 1 — Create master password file `~/.m2/settings-security.xml`:**

```bash
mvn --encrypt-master-password
# Enter a strong master passphrase when prompted
# Output: {jSMOWnoPFgsHVpMvz5VrIt5kRbzGpI8u+9EF1iFQyJQ=}
```

```xml
<!-- ~/.m2/settings-security.xml -->
<settingsSecurity>
  <master>{jSMOWnoPFgsHVpMvz5VrIt5kRbzGpI8u+9EF1iFQyJQ=}</master>
</settingsSecurity>
```

**Step 2 — Encrypt each credential:**

```bash
mvn --encrypt-password
# Enter Sonatype portal token password → {COQLCE6DU6GtcS5P+...}

mvn --encrypt-password
# Enter GPG passphrase → {XyvlhXaGx3XDwHZh7q0V6...}

mvn --encrypt-password
# Enter GitHub PAT → {another-encrypted-value=}
```

Replace plain-text values in `settings.xml` with the encrypted `{...}` strings. Maven decrypts them automatically at build time.

---

## Appendix C — Creating a GitHub Release After Deploy

After `mvn release:perform`, Maven pushes a Git tag. Create a GitHub Release from it:

**Step 1 — Verify the tag:**

```bash
git tag
# Should show: api-request-logging-spring-boot-starter/1.0.0

git ls-remote --tags origin
# Confirms it was pushed to GitHub
```

**Step 2 — Create the GitHub Release:**

1. Go to https://github.com/Yash-777/api-request-logging
2. Click **"Releases"** → **"Draft a new release"**
3. Choose tag: `api-request-logging-spring-boot-starter/1.0.0`
4. Title: `v1.0.0 — Initial Release`
5. Add dependency snippet to description
6. Click **"Publish release"**

**Step 3 — Add a Maven Central badge to README:**

```markdown
[![Maven Central](https://img.shields.io/maven-central/v/io.github.yash-777/api-request-logging-spring-boot-starter.svg)](https://search.maven.org/artifact/io.github.yash-777/api-request-logging-spring-boot-starter)
```

---

## Appendix D — Maven Exceptions & Known Errors

### GPG Errors

| Error | Fix |
|---|---|
| `gpg: signing failed: No secret key` | `gpg.keyname` in `settings.xml` profile doesn't match your keyring. Run `gpg --list-secret-keys --keyid-format=long` and copy the 16-char Key ID. |
| `gpg: signing failed: Inappropriate ioctl for device` | Add `--pinentry-mode loopback` to `maven-gpg-plugin` `<gpgArguments>` (already in provided `pom.xml`). |
| `gpg: WARNING: unsafe permissions on homedir` | Run: `chmod 700 ~/.gnupg && chmod 600 ~/.gnupg/*` |
| `No passphrase given / pinentry cancelled` | `passphraseServerId` in `settings.xml` profile does not match `<server><id>`. Both must be exactly `Yash@CentralPortal`. |
| `gpg: keyserver send failed: No keyserver available` | `pgp.mit.edu` is frequently down — ignore this error. As long as `keyserver.ubuntu.com` succeeded, you are fine. |
| `gpg: key expired` | Extend: `gpg --edit-key <KEYID>` then `expire` command. Re-send to keyservers after. |

### Maven Release Plugin Errors

| Error | Fix |
|---|---|
| `Cannot prepare the release because you have local modifications` | `git status` → commit or stash all changes. `target/`, `docs/`, `README.md`, `LICENSE` are excluded via `checkModificationExcludes`. |
| `Could not push to the remote Git repository (403)` | GitHub PAT in `settings.xml` expired. Generate a new one at github.com/settings/tokens. |
| `release.properties already exists` | Run `mvn release:rollback` then `mvn release:clean`. |
| `The version X.Y.Z is already deployed` | Maven Central is immutable. Bump version: `mvn versions:set -DnewVersion=1.0.1`. |
| `SCM Authentication failed` | `project.scm.id` in `pom.xml` (`github-scm`) must match a `<server><id>` in `settings.xml`. |

### Central Portal Validation Errors

| Validation Failure | Fix |
|---|---|
| `Missing required POM element: <name>` | Add `<name>${project.groupId}:${project.artifactId}</name>` |
| `Missing required POM element: <description>` | Add `<description>` element |
| `Missing required POM element: <url>` | Add `<url>https://github.com/Yash-777/api-request-logging</url>` |
| `Missing required POM element: <licenses>` | Add full `<licenses><license>` block with `<distribution>repo</distribution>` |
| `Missing required POM element: <developers>` | Add `<developers><developer>` with `<name>` and `<email>` |
| `Missing required POM element: <scm>` | Add `<scm>` block with all three sub-elements |
| `Missing sources JAR` | Verify `maven-source-plugin` is in `pom.xml` `<build><plugins>` |
| `Missing javadoc JAR` | Verify `maven-javadoc-plugin` is in `pom.xml` `<build><plugins>` |
| `Version ending in -SNAPSHOT` | Remove `-SNAPSHOT` from `<version>` |
| `Invalid PGP signature` | Verify GPG key is published to keyservers and not expired |
| `403 — namespace not verified` | `groupId` in `pom.xml` must match a verified namespace on `central.sonatype.com` |

---

## Appendix E — Annotated pom.xml Walkthrough

### How settings.xml properties connect to pom.xml

```
settings.xml                               pom.xml consumer
──────────────────────────────────────────────────────────────────────
<server id="central">                  ←── <distributionManagement>
  username (portal token username)              <repository><id>central</id>
  password (portal token password)         central-publishing-maven-plugin
                                             <publishingServerId>central</publishingServerId>

<server id="Yash@CentralPortal">       ←── maven-gpg-plugin (via profile property)
  passphrase (GPG passphrase)               <passphraseServerId>${gpg.passphraseServerId}</passphraseServerId>
                                            resolved from profile → "Yash@CentralPortal"

<server id="github-scm">              ←── <properties>
  username (GitHub login)                   <project.scm.id>github-scm</project.scm.id>
  password (GitHub PAT)                     maven-release-plugin git push

<profile id="release">                ←── <profiles><profile id="release">
  gpg.keyname                               maven-gpg-plugin
    54673F57962DC34B                          <keyname>${gpg.keyname}</keyname>

  gpg.passphraseServerId                    maven-gpg-plugin
    Yash@CentralPortal                        <passphraseServerId>${gpg.passphraseServerId}</passphraseServerId>
                                              → reads passphrase from server above
```

### Why dependency scopes matter

| Scope | Meaning | Used for |
|---|---|---|
| `provided` | Available at compile/test; NOT included in published JAR | `spring-boot-starter-web`, `jackson-databind` — consumer already has these |
| `optional` | Included at compile; NOT transitively inherited | `spring-boot-configuration-processor` — IDE metadata only |
| `test` | Only during test execution | `spring-boot-starter-test`, `junit-jupiter-api` |
| `compile` (default) | Included everywhere, pulled in by consumers | Not used — keeps the starter lightweight |

---

## Appendix F — GitHub Actions CI/CD

**Step 1 — Store secrets at:** https://github.com/Yash-777/api-request-logging/settings/secrets/actions

| Secret Name | Value |
|---|---|
| `SONATYPE_TOKEN_USERNAME` | Portal token username |
| `SONATYPE_TOKEN_PASSWORD` | Portal token password |
| `GPG_PRIVATE_KEY` | Output of: `gpg --armor --export-secret-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B` (the `private-key-text.txt` file) |
| `GPG_PASSPHRASE` | Your GPG key passphrase |

**Step 2 — Create `.github/workflows/release.yml`:**

```yaml
name: Release to Maven Central

on:
  workflow_dispatch:
    inputs:
      version:
        description: "Release version (e.g. 1.0.0)"
        required: true

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout source
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Set up Java 17
        uses: actions/setup-java@v4
        with:
          java-version: "17"
          distribution: "temurin"
          cache: maven

      - name: Configure Git identity
        run: |
          git config user.email "yashwanth.merugu@gmail.com"
          git config user.name "Yash-777"

      - name: Import GPG key
        run: echo "${{ secrets.GPG_PRIVATE_KEY }}" | gpg --import --batch

      - name: Write Maven settings.xml
        run: |
          mkdir -p ~/.m2
          cat > ~/.m2/settings.xml << EOF
          <settings>
            <servers>
              <server>
                <id>central</id>
                <username>${{ secrets.SONATYPE_TOKEN_USERNAME }}</username>
                <password>${{ secrets.SONATYPE_TOKEN_PASSWORD }}</password>
              </server>
              <server>
                <id>Yash@CentralPortal</id>
                <passphrase>${{ secrets.GPG_PASSPHRASE }}</passphrase>
              </server>
              <server>
                <id>github-scm</id>
                <username>Yash-777</username>
                <password>${{ secrets.GITHUB_TOKEN }}</password>
              </server>
            </servers>
            <profiles>
              <profile>
                <id>release</id>
                <properties>
                  <gpg.keyname>54673F57962DC34B</gpg.keyname>
                  <gpg.passphraseServerId>Yash@CentralPortal</gpg.passphraseServerId>
                </properties>
              </profile>
            </profiles>
          </settings>
          EOF

      - name: Deploy to Maven Central
        run: mvn clean deploy -P release --no-transfer-progress
        env:
          GPG_PASSPHRASE: ${{ secrets.GPG_PASSPHRASE }}
```

---

## Appendix G — Pre-Release Checklist

Run through this before every deployment:

- [ ] `<version>` in `pom.xml` is **NOT** `-SNAPSHOT` → `grep "<version>" pom.xml`
- [ ] `groupId` is `io.github.yash-777` (lowercase)
- [ ] All code committed → `git status` shows "nothing to commit"
- [ ] Tests pass → `mvn clean test` shows BUILD SUCCESS
- [ ] GPG key is **not** expired → `gpg --list-keys` → check `[expires:]` date
- [ ] GPG public key on keyservers → `gpg --keyserver keyserver.ubuntu.com --recv-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B`
- [ ] `settings.xml` has all 3 server entries with correct IDs
- [ ] GPG signing works → `mvn clean verify -P release` → check `target/` for `.asc` files
- [ ] Portal token is valid → log in to `central.sonatype.com` → navigate to Deployments
- [ ] Namespace is verified → `central.sonatype.com/publishing/namespaces` shows `io.github.yash-777` as "Verified"
- [ ] README dependency snippet updated with new version and `io.github.yash-777` groupId
- [ ] Deploy completed → `mvn clean deploy -P release` → BUILD SUCCESS, deployment PUBLISHED
- [ ] Artifact visible → https://search.maven.org (search `io.github.yash-777`)
- [ ] GitHub Release created → https://github.com/Yash-777/api-request-logging/releases

---

## Quick Reference — All Commands

```bash
# ─── Phase 3: GPG Setup ──────────────────────────────────────────────────────
gpg --full-generate-key
gpg --list-secret-keys --keyid-format=long              # note your Key ID
gpg --keyserver keyserver.ubuntu.com --send-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B
gpg --keyserver keys.openpgp.org     --send-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B
gpg --armor --export-secret-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B > private-key-text.txt

# ─── Phase 6: Local Build ────────────────────────────────────────────────────
mvn clean install                                        # build + local install

# ─── Phase 7: Test Signing ───────────────────────────────────────────────────
mvn clean verify -P release                             # build + sign (no upload)

# ─── Phase 8: Deploy ─────────────────────────────────────────────────────────
mvn clean deploy -P release                             # build + sign + upload

# ─── Phase 10: Full Maven Release Workflow ───────────────────────────────────
mvn release:prepare -P release                          # tag + version bump
mvn release:perform -P release                          # deploy tagged release

# ─── Rollback if needed ──────────────────────────────────────────────────────
mvn release:rollback                                    # undo prepare
mvn release:clean                                       # remove temp files

# ─── Version bump (without release plugin) ───────────────────────────────────
mvn versions:set -DnewVersion=1.0.1
mvn versions:commit
```

---

## Reference Links

| Resource | URL |
|---|---|
| Sonatype Central Portal | https://central.sonatype.com |
| Central Portal Registration | https://central.sonatype.com/register |
| Namespace Registration Guide | https://central.sonatype.org/register/namespace/ |
| Central Publishing Requirements | https://central.sonatype.org/publish/requirements/ |
| Maven Publishing via Plugin | https://central.sonatype.org/publish/publish-portal-maven/ |
| Generate Portal Token | https://central.sonatype.org/publish/generate-portal-token/ |
| GPG Requirements | https://central.sonatype.org/publish/requirements/gpg/ |
| What happened to OSSRH? | https://central.sonatype.org/faq/what-happened-to-issues-sonatype-org/ |
| GnuPG Downloads | https://www.gnupg.org/download/ |
| Maven Guide to Central Upload | https://maven.apache.org/repository/guide-central-repository-upload.html |
| Maven Project Info (SCM) | https://maven.apache.org/scm/project-info.html |
| project.scm.id explained | https://stackoverflow.com/a/28284333/5081877 |
| GPG Configuration Files | https://www.gnupg.org/documentation/manuals/gnupg/GPG-Configuration.html |
| Your SeleniumWebDrivers on Central | https://repo.maven.apache.org/maven2/io/github/Yash-777/SeleniumWebDrivers/1.0.0/ |
| SeleniumWebDrivers GPG Wiki | https://github.com/Yash-777/SeleniumWebDrivers/wiki/Maven-Central-GPG-settings |
| SeleniumWebDrivers Sign Wiki | https://github.com/Yash-777/SeleniumWebDrivers/wiki/Sign-Files-with-GPG-PGP |
| SeleniumWebDrivers Release Wiki | https://github.com/Yash-777/SeleniumWebDrivers/wiki/Maven-Release |
| This project GitHub | https://github.com/Yash-777/api-request-logging |
| YouTube Tutorial (similar project) | https://youtu.be/bxP9IuJbcDQ |

---

*Generated March 2026 · Based on proven [[SeleniumWebDrivers 1.0.0](https://repo.maven.apache.org/maven2/io/github/Yash-777/SeleniumWebDrivers/1.0.0/)](https://repo.maven.apache.org/maven2/io/github/Yash-777/SeleniumWebDrivers/1.0.0/) release experience*