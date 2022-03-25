A little play using KeyStorePlay to discover java security evolution between each release. I generated a diff of security services and default security properties between all installed version in my mac. It compare the latest sub-version of each major version.

```
mkdir /tmp/sp
previous=""
:> /tmp/alldiffs.md
for JAVA_HOME in $(for v in 1.8 9 10 11 12 13 14 15 16 17 18 ; do /usr/libexec/java_home -v $v ; done) ; do
    jvm=${JAVA_HOME%/Contents/Home}
    jvm=${jvm#/Library/Java/JavaVirtualMachines/}
    java -jar target/keystoreplay.jar -s -P > /tmp/sp/$jvm
    if [ -n "$previous" ] ; then
        (printf '# %s\n\n```\n' $jvm
        diff /tmp/sp/$previous /tmp/sp/$jvm
        printf '```\n\n'
        ) >> /tmp/alldiffs.md
    fi
    previous=$jvm
done
```

# jdk-9.0.4.jdk

```
38d37
<     RSASSA-PSS: [SunRsaSign]
45c44
<     LDAP: [SUN]
---
>     LDAP: [JdkLDAP]
112d110
<     RSASSA-PSS: [SunRsaSign]
141d138
<     RSASSA-PSS: [SunRsaSign]
148c145
<     PKCS12: [SunJSSE]
---
>     PKCS12: [SUN, SunJSSE]
156a154,155
>     HmacSHA512/224: [SunJCE]
>     HmacSHA512/256: [SunJCE]
173a173,176
>     SHA3-224: [SUN]
>     SHA3-256: [SUN]
>     SHA3-384: [SUN]
>     SHA3-512: [SUN]
176a180,182
>     DTLS: [SunJSSE]
>     DTLSv1.0: [SunJSSE]
>     DTLSv1.2: [SunJSSE]
182d187
<     TLSv1.3: [SunJSSE]
187c192
<     GSSAPI: [SunSASL]
---
>     GSSAPI: [JdkSASL]
193c198
<     GSSAPI: [SunSASL]
---
>     GSSAPI: [JdkSASL]
220a226
>     DRBG: [SUN]
229a236
>     NONEwithDSAinP1363Format: [SUN]
231c238
<     RSASSA-PSS: [SunRsaSign]
---
>     NONEwithECDSAinP1363Format: [SunEC]
232a240
>     SHA1withDSAinP1363Format: [SUN]
233a242
>     SHA1withECDSAinP1363Format: [SunEC]
235a245
>     SHA224withDSAinP1363Format: [SUN]
236a247
>     SHA224withECDSAinP1363Format: [SunEC]
238a250
>     SHA256withDSAinP1363Format: [SUN]
239a252
>     SHA256withECDSAinP1363Format: [SunEC]
241a255
>     SHA384withECDSAinP1363Format: [SunEC]
243,244d256
<     SHA512/224withRSA: [SunRsaSign]
<     SHA512/256withRSA: [SunRsaSign]
245a258
>     SHA512withECDSAinP1363Format: [SunEC]
268,272c281,284
< jdk.certpath.disabledAlgorithms=MD2, MD5, SHA1 jdkCA & usage TLSServer, RSA keySize < 1024, DSA keySize < 1024, EC keySize < 224, include jdk.disabled.namedCurves
< jdk.jar.disabledAlgorithms=MD2, MD5, RSA keySize < 1024, DSA keySize < 1024, include jdk.disabled.namedCurves
< jdk.disabled.namedCurves=secp112r1, secp112r2, secp128r1, secp128r2, secp160k1, secp160r1, secp160r2, secp192k1, secp192r1, secp224k1, secp224r1, secp256k1, sect113r1, sect113r2, sect131r1, sect131r2, sect163k1, sect163r1, sect163r2, sect193r1, sect193r2, sect233k1, sect233r1, sect239k1, sect283k1, sect283r1, sect409k1, sect409r1, sect571k1, sect571r1, X9.62 c2tnb191v1, X9.62 c2tnb191v2, X9.62 c2tnb191v3, X9.62 c2tnb239v1, X9.62 c2tnb239v2, X9.62 c2tnb239v3, X9.62 c2tnb359v1, X9.62 c2tnb431r1, X9.62 prime192v2, X9.62 prime192v3, X9.62 prime239v1, X9.62 prime239v2, X9.62 prime239v3, brainpoolP256r1, brainpoolP320r1, brainpoolP384r1, brainpoolP512r1
< jdk.sasl.disabledMechanisms=
< jdk.tls.disabledAlgorithms=SSLv3, TLSv1, TLSv1.1, RC4, DES, MD5withRSA, DH keySize < 1024, EC keySize < 224, 3DES_EDE_CBC, anon, NULL, include jdk.disabled.namedCurves
---
> crypto.policy=unlimited
> jdk.certpath.disabledAlgorithms=MD2, MD5, SHA1 jdkCA & usage TLSServer, RSA keySize < 1024, DSA keySize < 1024, EC keySize < 224
> jdk.jar.disabledAlgorithms=MD2, MD5, RSA keySize < 1024, DSA keySize < 1024
> jdk.tls.disabledAlgorithms=SSLv3, RC4, MD5withRSA, DH keySize < 1024, EC keySize < 224, DES40_CBC, RC4_40
274,276c286
< jdk.tls.keyLimits=AES/GCM/NoPadding KeyUpdate 2^37
< jceks.key.serialFilter=java.lang.Enum;java.security.KeyRep;java.security.KeyRep$Type;javax.crypto.spec.SecretKeySpec;!*
< securerandom.strongAlgorithms=NativePRNGBlocking:SUN
---
> securerandom.strongAlgorithms=NativePRNGBlocking:SUN,DRBG:SUN
```

# jdk-10.0.2.jdk

```
284c284
< jdk.tls.disabledAlgorithms=SSLv3, RC4, MD5withRSA, DH keySize < 1024, EC keySize < 224, DES40_CBC, RC4_40
---
> jdk.tls.disabledAlgorithms=SSLv3, RC4, MD5withRSA, DH keySize < 1024, EC keySize < 224, DES40_CBC, RC4_40, 3DES_EDE_CBC
285a286
> jceks.key.serialFilter=java.base/java.lang.Enum;java.base/java.security.KeyRep;java.base/java.security.KeyRep$Type;java.base/javax.crypto.spec.SecretKeySpec;!*
```

# temurin-11.jdk

```
10a11
>     ChaCha20-Poly1305: [SunJCE]
18d18
<     PBE: [SunJCE]
37a38
>     RSASSA-PSS: [SunRsaSign, SunJSSE]
70a72,73
>     ChaCha20: [SunJCE]
>     ChaCha20-Poly1305: [SunJCE]
105a109,111
>     X25519: [SunEC]
>     X448: [SunEC]
>     XDH: [SunEC]
110a117,120
>     RSASSA-PSS: [SunRsaSign, SunJSSE]
>     X25519: [SunEC]
>     X448: [SunEC]
>     XDH: [SunEC]
114a125
>     ChaCha20: [SunJCE]
138a150,153
>     RSASSA-PSS: [SunRsaSign, SunJSSE]
>     X25519: [SunEC]
>     X448: [SunEC]
>     XDH: [SunEC]
148a164,169
>     HmacPBESHA224: [SunJCE]
>     HmacPBESHA256: [SunJCE]
>     HmacPBESHA384: [SunJCE]
>     HmacPBESHA512: [SunJCE]
>     HmacPBESHA512/224: [SunJCE]
>     HmacPBESHA512/256: [SunJCE]
187a209
>     TLSv1.3: [SunJSSE]
238a261
>     RSASSA-PSS: [SunRsaSign, SunJSSE]
248c271
<     SHA224withRSA: [SunRsaSign]
---
>     SHA224withRSA: [SunRsaSign, SunJSSE]
253c276
<     SHA256withRSA: [SunRsaSign]
---
>     SHA256withRSA: [SunRsaSign, SunJSSE]
256c279,281
<     SHA384withRSA: [SunRsaSign]
---
>     SHA384withRSA: [SunRsaSign, SunJSSE]
>     SHA512/224withRSA: [SunRsaSign, SunJSSE]
>     SHA512/256withRSA: [SunRsaSign, SunJSSE]
259c284
<     SHA512withRSA: [SunRsaSign]
---
>     SHA512withRSA: [SunRsaSign, SunJSSE]
282,284c307,311
< jdk.certpath.disabledAlgorithms=MD2, MD5, SHA1 jdkCA & usage TLSServer, RSA keySize < 1024, DSA keySize < 1024, EC keySize < 224
< jdk.jar.disabledAlgorithms=MD2, MD5, RSA keySize < 1024, DSA keySize < 1024
< jdk.tls.disabledAlgorithms=SSLv3, RC4, MD5withRSA, DH keySize < 1024, EC keySize < 224, DES40_CBC, RC4_40, 3DES_EDE_CBC
---
> jdk.certpath.disabledAlgorithms=MD2, MD5, SHA1 jdkCA & usage TLSServer, RSA keySize < 1024, DSA keySize < 1024, EC keySize < 224, include jdk.disabled.namedCurves
> jdk.jar.disabledAlgorithms=MD2, MD5, RSA keySize < 1024, DSA keySize < 1024, include jdk.disabled.namedCurves
> jdk.disabled.namedCurves=secp112r1, secp112r2, secp128r1, secp128r2, secp160k1, secp160r1, secp160r2, secp192k1, secp192r1, secp224k1, secp224r1, secp256k1, sect113r1, sect113r2, sect131r1, sect131r2, sect163k1, sect163r1, sect163r2, sect193r1, sect193r2, sect233k1, sect233r1, sect239k1, sect283k1, sect283r1, sect409k1, sect409r1, sect571k1, sect571r1, X9.62 c2tnb191v1, X9.62 c2tnb191v2, X9.62 c2tnb191v3, X9.62 c2tnb239v1, X9.62 c2tnb239v2, X9.62 c2tnb239v3, X9.62 c2tnb359v1, X9.62 c2tnb431r1, X9.62 prime192v2, X9.62 prime192v3, X9.62 prime239v1, X9.62 prime239v2, X9.62 prime239v3, brainpoolP256r1, brainpoolP320r1, brainpoolP384r1, brainpoolP512r1
> jdk.sasl.disabledMechanisms=
> jdk.tls.disabledAlgorithms=SSLv3, TLSv1, TLSv1.1, RC4, DES, MD5withRSA, DH keySize < 1024, EC keySize < 224, 3DES_EDE_CBC, anon, NULL, include jdk.disabled.namedCurves
285a313
> jdk.tls.keyLimits=AES/GCM/NoPadding KeyUpdate 2^37
```

# jdk-12.0.2.jdk

```
307,311c307,309
< jdk.certpath.disabledAlgorithms=MD2, MD5, SHA1 jdkCA & usage TLSServer, RSA keySize < 1024, DSA keySize < 1024, EC keySize < 224, include jdk.disabled.namedCurves
< jdk.jar.disabledAlgorithms=MD2, MD5, RSA keySize < 1024, DSA keySize < 1024, include jdk.disabled.namedCurves
< jdk.disabled.namedCurves=secp112r1, secp112r2, secp128r1, secp128r2, secp160k1, secp160r1, secp160r2, secp192k1, secp192r1, secp224k1, secp224r1, secp256k1, sect113r1, sect113r2, sect131r1, sect131r2, sect163k1, sect163r1, sect163r2, sect193r1, sect193r2, sect233k1, sect233r1, sect239k1, sect283k1, sect283r1, sect409k1, sect409r1, sect571k1, sect571r1, X9.62 c2tnb191v1, X9.62 c2tnb191v2, X9.62 c2tnb191v3, X9.62 c2tnb239v1, X9.62 c2tnb239v2, X9.62 c2tnb239v3, X9.62 c2tnb359v1, X9.62 c2tnb431r1, X9.62 prime192v2, X9.62 prime192v3, X9.62 prime239v1, X9.62 prime239v2, X9.62 prime239v3, brainpoolP256r1, brainpoolP320r1, brainpoolP384r1, brainpoolP512r1
< jdk.sasl.disabledMechanisms=
< jdk.tls.disabledAlgorithms=SSLv3, TLSv1, TLSv1.1, RC4, DES, MD5withRSA, DH keySize < 1024, EC keySize < 224, 3DES_EDE_CBC, anon, NULL, include jdk.disabled.namedCurves
---
> jdk.certpath.disabledAlgorithms=MD2, MD5, SHA1 jdkCA & usage TLSServer, RSA keySize < 1024, DSA keySize < 1024, EC keySize < 224
> jdk.jar.disabledAlgorithms=MD2, MD5, RSA keySize < 1024, DSA keySize < 1024
> jdk.tls.disabledAlgorithms=SSLv3, RC4, DES, MD5withRSA, DH keySize < 1024, EC keySize < 224, 3DES_EDE_CBC, anon, NULL
```

# jdk-13.0.2.jdk

```
38c38
<     RSASSA-PSS: [SunRsaSign, SunJSSE]
---
>     RSASSA-PSS: [SunRsaSign]
116,117c116,117
<     RSA: [SunRsaSign, SunJSSE]
<     RSASSA-PSS: [SunRsaSign, SunJSSE]
---
>     RSA: [SunRsaSign]
>     RSASSA-PSS: [SunRsaSign]
149,150c149,150
<     RSA: [SunRsaSign, SunJSSE]
<     RSASSA-PSS: [SunRsaSign, SunJSSE]
---
>     RSA: [SunRsaSign]
>     RSASSA-PSS: [SunRsaSign]
254c254
<     MD2withRSA: [SunRsaSign, SunJSSE]
---
>     MD2withRSA: [SunRsaSign]
256c256
<     MD5withRSA: [SunRsaSign, SunJSSE]
---
>     MD5withRSA: [SunRsaSign]
261c261
<     RSASSA-PSS: [SunRsaSign, SunJSSE]
---
>     RSASSA-PSS: [SunRsaSign]
266c266
<     SHA1withRSA: [SunRsaSign, SunJSSE]
---
>     SHA1withRSA: [SunRsaSign]
271c271
<     SHA224withRSA: [SunRsaSign, SunJSSE]
---
>     SHA224withRSA: [SunRsaSign]
276c276
<     SHA256withRSA: [SunRsaSign, SunJSSE]
---
>     SHA256withRSA: [SunRsaSign]
279,281c279,281
<     SHA384withRSA: [SunRsaSign, SunJSSE]
<     SHA512/224withRSA: [SunRsaSign, SunJSSE]
<     SHA512/256withRSA: [SunRsaSign, SunJSSE]
---
>     SHA384withRSA: [SunRsaSign]
>     SHA512/224withRSA: [SunRsaSign]
>     SHA512/256withRSA: [SunRsaSign]
284c284
<     SHA512withRSA: [SunRsaSign, SunJSSE]
---
>     SHA512withRSA: [SunRsaSign]
308a309
> jdk.sasl.disabledMechanisms=
```

# adoptopenjdk-14.jdk

```
307,308c307,309
< jdk.certpath.disabledAlgorithms=MD2, MD5, SHA1 jdkCA & usage TLSServer, RSA keySize < 1024, DSA keySize < 1024, EC keySize < 224
< jdk.jar.disabledAlgorithms=MD2, MD5, RSA keySize < 1024, DSA keySize < 1024
---
> jdk.certpath.disabledAlgorithms=MD2, MD5, SHA1 jdkCA & usage TLSServer, RSA keySize < 1024, DSA keySize < 1024, EC keySize < 224, include jdk.disabled.namedCurves
> jdk.jar.disabledAlgorithms=MD2, MD5, RSA keySize < 1024, DSA keySize < 1024, include jdk.disabled.namedCurves
> jdk.disabled.namedCurves=secp112r1, secp112r2, secp128r1, secp128r2, secp160k1, secp160r1, secp160r2, secp192k1, secp192r1, secp224k1, secp224r1, secp256k1, sect113r1, sect113r2, sect131r1, sect131r2, sect163k1, sect163r1, sect163r2, sect193r1, sect193r2, sect233k1, sect233r1, sect239k1, sect283k1, sect283r1, sect409k1, sect409r1, sect571k1, sect571r1, X9.62 c2tnb191v1, X9.62 c2tnb191v2, X9.62 c2tnb191v3, X9.62 c2tnb239v1, X9.62 c2tnb239v2, X9.62 c2tnb239v3, X9.62 c2tnb359v1, X9.62 c2tnb431r1, X9.62 prime192v2, X9.62 prime192v3, X9.62 prime239v1, X9.62 prime239v2, X9.62 prime239v3, brainpoolP256r1, brainpoolP320r1, brainpoolP384r1, brainpoolP512r1
310c311
< jdk.tls.disabledAlgorithms=SSLv3, RC4, DES, MD5withRSA, DH keySize < 1024, EC keySize < 224, 3DES_EDE_CBC, anon, NULL
---
> jdk.tls.disabledAlgorithms=SSLv3, RC4, DES, MD5withRSA, DH keySize < 1024, EC keySize < 224, 3DES_EDE_CBC, anon, NULL, include jdk.disabled.namedCurves
```

# jdk-15.0.2.jdk

```
115a116,118
>     Ed25519: [SunEC]
>     Ed448: [SunEC]
>     EdDSA: [SunEC]
131a135,138
>     HmacSHA3-224: [SunJCE]
>     HmacSHA3-256: [SunJCE]
>     HmacSHA3-384: [SunJCE]
>     HmacSHA3-512: [SunJCE]
133a141,142
>     HmacSHA512/224: [SunJCE]
>     HmacSHA512/256: [SunJCE]
148a158,160
>     Ed25519: [SunEC]
>     Ed448: [SunEC]
>     EdDSA: [SunEC]
172a185,188
>     HmacSHA3-224: [SunJCE]
>     HmacSHA3-256: [SunJCE]
>     HmacSHA3-384: [SunJCE]
>     HmacSHA3-512: [SunJCE]
187c203
<     SHA: [SUN]
---
>     SHA-1: [SUN]
253a270,272
>     Ed25519: [SunEC]
>     Ed448: [SunEC]
>     EdDSA: [SunEC]
312c331
< jdk.tls.legacyAlgorithms=K_NULL, C_NULL, M_NULL, DH_anon, ECDH_anon, RC4_128, RC4_40, DES_CBC, DES40_CBC, 3DES_EDE_CBC
---
> jdk.tls.legacyAlgorithms=NULL, anon, RC4, DES, 3DES_EDE_CBC
```

# temurin-16.jdk

```
0a1
> Missing some Sun's providers, not a Oracle JDK ? class fr.jrds.KeyStorePlay cannot access class sun.security.jgss.wrapper.SunNativeProvider (in module java.security.jgss) because module java.security.jgss does not export sun.security.jgss.wrapper to unnamed module @28c71909
99,105c100,101
<     1.2.752.43.14.2: [SunNativeGSS]
<     1.2.840.113554.1.2.2: [SunJGSS, SunNativeGSS]
<     1.3.5.1.5.2.7: [SunNativeGSS]
<     1.3.6.1.4.1.311.2.2.10: [SunNativeGSS]
<     1.3.6.1.5.2.5: [SunNativeGSS]
<     1.3.6.1.5.5.14: [SunNativeGSS]
<     1.3.6.1.5.5.2: [SunJGSS, SunNativeGSS]
---
>     1.2.840.113554.1.2.2: [SunJGSS]
>     1.3.6.1.5.5.2: [SunJGSS]
295a292,313
>     SHA3-224withDSA: [SUN]
>     SHA3-224withDSAinP1363Format: [SUN]
>     SHA3-224withECDSA: [SunEC]
>     SHA3-224withECDSAinP1363Format: [SunEC]
>     SHA3-224withRSA: [SunRsaSign]
>     SHA3-256withDSA: [SUN]
>     SHA3-256withDSAinP1363Format: [SUN]
>     SHA3-256withECDSA: [SunEC]
>     SHA3-256withECDSAinP1363Format: [SunEC]
>     SHA3-256withRSA: [SunRsaSign]
>     SHA3-384withDSA: [SUN]
>     SHA3-384withDSAinP1363Format: [SUN]
>     SHA3-384withECDSA: [SunEC]
>     SHA3-384withECDSAinP1363Format: [SunEC]
>     SHA3-384withRSA: [SunRsaSign]
>     SHA3-512withDSA: [SUN]
>     SHA3-512withDSAinP1363Format: [SUN]
>     SHA3-512withECDSA: [SunEC]
>     SHA3-512withECDSAinP1363Format: [SunEC]
>     SHA3-512withRSA: [SunRsaSign]
>     SHA384withDSA: [SUN]
>     SHA384withDSAinP1363Format: [SUN]
300a319,320
>     SHA512withDSA: [SUN]
>     SHA512withDSAinP1363Format: [SUN]
326,328c346,347
< jdk.certpath.disabledAlgorithms=MD2, MD5, SHA1 jdkCA & usage TLSServer, RSA keySize < 1024, DSA keySize < 1024, EC keySize < 224, include jdk.disabled.namedCurves
< jdk.jar.disabledAlgorithms=MD2, MD5, RSA keySize < 1024, DSA keySize < 1024, include jdk.disabled.namedCurves
< jdk.disabled.namedCurves=secp112r1, secp112r2, secp128r1, secp128r2, secp160k1, secp160r1, secp160r2, secp192k1, secp192r1, secp224k1, secp224r1, secp256k1, sect113r1, sect113r2, sect131r1, sect131r2, sect163k1, sect163r1, sect163r2, sect193r1, sect193r2, sect233k1, sect233r1, sect239k1, sect283k1, sect283r1, sect409k1, sect409r1, sect571k1, sect571r1, X9.62 c2tnb191v1, X9.62 c2tnb191v2, X9.62 c2tnb191v3, X9.62 c2tnb239v1, X9.62 c2tnb239v2, X9.62 c2tnb239v3, X9.62 c2tnb359v1, X9.62 c2tnb431r1, X9.62 prime192v2, X9.62 prime192v3, X9.62 prime239v1, X9.62 prime239v2, X9.62 prime239v3, brainpoolP256r1, brainpoolP320r1, brainpoolP384r1, brainpoolP512r1
---
> jdk.certpath.disabledAlgorithms=MD2, MD5, SHA1 jdkCA & usage TLSServer, RSA keySize < 1024, DSA keySize < 1024, EC keySize < 224
> jdk.jar.disabledAlgorithms=MD2, MD5, RSA keySize < 1024, DSA keySize < 1024
330c349
< jdk.tls.disabledAlgorithms=SSLv3, RC4, DES, MD5withRSA, DH keySize < 1024, EC keySize < 224, 3DES_EDE_CBC, anon, NULL, include jdk.disabled.namedCurves
---
> jdk.tls.disabledAlgorithms=SSLv3, TLSv1, TLSv1.1, RC4, DES, MD5withRSA, DH keySize < 1024, EC keySize < 224, 3DES_EDE_CBC, anon, NULL
```

# jdk-17.jdk

```
1c1
< Missing some Sun's providers, not a Oracle JDK ? class fr.jrds.KeyStorePlay cannot access class sun.security.jgss.wrapper.SunNativeProvider (in module java.security.jgss) because module java.security.jgss does not export sun.security.jgss.wrapper to unnamed module @28c71909
---
> Missing some Sun's providers, not a Oracle JDK ? class fr.jrds.KeyStorePlay cannot access class sun.security.jgss.wrapper.SunNativeProvider (in module java.security.jgss) because module java.security.jgss does not export sun.security.jgss.wrapper to unnamed module @755c9148
52,55c52,55
<     AESWrap: [SunJCE]
<     AESWrap_128: [SunJCE]
<     AESWrap_192: [SunJCE]
<     AESWrap_256: [SunJCE]
---
>     AES/GCM/NoPadding: [SunJCE]
>     AES/KW/NoPadding: [SunJCE]
>     AES/KW/PKCS5Padding: [SunJCE]
>     AES/KWP/NoPadding: [SunJCE]
59a60,62
>     AES_128/KW/NoPadding: [SunJCE]
>     AES_128/KW/PKCS5Padding: [SunJCE]
>     AES_128/KWP/NoPadding: [SunJCE]
64a68,70
>     AES_192/KW/NoPadding: [SunJCE]
>     AES_192/KW/PKCS5Padding: [SunJCE]
>     AES_192/KWP/NoPadding: [SunJCE]
69a76,78
>     AES_256/KW/NoPadding: [SunJCE]
>     AES_256/KW/PKCS5Padding: [SunJCE]
>     AES_256/KWP/NoPadding: [SunJCE]
```

