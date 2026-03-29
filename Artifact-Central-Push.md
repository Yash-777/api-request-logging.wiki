

<img width="1918" height="683" alt="image" src="https://github.com/user-attachments/assets/6fe8d416-8112-4f6d-947b-56a7ed3fee57" />

<img width="1918" height="692" alt="image" src="https://github.com/user-attachments/assets/72c7dfb0-efb7-4af8-b071-d7f6a5592267" />

<img width="1917" height="508" alt="image" src="https://github.com/user-attachments/assets/bb34c774-e4fd-4e6c-afec-92ae80b0b275" />


| Token Generation | `api-request-logging-publisher` |
| :-- | :-- |
| <img width="1915" height="475" alt="image" src="https://github.com/user-attachments/assets/10ece05a-381a-4629-ae42-b923a9097230" /> | <img width="1915" height="417" alt="image" src="https://github.com/user-attachments/assets/4bb7fd24-71fe-44de-b1c5-beae4b76874d" /> |
| <img width="751" height="655" alt="image" src="https://github.com/user-attachments/assets/36099e05-9556-42de-a8de-438e36584330" /> | <img width="996" height="657" alt="image" src="https://github.com/user-attachments/assets/f3f26034-0910-4451-bf24-b7feab77d48d" /> |

<details><summary>Full Log of GPG Keys</summary>

```cmd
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

C:\Softwares>gpg --full-generate-key
gpg (GnuPG) 2.5.18; Copyright (C) 2025 g10 Code GmbH
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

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
We need to generate a lot of random bytes. It is a good idea to perform
some other action (type on the keyboard, move the mouse, utilize the
disks) during the prime generation; this gives the random number
generator a better chance to gain enough entropy.
We need to generate a lot of random bytes. It is a good idea to perform
some other action (type on the keyboard, move the mouse, utilize the
disks) during the prime generation; this gives the random number
generator a better chance to gain enough entropy.
gpg: directory 'C:\\Users\\srika\\AppData\\Roaming\\gnupg\\openpgp-revocs.d' created
gpg: revocation certificate stored as 'C:\\Users\\srika\\AppData\\Roaming\\gnupg\\openpgp-revocs.d\\32971A7B801E6A0F61F7C5BF54673F57962DC34B.rev'
public and secret key created and signed.

pub   rsa4096 2026-03-28 [SC]
      32971A7B801E6A0F61F7C5BF54673F57962DC34B
uid                      Yashwanth <yashwanth.merugu@gmail.com>
sub   rsa4096 2026-03-28 [E]
      58ABA4D53C5A95AF9C3A64C4D3E67DA56728873F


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
      32971A7B801E6A0F61F7C5BF54673F57962DC34B
uid                 [ultimate] Yashwanth <yashwanth.merugu@gmail.com>
ssb   rsa4096/D3E67DA56728873F 2026-03-28 [E]
      58ABA4D53C5A95AF9C3A64C4D3E67DA56728873F


C:\Softwares>gpg --keyserver keyserver.ubuntu.com --send-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B
gpg: sending key 54673F57962DC34B to hkp://keyserver.ubuntu.com

C:\Softwares>gpg --keyserver keys.openpgp.org --send-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B
gpg: sending key 54673F57962DC34B to hkp://keys.openpgp.org

C:\Softwares>gpg --keyserver pgp.mit.edu --send-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B
gpg: sending key 54673F57962DC34B to hkp://pgp.mit.edu
gpg: keyserver send failed: No keyserver available
gpg: keyserver send failed: No keyserver available

C:\Softwares>gpg --export-secret-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B > ~/my-gpg-secret-key.gpg
The system cannot find the path specified.

C:\Softwares>gpg --export-secret-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B > C:\Softwares/my-gpg-secret-key.gpg

C:\Softwares>gpg --armor --export-secret-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B | base64 > C:\Softwares\private-key.txt
'base64' is not recognized as an internal or external command,
operable program or batch file.

C:\Softwares>gpg --armor --export-secret-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B > C:\Softwares\private-key-text.txt
```

</details>






> Generate Your GPG Key Pair

Run the following command. GnuPG will ask you a few questions interactively: `gpg --full-generate-key`

```dos
C:\Softwares>gpg --full-generate-key
gpg (GnuPG) 2.5.18; Copyright (C) 2025 g10 Code GmbH
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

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
We need to generate a lot of random bytes. It is a good idea to perform
some other action (type on the keyboard, move the mouse, utilize the
disks) during the prime generation; this gives the random number
generator a better chance to gain enough entropy.
We need to generate a lot of random bytes. It is a good idea to perform
some other action (type on the keyboard, move the mouse, utilize the
disks) during the prime generation; this gives the random number
generator a better chance to gain enough entropy.
gpg: directory 'C:\\Users\\srika\\AppData\\Roaming\\gnupg\\openpgp-revocs.d' created
gpg: revocation certificate stored as 'C:\\Users\\srika\\AppData\\Roaming\\gnupg\\openpgp-revocs.d\\32971A7B801E6A0F61F7C5BF54673F57962DC34B.rev'
public and secret key created and signed.

pub   rsa4096 2026-03-28 [SC]
      32971A7B801E6A0F61F7C5BF54673F57962DC34B
uid                      Yashwanth <yashwanth.merugu@gmail.com>
sub   rsa4096 2026-03-28 [E]
      58ABA4D53C5A95AF9C3A64C4D3E67DA56728873F
```

> ⚠️ WARNING: Save your Key ID and Passphrase safely
The Key ID is the 16-character hex string shown after "key" on the "marked as ultimately trusted" line — e.g. ADFF18D60ABF0188. You will need it in your pom.xml and settings.xml. Your passphrase must be stored securely — without it you cannot sign artifacts.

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
      32971A7B801E6A0F61F7C5BF54673F57962DC34B
uid                 [ultimate] Yashwanth <yashwanth.merugu@gmail.com>
ssb   rsa4096/D3E67DA56728873F 2026-03-28 [E]
      58ABA4D53C5A95AF9C3A64C4D3E67DA56728873F


C:\Softwares>gpg --keyserver keyserver.ubuntu.com --send-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B
gpg: sending key 54673F57962DC34B to hkp://keyserver.ubuntu.com

C:\Softwares>gpg --keyserver keys.openpgp.org --send-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B
gpg: sending key 54673F57962DC34B to hkp://keys.openpgp.org

C:\Softwares>gpg --keyserver pgp.mit.edu --send-keys 32971A7B801E6A0F61F7C5BF54673F57962DC34B
gpg: sending key 54673F57962DC34B to hkp://pgp.mit.edu
gpg: keyserver send failed: No keyserver available
gpg: keyserver send failed: No keyserver available
```

------


#### Register a Namespace

```
Navigate to Namespace Registration
 • Log in to https://central.sonatype.com
 • Click your username/email in the top-right corner.
 • Click "View Namespaces" from the dropdown.
 • Click "Add Namespace".
```

| https://central.sonatype.com/search?q=io.github.yash-777 <br/> <img width="1300" height="300" alt="image" src="https://github.com/user-attachments/assets/d2bfa234-95f8-4e73-bff2-837366bc7a73" /> |
| :-- |
| <img width="1300" height="500" alt="image" src="https://github.com/user-attachments/assets/1789f92e-0ca6-4906-a9fc-d1087a59ed3e" /> |
| Sonatype may have already auto-verified **`io.github.yash-777`** when you signed up. Check the Namespaces page first — if it shows "Verified", skip the temporary repository step. <br/> https://central.sonatype.com/namespace/io.github.Yash-777 |
| <img width="900" height="300" alt="image" src="https://github.com/user-attachments/assets/4867113b-572c-40f5-80fd-32682f0d88c6" /> |

#### Install GPG and Generate Your Signing Key

All artifacts uploaded to Maven Central must be cryptographically signed with GPG/PGP. This proves to users that the files they download were not tampered with after you built them. You need a GPG key pair: a private key (kept secret) and a public key (shared with the world).

GnuPG binary releases:

Windows: Download **Gpg4win** from `https://www.gnupg.org/download/`  →  Run the installer  →  GPG is added to PATH automatically

GnuPG (Required): This is the core command-line tool. It is mandatory for the **`gpg --gen-key`** command you are trying to run. By default checked and no-option to uncheckit.
 * Install location `C:\Program Files\Gpg4win`

<img width="618" height="477" alt="image" src="https://github.com/user-attachments/assets/c0ff7b48-1ad6-4681-af79-ba7df2b3d36a" />

After installation:

```cmd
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
