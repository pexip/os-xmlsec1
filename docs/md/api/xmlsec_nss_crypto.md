# NSS Crypto Engine

**API Group:** `xmlsec_nss_crypto`

Cryptographic operations provided by the NSS back-end.

Symmetric keys implementation for NSS.

Signatures implementation for NSS.

AES/Camellia Key Wrap (RFC 3394) implementation for NSS.

DES Key Wrap transforms implementation for NSS.

RSA Key Transport transforms implementation for NSS.

Key agreement transforms implementation for NSS.

KDF (key derivation) transforms implementation for NSS.

HMAC transforms implementation for NSS.

Digests transforms implementation for NSS.

DEREncodedKeyValue processing for NSS.

Crypto key data and transforms implementation for NSS. Implementation of keys and transforms for NSS.

Ciphers transforms implementation for NSS.

Ciphers AEAD transforms implementation for NSS.

## Macros

### `xmlSecNssKeyDataAesId`

*Defined as:* `xmlSecNssKeyDataAesGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L112)

The AES key data klass.

---

### `xmlSecNssTransformAes128CbcId`

*Defined as:* `xmlSecNssTransformAes128CbcGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L121)

The AES128 CBC cipher transform klass.

---

### `xmlSecNssTransformAes192CbcId`

*Defined as:* `xmlSecNssTransformAes192CbcGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L128)

The AES192 CBC cipher transform klass.

---

### `xmlSecNssTransformAes256CbcId`

*Defined as:* `xmlSecNssTransformAes256CbcGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L135)

The AES256 CBC cipher transform klass.

---

### `xmlSecNssTransformAes128GcmId`

*Defined as:* `xmlSecNssTransformAes128GcmGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L143)

The AES128 GCM cipher transform klass.

---

### `xmlSecNssTransformAes192GcmId`

*Defined as:* `xmlSecNssTransformAes192GcmGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L150)

The AES192 GCM cipher transform klass.

---

### `xmlSecNssTransformAes256GcmId`

*Defined as:* `xmlSecNssTransformAes256GcmGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L157)

The AES256 GCM cipher transform klass.

---

### `xmlSecNssTransformKWAes128Id`

*Defined as:* `xmlSecNssTransformKWAes128GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L165)

The AES128 key wrap transform klass.

---

### `xmlSecNssTransformKWAes192Id`

*Defined as:* `xmlSecNssTransformKWAes192GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L172)

The AES192 key wrap transform klass.

---

### `xmlSecNssTransformKWAes256Id`

*Defined as:* `xmlSecNssTransformKWAes256GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L179)

The AES256 key wrap transform klass.

---

### `xmlSecNssKeyDataCamelliaId`

*Defined as:* `xmlSecNssKeyDataCamelliaGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L194)

The Camellia key data klass.

---

### `xmlSecNssTransformCamellia128CbcId`

*Defined as:* `xmlSecNssTransformCamellia128CbcGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L204)

The Camellia128 CBC cipher transform klass.

---

### `xmlSecNssTransformCamellia192CbcId`

*Defined as:* `xmlSecNssTransformCamellia192CbcGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L211)

The Camellia192 CBC cipher transform klass.

---

### `xmlSecNssTransformCamellia256CbcId`

*Defined as:* `xmlSecNssTransformCamellia256CbcGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L218)

The Camellia256 CBC cipher transform klass.

---

### `xmlSecNssTransformKWCamellia128Id`

*Defined as:* `xmlSecNssTransformKWCamellia128GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L225)

The Camellia 128 key wrap transform klass.

---

### `xmlSecNssTransformKWCamellia192Id`

*Defined as:* `xmlSecNssTransformKWCamellia192GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L232)

The Camellia 192 key wrap transform klass.

---

### `xmlSecNssTransformKWCamellia256Id`

*Defined as:* `xmlSecNssTransformKWCamellia256GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L239)

The Camellia 256 key wrap transform klass.

---

### `xmlSecNssKeyDataDesId`

*Defined as:* `xmlSecNssKeyDataDesGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L254)

The DES key data klass.

---

### `xmlSecNssTransformDes3CbcId`

*Defined as:* `xmlSecNssTransformDes3CbcGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L264)

The Triple DES CBC cipher transform klass.

---

### `xmlSecNssTransformKWDes3Id`

*Defined as:* `xmlSecNssTransformKWDes3GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L271)

The DES3 KW transform klass.

---

### `xmlSecNssKeyDataChaCha20Id`

*Defined as:* `xmlSecNssKeyDataChaCha20GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L288)

The ChaCha20 key data klass.

---

### `xmlSecNssTransformChaCha20Poly1305Id`

*Defined as:* `xmlSecNssTransformChaCha20Poly1305GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L298)

The ChaCha20-Poly1305 AEAD transform klass.

---

### `xmlSecNssKeyDataDsaId`

*Defined as:* `xmlSecNssKeyDataDsaGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L314)

The DSA key klass.

---

### `xmlSecNssTransformDsaSha1Id`

*Defined as:* `xmlSecNssTransformDsaSha1GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L322)

The DSA SHA1 signature transform klass.

---

### `xmlSecNssTransformDsaSha256Id`

*Defined as:* `xmlSecNssTransformDsaSha256GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L331)

The DSA SHA2-256 signature transform klass.

---

### `xmlSecNssKeyDataEcId`

*Defined as:* `xmlSecNssKeyDataEcGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L349)

The EC key klass.

---

### `xmlSecNsskeyDataEcGetKlass`

*Defined as:* `xmlSecNssKeyDataEcGetKlass`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L356)

Deprecated alias for xmlSecNssKeyDataEcGetKlass.

---

### `xmlSecNssTransformEcdhId`

*Defined as:* `xmlSecNssTransformEcdhGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L361)

The ECDH key agreement transform klass.

---

### `xmlSecNssTransformEcdsaSha1Id`

*Defined as:* `xmlSecNssTransformEcdsaSha1GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L370)

The ECDSA SHA1 signature transform klass.

---

### `xmlSecNssTransformEcdsaSha224Id`

*Defined as:* `xmlSecNssTransformEcdsaSha224GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L381)

The ECDSA SHA2-224 signature transform klass.

---

### `xmlSecNssTransformEcdsaSha256Id`

*Defined as:* `xmlSecNssTransformEcdsaSha256GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L392)

The ECDSA SHA2-256 signature transform klass.

---

### `xmlSecNssTransformEcdsaSha384Id`

*Defined as:* `xmlSecNssTransformEcdsaSha384GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L403)

The ECDSA SHA2-384 signature transform klass.

---

### `xmlSecNssTransformEcdsaSha512Id`

*Defined as:* `xmlSecNssTransformEcdsaSha512GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L414)

The ECDSA SHA2-512 signature transform klass.

---

### `xmlSecNssKeyDataEdDSAId`

*Defined as:* `xmlSecNssKeyDataEdDSAGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L432)

The EdDSA key klass (Ed25519).

---

### `xmlSecNssTransformEdDSAEd25519Id`

*Defined as:* `xmlSecNssTransformEdDSAEd25519GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L439)

The EdDSA-Ed25519 signature transform klass.

---

### `xmlSecNssKeyDataXdhId`

*Defined as:* `xmlSecNssKeyDataXdhGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L455)

The XDH key klass (X25519 only; the NSS back-end has no X448 support).

---

### `xmlSecNssTransformX25519Id`

*Defined as:* `xmlSecNssTransformX25519GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L462)

The X25519 key agreement transform klass.

---

### `xmlSecNssKeyDataHmacId`

*Defined as:* `xmlSecNssKeyDataHmacGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L479)

The HMAC key data klass.

---

### `xmlSecNssTransformHmacMd5Id`

*Defined as:* `((xmlSecTransformId)NULL)`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L490)

Deprecated. The HMAC with MD5 signature transform klass.

---

### `xmlSecNssTransformHmacMd5GetKlass`

*Defined as:* `((xmlSecTransformId)NULL)`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L494)

Deprecated. The HMAC with MD5 signature transform klass.

---

### `xmlSecNssTransformHmacRipemd160Id`

*Defined as:* `((xmlSecTransformId)NULL)`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L501)

Deprecated. The HMAC with RIPEMD160 signature transform klass.

---

### `xmlSecNssTransformHmacRipemd160GetKlass`

*Defined as:* `((xmlSecTransformId)NULL)`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L505)

Deprecated. The HMAC with RIPEMD160 signature transform klass.

---

### `xmlSecNssTransformHmacSha1Id`

*Defined as:* `xmlSecNssTransformHmacSha1GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L512)

The HMAC with SHA1 signature transform klass.

---

### `xmlSecNssTransformHmacSha224Id`

*Defined as:* `xmlSecNssTransformHmacSha224GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L521)

The HMAC with SHA2-224 signature transform klass.

---

### `xmlSecNssTransformHmacSha256Id`

*Defined as:* `xmlSecNssTransformHmacSha256GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L530)

The HMAC with SHA2-256 signature transform klass.

---

### `xmlSecNssTransformHmacSha384Id`

*Defined as:* `xmlSecNssTransformHmacSha384GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L539)

The HMAC with SHA2-384 signature transform klass.

---

### `xmlSecNssTransformHmacSha512Id`

*Defined as:* `xmlSecNssTransformHmacSha512GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L548)

The HMAC with SHA2-512 signature transform klass.

---

### `xmlSecNssTransformMd5Id`

*Defined as:* `((xmlSecTransformId)NULL)`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L566)

Deprecated. The MD5 digest transform klass.

---

### `xmlSecNssTransformMd5GetKlass`

*Defined as:* `((xmlSecTransformId)NULL)`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L570)

Deprecated. The MD5 digest transform klass.

---

### `xmlSecNssKeyDataPbkdf2Id`

*Defined as:* `xmlSecNssKeyDataPbkdf2GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L583)

The PBKDF2 key data klass.

---

### `xmlSecNssTransformPbkdf2Id`

*Defined as:* `xmlSecNssTransformPbkdf2GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L592)

The PBKDF2 key derivation transform klass.

---

### `xmlSecNssKeyDataConcatKdfId`

*Defined as:* `xmlSecNssKeyDataConcatKdfGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L608)

The ConcatKDF key data klass.

---

### `xmlSecNssTransformConcatKdfId`

*Defined as:* `xmlSecNssTransformConcatKdfGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L617)

The ConcatKDF key derivation transform klass.

---

### `xmlSecNssKeyDataHkdfId`

*Defined as:* `xmlSecNssKeyDataHkdfGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L633)

The HKDF key data klass.

---

### `xmlSecNssTransformHkdfId`

*Defined as:* `xmlSecNssTransformHkdfGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L642)

The HKDF key derivation transform klass.

---

### `xmlSecNssKeyDataRsaId`

*Defined as:* `xmlSecNssKeyDataRsaGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L659)

The RSA key klass.

---

### `xmlSecNssTransformRsaMd5Id`

*Defined as:* `((xmlSecTransformId)NULL)`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L667)

Deprecated. The RSA with MD5 signature transform klass.

---

### `xmlSecNssTransformRsaMd5GetKlass`

*Defined as:* `((xmlSecTransformId)NULL)`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L671)

Deprecated. The RSA with MD5 signature transform klass.

---

### `xmlSecNssTransformRsaSha1Id`

*Defined as:* `xmlSecNssTransformRsaSha1GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L678)

The RSA-SHA1 signature transform klass.

---

### `xmlSecNssTransformRsaSha224Id`

*Defined as:* `xmlSecNssTransformRsaSha224GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L687)

The RSA-SHA2-224 signature transform klass.

---

### `xmlSecNssTransformRsaSha256Id`

*Defined as:* `xmlSecNssTransformRsaSha256GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L696)

The RSA-SHA2-256 signature transform klass.

---

### `xmlSecNssTransformRsaSha384Id`

*Defined as:* `xmlSecNssTransformRsaSha384GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L705)

The RSA-SHA2-384 signature transform klass.

---

### `xmlSecNssTransformRsaSha512Id`

*Defined as:* `xmlSecNssTransformRsaSha512GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L714)

The RSA-SHA2-512 signature transform klass.

---

### `xmlSecNssTransformRsaPssSha1Id`

*Defined as:* `xmlSecNssTransformRsaPssSha1GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L724)

The RSA-PSS-SHA1 signature transform klass.

---

### `xmlSecNssTransformRsaPssSha224Id`

*Defined as:* `xmlSecNssTransformRsaPssSha224GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L733)

The RSA-PSS-SHA2-224 signature transform klass.

---

### `xmlSecNssTransformRsaPssSha256Id`

*Defined as:* `xmlSecNssTransformRsaPssSha256GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L742)

The RSA-PSS-SHA2-256 signature transform klass.

---

### `xmlSecNssTransformRsaPssSha384Id`

*Defined as:* `xmlSecNssTransformRsaPssSha384GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L751)

The RSA-PSS-SHA2-384 signature transform klass.

---

### `xmlSecNssTransformRsaPssSha512Id`

*Defined as:* `xmlSecNssTransformRsaPssSha512GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L760)

The RSA-PSS-SHA2-512 signature transform klass.

---

### `xmlSecNssTransformRsaPkcs1Id`

*Defined as:* `xmlSecNssTransformRsaPkcs1GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L769)

The RSA PKCS1 key transport transform klass.

---

### `xmlSecNssTransformRsaOaepId`

*Defined as:* `xmlSecNssTransformRsaOaepGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L778)

The RSA OAEP key transport transform klass (XMLEnc 1.0).

---

### `xmlSecNssTransformRsaOaepEnc11Id`

*Defined as:* `xmlSecNssTransformRsaOaepEnc11GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L785)

The RSA OAEP key transport transform klass (XMLEnc 1.1).

---

### `xmlSecNssTransformSha1Id`

*Defined as:* `xmlSecNssTransformSha1GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L803)

The SHA1 digest transform klass.

---

### `xmlSecNssTransformSha224Id`

*Defined as:* `xmlSecNssTransformSha224GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L817)

The SHA2-224 digest transform klass.

---

### `xmlSecNssTransformSha256Id`

*Defined as:* `xmlSecNssTransformSha256GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L831)

The SHA2-256 digest transform klass.

---

### `xmlSecNssTransformSha384Id`

*Defined as:* `xmlSecNssTransformSha384GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L845)

The SHA2-384 digest transform klass.

---

### `xmlSecNssTransformSha512Id`

*Defined as:* `xmlSecNssTransformSha512GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L859)

The SHA2-512 digest transform klass.

---

### `xmlSecNssTransformSha3_224Id`

*Defined as:* `xmlSecNssTransformSha3_224GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L873)

The SHA3-224 digest transform klass.

---

### `xmlSecNssTransformSha3_256Id`

*Defined as:* `xmlSecNssTransformSha3_256GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L880)

The SHA3-256 digest transform klass.

---

### `xmlSecNssTransformSha3_384Id`

*Defined as:* `xmlSecNssTransformSha3_384GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L887)

The SHA3-384 digest transform klass.

---

### `xmlSecNssTransformSha3_512Id`

*Defined as:* `xmlSecNssTransformSha3_512GetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L894)

The SHA3-512 digest transform klass.

---

### `xmlSecNssKeyDataDEREncodedKeyValueId`

*Defined as:* `xmlSecNssKeyDataDEREncodedKeyValueGetKlass()`

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L907)

The NSS DEREncodedKeyValue key data klass.

---

## Functions

### `xmlSecCryptoGetFunctions_nss`

```c
xmlSecCryptoDLFunctionsPtr xmlSecCryptoGetFunctions_nss(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L72)

Gets the pointer to xmlsec-nss functions table.

End exclude from Doxygen

This one-time initialization is not protected by a lock, so a concurrent first-time caller could observe a partially populated table. This matches the pattern used by all backends and only matters if this function is invoked from multiple threads before the library is fully initialized (the normal single-threaded init path is unaffected). 

**Returns:** the xmlsec-nss functions table or NULL if an error occurs.

---

### `xmlSecNssInit`

```c
int xmlSecNssInit(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L79)

Initializes the NSS crypto engine.

XMLSec library specific crypto engine initialization. 

**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecNssShutdown`

```c
int xmlSecNssShutdown(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L80)

XMLSec library specific crypto engine shutdown.

**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecNssKeysMngrInit`

```c
int xmlSecNssKeysMngrInit(xmlSecKeysMngrPtr mngr);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L82)

Adds NSS specific key data stores in keys manager.

**Parameters:**

- `mngr` — the pointer to keys manager.


**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecNssGenerateRandom`

```c
int xmlSecNssGenerateRandom(xmlSecBufferPtr buffer, xmlSecSize size);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L83)

Generates random bytes into `buffer`.

Generates `size` random bytes and puts result in `buffer`. 

**Parameters:**

- `buffer` — the destination buffer.
- `size` — the number of bytes to generate.


**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecNssErrorsDefaultCallback`

```c
void xmlSecNssErrorsDefaultCallback(const char *file, int line, const char *func, const char *errorObject, const char *errorSubject, int reason, const char *msg);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L86)

The errors reporting callback function. Just a pass through to the default callback.

**Parameters:**

- `file` — the error location file name (**FILE** macro).
- `line` — the error location line number (**LINE** macro).
- `func` — the error location function name (**FUNCTION** macro).
- `errorObject` — the specific error object
- `errorSubject` — the error specific error subject.
- `reason` — the error code.
- `msg` — the additional error message.

---

### `xmlSecNssGetInternalKeySlot`

```c
PK11SlotInfo * xmlSecNssGetInternalKeySlot(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L101)

Gets the internal NSS key slot.

Initializes the slot and logs in if needed. 

**Returns:** the internal key slot or NULL on failure. The caller must free the returned slot with PK11_FreeSlot.

---

### `xmlSecNssKeyDataAesGetKlass`

```c
xmlSecKeyDataId xmlSecNssKeyDataAesGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L114)

The AES key data klass.

**Returns:** AES key data klass.

---

### `xmlSecNssKeyDataAesSet`

```c
int xmlSecNssKeyDataAesSet(xmlSecKeyDataPtr data, const xmlSecByte *buf, xmlSecSize bufSize);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L115)

Sets the value of AES key data.

**Parameters:**

- `data` — the pointer to AES key data.
- `buf` — the pointer to key value.
- `bufSize` — the key value size (in bytes).


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecNssTransformAes128CbcGetKlass`

```c
xmlSecTransformId xmlSecNssTransformAes128CbcGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L123)

AES 128 CBC encryption transform klass.

**Returns:** pointer to AES 128 CBC encryption transform.

---

### `xmlSecNssTransformAes192CbcGetKlass`

```c
xmlSecTransformId xmlSecNssTransformAes192CbcGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L130)

AES 192 CBC encryption transform klass.

**Returns:** pointer to AES 192 CBC encryption transform.

---

### `xmlSecNssTransformAes256CbcGetKlass`

```c
xmlSecTransformId xmlSecNssTransformAes256CbcGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L137)

AES 256 CBC encryption transform klass.

**Returns:** pointer to AES 256 CBC encryption transform.

---

### `xmlSecNssTransformAes128GcmGetKlass`

```c
xmlSecTransformId xmlSecNssTransformAes128GcmGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L145)

AES 128 GCM encryption transform klass.

**Returns:** pointer to AES 128 GCM encryption transform.

---

### `xmlSecNssTransformAes192GcmGetKlass`

```c
xmlSecTransformId xmlSecNssTransformAes192GcmGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L152)

AES 192 GCM encryption transform klass.

**Returns:** pointer to AES 192 GCM encryption transform.

---

### `xmlSecNssTransformAes256GcmGetKlass`

```c
xmlSecTransformId xmlSecNssTransformAes256GcmGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L159)

AES 256 GCM encryption transform klass.

**Returns:** pointer to AES 256 GCM encryption transform.

---

### `xmlSecNssTransformKWAes128GetKlass`

```c
xmlSecTransformId xmlSecNssTransformKWAes128GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L167)

The AES-128 key wrapper transform klass.

**Returns:** AES-128 key wrapper transform klass.

---

### `xmlSecNssTransformKWAes192GetKlass`

```c
xmlSecTransformId xmlSecNssTransformKWAes192GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L174)

The AES-192 key wrapper transform klass.

**Returns:** AES-192 key wrapper transform klass.

---

### `xmlSecNssTransformKWAes256GetKlass`

```c
xmlSecTransformId xmlSecNssTransformKWAes256GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L181)

The AES-256 key wrapper transform klass.

**Returns:** AES-256 key wrapper transform klass.

---

### `xmlSecNssKeyDataCamelliaGetKlass`

```c
xmlSecKeyDataId xmlSecNssKeyDataCamelliaGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L196)

The Camellia key data klass.

**Returns:** Camellia key data klass.

---

### `xmlSecNssKeyDataCamelliaSet`

```c
int xmlSecNssKeyDataCamelliaSet(xmlSecKeyDataPtr data, const xmlSecByte *buf, xmlSecSize bufSize);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L197)

Sets the value of Camellia key data.

**Parameters:**

- `data` — the pointer to Camellia key data.
- `buf` — the pointer to key value.
- `bufSize` — the key value size (in bytes).


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecNssTransformCamellia128CbcGetKlass`

```c
xmlSecTransformId xmlSecNssTransformCamellia128CbcGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L206)

Camellia 128 CBC encryption transform klass.

**Returns:** pointer to Camellia 128 CBC encryption transform.

---

### `xmlSecNssTransformCamellia192CbcGetKlass`

```c
xmlSecTransformId xmlSecNssTransformCamellia192CbcGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L213)

Camellia 192 CBC encryption transform klass.

**Returns:** pointer to Camellia 192 CBC encryption transform.

---

### `xmlSecNssTransformCamellia256CbcGetKlass`

```c
xmlSecTransformId xmlSecNssTransformCamellia256CbcGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L220)

Camellia 256 CBC encryption transform klass.

**Returns:** pointer to Camellia 256 CBC encryption transform.

---

### `xmlSecNssTransformKWCamellia128GetKlass`

```c
xmlSecTransformId xmlSecNssTransformKWCamellia128GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L227)

The Camellia-128 key wrapper transform klass.

**Returns:** Camellia-128 key wrapper transform klass.

---

### `xmlSecNssTransformKWCamellia192GetKlass`

```c
xmlSecTransformId xmlSecNssTransformKWCamellia192GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L234)

The Camellia-192 key wrapper transform klass.

**Returns:** Camellia-192 key wrapper transform klass.

---

### `xmlSecNssTransformKWCamellia256GetKlass`

```c
xmlSecTransformId xmlSecNssTransformKWCamellia256GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L241)

The Camellia-256 key wrapper transform klass.

**Returns:** Camellia-256 key wrapper transform klass.

---

### `xmlSecNssKeyDataDesGetKlass`

```c
xmlSecKeyDataId xmlSecNssKeyDataDesGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L256)

The DES key data klass.

**Returns:** DES key data klass.

---

### `xmlSecNssKeyDataDesSet`

```c
int xmlSecNssKeyDataDesSet(xmlSecKeyDataPtr data, const xmlSecByte *buf, xmlSecSize bufSize);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L257)

Sets the value of DES key data.

**Parameters:**

- `data` — the pointer to DES key data.
- `buf` — the pointer to key value.
- `bufSize` — the key value size (in bytes).


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecNssTransformDes3CbcGetKlass`

```c
xmlSecTransformId xmlSecNssTransformDes3CbcGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L266)

Triple DES CBC encryption transform klass.

**Returns:** pointer to Triple DES encryption transform.

---

### `xmlSecNssTransformKWDes3GetKlass`

```c
xmlSecTransformId xmlSecNssTransformKWDes3GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L273)

The Triple DES key wrapper transform klass.

**Returns:** Triple DES key wrapper transform klass.

---

### `xmlSecNssKeyDataChaCha20GetKlass`

```c
xmlSecKeyDataId xmlSecNssKeyDataChaCha20GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L290)

The ChaCha20 key data klass.

**Returns:** ChaCha20 key data klass.

---

### `xmlSecNssKeyDataChaCha20Set`

```c
int xmlSecNssKeyDataChaCha20Set(xmlSecKeyDataPtr data, const xmlSecByte *buf, xmlSecSize bufSize);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L291)

Sets the value of ChaCha20 key data.

**Parameters:**

- `data` — the pointer to ChaCha20 key data.
- `buf` — the pointer to key value.
- `bufSize` — the key value size (in bytes).


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecNssTransformChaCha20Poly1305GetKlass`

```c
xmlSecTransformId xmlSecNssTransformChaCha20Poly1305GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L300)

ChaCha20-Poly1305 AEAD encryption transform klass.

**Returns:** pointer to ChaCha20-Poly1305 encryption transform.

---

### `xmlSecNssKeyDataDsaGetKlass`

```c
xmlSecKeyDataId xmlSecNssKeyDataDsaGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L316)

The DSA key data klass.

**Returns:** pointer to DSA key data klass.

---

### `xmlSecNssTransformDsaSha1GetKlass`

```c
xmlSecTransformId xmlSecNssTransformDsaSha1GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L324)

The DSA-SHA1 signature transform klass.

**Returns:** DSA-SHA1 signature transform klass.

---

### `xmlSecNssTransformDsaSha256GetKlass`

```c
xmlSecTransformId xmlSecNssTransformDsaSha256GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L333)

The DSA-SHA2-256 signature transform klass.

**Returns:** DSA-SHA2-256 signature transform klass.

---

### `xmlSecNssKeyDataEcGetKlass`

```c
xmlSecKeyDataId xmlSecNssKeyDataEcGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L351)

The EC key data klass.

**Returns:** pointer to EC key data klass.

---

### `xmlSecNssTransformEcdhGetKlass`

```c
xmlSecTransformId xmlSecNssTransformEcdhGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L363)

The ECDH key agreement transform klass.

**Returns:** the ECDH key agreement transform klass.

---

### `xmlSecNssTransformEcdsaSha1GetKlass`

```c
xmlSecTransformId xmlSecNssTransformEcdsaSha1GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L372)

The ECDSA-SHA1 signature transform klass.

**Returns:** ECDSA-SHA1 signature transform klass.

---

### `xmlSecNssTransformEcdsaSha224GetKlass`

```c
xmlSecTransformId xmlSecNssTransformEcdsaSha224GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L383)

The ECDSA-SHA2-224 signature transform klass.

**Returns:** ECDSA-SHA2-224 signature transform klass.

---

### `xmlSecNssTransformEcdsaSha256GetKlass`

```c
xmlSecTransformId xmlSecNssTransformEcdsaSha256GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L394)

The ECDSA-SHA2-256 signature transform klass.

**Returns:** ECDSA-SHA2-256 signature transform klass.

---

### `xmlSecNssTransformEcdsaSha384GetKlass`

```c
xmlSecTransformId xmlSecNssTransformEcdsaSha384GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L405)

The ECDSA-SHA2-384 signature transform klass.

**Returns:** ECDSA-SHA2-384 signature transform klass.

---

### `xmlSecNssTransformEcdsaSha512GetKlass`

```c
xmlSecTransformId xmlSecNssTransformEcdsaSha512GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L416)

The ECDSA-SHA2-512 signature transform klass.

**Returns:** ECDSA-SHA2-512 signature transform klass.

---

### `xmlSecNssKeyDataEdDSAGetKlass`

```c
xmlSecKeyDataId xmlSecNssKeyDataEdDSAGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L434)

The EdDSA key data klass (Ed25519 and Ed448).

**Returns:** pointer to EdDSA key data klass.

---

### `xmlSecNssTransformEdDSAEd25519GetKlass`

```c
xmlSecTransformId xmlSecNssTransformEdDSAEd25519GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L441)

The EdDSA-Ed25519 signature transform klass.

**Returns:** EdDSA-Ed25519 signature transform klass.

---

### `xmlSecNssKeyDataXdhGetKlass`

```c
xmlSecKeyDataId xmlSecNssKeyDataXdhGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L457)

The XDH key data klass (X25519 only; the NSS back-end has no X448 support).

**Returns:** pointer to XDH key data klass.

---

### `xmlSecNssTransformX25519GetKlass`

```c
xmlSecTransformId xmlSecNssTransformX25519GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L464)

The X25519 key agreement transform klass.

**Returns:** the X25519 key agreement transform klass.

---

### `xmlSecNssKeyDataHmacGetKlass`

```c
xmlSecKeyDataId xmlSecNssKeyDataHmacGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L481)

The HMAC key data klass.

**Returns:** HMAC key data klass.

---

### `xmlSecNssKeyDataHmacSet`

```c
int xmlSecNssKeyDataHmacSet(xmlSecKeyDataPtr data, const xmlSecByte *buf, xmlSecSize bufSize);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L482)

Sets the value of HMAC key data.

**Parameters:**

- `data` — the pointer to HMAC key data.
- `buf` — the pointer to key value.
- `bufSize` — the key value size (in bytes).


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecNssTransformHmacSha1GetKlass`

```c
xmlSecTransformId xmlSecNssTransformHmacSha1GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L514)

The HMAC-SHA1 transform klass.

**Returns:** the HMAC-SHA1 transform klass.

---

### `xmlSecNssTransformHmacSha224GetKlass`

```c
xmlSecTransformId xmlSecNssTransformHmacSha224GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L523)

The HMAC-SHA224 transform klass.

**Returns:** the HMAC-SHA224 transform klass.

---

### `xmlSecNssTransformHmacSha256GetKlass`

```c
xmlSecTransformId xmlSecNssTransformHmacSha256GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L532)

The HMAC-SHA256 transform klass.

**Returns:** the HMAC-SHA256 transform klass.

---

### `xmlSecNssTransformHmacSha384GetKlass`

```c
xmlSecTransformId xmlSecNssTransformHmacSha384GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L541)

The HMAC-SHA384 transform klass.

**Returns:** the HMAC-SHA384 transform klass.

---

### `xmlSecNssTransformHmacSha512GetKlass`

```c
xmlSecTransformId xmlSecNssTransformHmacSha512GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L550)

The HMAC-SHA512 transform klass.

**Returns:** the HMAC-SHA512 transform klass.

---

### `xmlSecNssKeyDataPbkdf2GetKlass`

```c
xmlSecKeyDataId xmlSecNssKeyDataPbkdf2GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L585)

The PBKDF2 key data klass.

**Returns:** PBKDF2 key data klass.

---

### `xmlSecNssKeyDataPbkdf2Set`

```c
int xmlSecNssKeyDataPbkdf2Set(xmlSecKeyDataPtr data, const xmlSecByte *buf, xmlSecSize bufSize);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L586)

Sets the value of PBKDF2 key data.

**Parameters:**

- `data` — the pointer to PBKDF2 key data.
- `buf` — the pointer to key value.
- `bufSize` — the key value size (in bytes).


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecNssTransformPbkdf2GetKlass`

```c
xmlSecTransformId xmlSecNssTransformPbkdf2GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L594)

The PBKDF2 key derivation transform klass.

**Returns:** the PBKDF2 key derivation transform klass.

---

### `xmlSecNssKeyDataConcatKdfGetKlass`

```c
xmlSecKeyDataId xmlSecNssKeyDataConcatKdfGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L610)

The ConcatKDF key data klass.

**Returns:** ConcatKDF key data klass.

---

### `xmlSecNssKeyDataConcatKdfSet`

```c
int xmlSecNssKeyDataConcatKdfSet(xmlSecKeyDataPtr data, const xmlSecByte *buf, xmlSecSize bufSize);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L611)

Sets the value of ConcatKDF key data.

**Parameters:**

- `data` — the pointer to ConcatKDF key data.
- `buf` — the pointer to key value.
- `bufSize` — the key value size (in bytes).


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecNssTransformConcatKdfGetKlass`

```c
xmlSecTransformId xmlSecNssTransformConcatKdfGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L619)

The ConcatKDF key derivation transform klass.

**Returns:** the ConcatKDF key derivation transform klass.

---

### `xmlSecNssKeyDataHkdfGetKlass`

```c
xmlSecKeyDataId xmlSecNssKeyDataHkdfGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L635)

The HKDF key data klass.

**Returns:** HKDF key data klass.

---

### `xmlSecNssKeyDataHkdfSet`

```c
int xmlSecNssKeyDataHkdfSet(xmlSecKeyDataPtr data, const xmlSecByte *buf, xmlSecSize bufSize);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L636)

Sets the value of HKDF key data.

**Parameters:**

- `data` — the pointer to HKDF key data.
- `buf` — the pointer to key value.
- `bufSize` — the key value size (in bytes).


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecNssTransformHkdfGetKlass`

```c
xmlSecTransformId xmlSecNssTransformHkdfGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L644)

The HKDF key derivation transform klass.

**Returns:** pointer to HKDF key derivation transform klass.

---

### `xmlSecNssKeyDataRsaGetKlass`

```c
xmlSecKeyDataId xmlSecNssKeyDataRsaGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L661)

The RSA key data klass.

**Returns:** pointer to RSA key data klass.

---

### `xmlSecNssTransformRsaSha1GetKlass`

```c
xmlSecTransformId xmlSecNssTransformRsaSha1GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L680)

The RSA-SHA1 signature transform klass.

**Returns:** RSA-SHA1 signature transform klass.

---

### `xmlSecNssTransformRsaSha224GetKlass`

```c
xmlSecTransformId xmlSecNssTransformRsaSha224GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L689)

The RSA-SHA2-224 signature transform klass.

**Returns:** RSA-SHA2-224 signature transform klass.

---

### `xmlSecNssTransformRsaSha256GetKlass`

```c
xmlSecTransformId xmlSecNssTransformRsaSha256GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L698)

The RSA-SHA2-256 signature transform klass.

**Returns:** RSA-SHA2-256 signature transform klass.

---

### `xmlSecNssTransformRsaSha384GetKlass`

```c
xmlSecTransformId xmlSecNssTransformRsaSha384GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L707)

The RSA-SHA2-384 signature transform klass.

**Returns:** RSA-SHA2-384 signature transform klass.

---

### `xmlSecNssTransformRsaSha512GetKlass`

```c
xmlSecTransformId xmlSecNssTransformRsaSha512GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L716)

The RSA-SHA2-512 signature transform klass.

**Returns:** RSA-SHA2-512 signature transform klass.

---

### `xmlSecNssTransformRsaPssSha1GetKlass`

```c
xmlSecTransformId xmlSecNssTransformRsaPssSha1GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L726)

The RSA-PSS-SHA1 signature transform klass.

**Returns:** RSA-PSS-SHA1 signature transform klass.

---

### `xmlSecNssTransformRsaPssSha224GetKlass`

```c
xmlSecTransformId xmlSecNssTransformRsaPssSha224GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L735)

The RSA-PSS-SHA2-224 signature transform klass.

**Returns:** RSA-PSS-SHA2-224 signature transform klass.

---

### `xmlSecNssTransformRsaPssSha256GetKlass`

```c
xmlSecTransformId xmlSecNssTransformRsaPssSha256GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L744)

The RSA-PSS-SHA2-256 signature transform klass.

**Returns:** RSA-PSS-SHA2-256 signature transform klass.

---

### `xmlSecNssTransformRsaPssSha384GetKlass`

```c
xmlSecTransformId xmlSecNssTransformRsaPssSha384GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L753)

The RSA-PSS-SHA2-384 signature transform klass.

**Returns:** RSA-PSS-SHA2-384 signature transform klass.

---

### `xmlSecNssTransformRsaPssSha512GetKlass`

```c
xmlSecTransformId xmlSecNssTransformRsaPssSha512GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L762)

The RSA-PSS-SHA2-512 signature transform klass.

**Returns:** RSA-PSS-SHA2-512 signature transform klass.

---

### `xmlSecNssTransformRsaPkcs1GetKlass`

```c
xmlSecTransformId xmlSecNssTransformRsaPkcs1GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L771)

The RSA-PKCS1 key transport transform klass.

**Returns:** RSA-PKCS1 key transport transform klass.

---

### `xmlSecNssTransformRsaOaepGetKlass`

```c
xmlSecTransformId xmlSecNssTransformRsaOaepGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L780)

RSA-OAEP key transport klass for XMLEnc 1.0.

The RSA-OAEP key transport transform klass (XMLEnc 1.0). 

**Returns:** RSA-OAEP key transport transform klass.

---

### `xmlSecNssTransformRsaOaepEnc11GetKlass`

```c
xmlSecTransformId xmlSecNssTransformRsaOaepEnc11GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L787)

RSA-OAEP key transport klass for XMLEnc 1.1.

The RSA-OAEP key transport transform klass (XMLEnc 1.1). 

**Returns:** RSA-OAEP key transport transform klass.

---

### `xmlSecNssTransformSha1GetKlass`

```c
xmlSecTransformId xmlSecNssTransformSha1GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L805)

SHA-1 digest transform klass.

**Returns:** pointer to SHA-1 digest transform klass.

---

### `xmlSecNssTransformSha224GetKlass`

```c
xmlSecTransformId xmlSecNssTransformSha224GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L819)

SHA-224 digest transform klass.

**Returns:** pointer to SHA-224 digest transform klass.

---

### `xmlSecNssTransformSha256GetKlass`

```c
xmlSecTransformId xmlSecNssTransformSha256GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L833)

SHA-256 digest transform klass.

**Returns:** pointer to SHA-256 digest transform klass.

---

### `xmlSecNssTransformSha384GetKlass`

```c
xmlSecTransformId xmlSecNssTransformSha384GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L847)

SHA-384 digest transform klass.

**Returns:** pointer to SHA-384 digest transform klass.

---

### `xmlSecNssTransformSha512GetKlass`

```c
xmlSecTransformId xmlSecNssTransformSha512GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L861)

SHA-512 digest transform klass.

**Returns:** pointer to SHA-512 digest transform klass.

---

### `xmlSecNssTransformSha3_224GetKlass`

```c
xmlSecTransformId xmlSecNssTransformSha3_224GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L875)

SHA3-224 digest transform klass.

**Returns:** pointer to SHA3-224 digest transform klass.

---

### `xmlSecNssTransformSha3_256GetKlass`

```c
xmlSecTransformId xmlSecNssTransformSha3_256GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L882)

SHA3-256 digest transform klass.

**Returns:** pointer to SHA3-256 digest transform klass.

---

### `xmlSecNssTransformSha3_384GetKlass`

```c
xmlSecTransformId xmlSecNssTransformSha3_384GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L889)

SHA3-384 digest transform klass.

**Returns:** pointer to SHA3-384 digest transform klass.

---

### `xmlSecNssTransformSha3_512GetKlass`

```c
xmlSecTransformId xmlSecNssTransformSha3_512GetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L896)

SHA3-512 digest transform klass.

**Returns:** pointer to SHA3-512 digest transform klass.

---

### `xmlSecNssKeyDataDEREncodedKeyValueGetKlass`

```c
xmlSecKeyDataId xmlSecNssKeyDataDEREncodedKeyValueGetKlass(void);
```

*Source:* [include/xmlsec/nss/crypto.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/crypto.h#L908)

The public key algorithm and value are DER-encoded in accordance with the value that would be used in the Subject Public Key Info field of an X.509 certificate, per section 4.1.2.7 of [RFC5280]. The DER-encoded value is then base64-encoded.

[https://www.w3.org/TR/xmldsig-core1/#sec-DEREncodedKeyValue](https://www.w3.org/TR/xmldsig-core1/#sec-DEREncodedKeyValue)

```c
<!-- targetNamespace="http://www.w3.org/2009/xmldsig11#" -->
<element name="DEREncodedKeyValue" type="dsig11:DEREncodedKeyValueType" />
<complexType name="DEREncodedKeyValueType">
    <simpleContent>
        <extension base="base64Binary">
            <attribute name=&quot;Id&quot; type="ID" use="optional"/>
        </extension>
    </simpleContent>
</complexType>
```

**Returns:** the <dsig11:DEREncodedKeyValue/> element processing key data klass.

---
