# Application Helper Functions

**API Group:** `xmlsec_core_app`

High-level helper functions for application integration.

## Macros

### `xmlSecKeyDataAesId`

*Defined as:* `xmlSecKeyDataAesGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L45)

The AES key klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataCamelliaId`

*Defined as:* `xmlSecKeyDataCamelliaGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L51)

The Camellia key klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataChaCha20Id`

*Defined as:* `xmlSecKeyDataChaCha20GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L57)

The ChaCha20 key klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataConcatKdfId`

*Defined as:* `xmlSecKeyDataConcatKdfGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L63)

The ConcatKDF key klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataDesId`

*Defined as:* `xmlSecKeyDataDesGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L69)

The DES key klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataDhId`

*Defined as:* `xmlSecKeyDataDhGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L75)

The DH key klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataDsaId`

*Defined as:* `xmlSecKeyDataDsaGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L81)

The DSA key klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataEcId`

*Defined as:* `xmlSecKeyDataEcGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L87)

The EC key klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataGost2001Id`

*Defined as:* `xmlSecKeyDataGost2001GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L93)

The GOST2001 key klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataGostR3410_2012_256Id`

*Defined as:* `xmlSecKeyDataGostR3410_2012_256GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L99)

The GOST R 34.10-2012 256 bit key klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataGostR3410_2012_512Id`

*Defined as:* `xmlSecKeyDataGostR3410_2012_512GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L105)

The GOST R 34.10-2012 512 bit key klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataHmacId`

*Defined as:* `xmlSecKeyDataHmacGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L111)

The HMAC key klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataHkdfId`

*Defined as:* `xmlSecKeyDataHkdfGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L117)

The HKDF key klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataMLDSAId`

*Defined as:* `xmlSecKeyDataMLDSAGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L123)

The ML-DSA key klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataMLKEMId`

*Defined as:* `xmlSecKeyDataMLKEMGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L129)

The ML-KEM key klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataPbkdf2Id`

*Defined as:* `xmlSecKeyDataPbkdf2GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L135)

The PBKDF2 key klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataRsaId`

*Defined as:* `xmlSecKeyDataRsaGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L141)

The RSA key klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataSLHDSAId`

*Defined as:* `xmlSecKeyDataSLHDSAGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L147)

The SLH-DSA key klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataEdDSAId`

*Defined as:* `xmlSecKeyDataEdDSAGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L153)

The EdDSA key klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataXdhId`

*Defined as:* `xmlSecKeyDataXdhGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L159)

The XDH key klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataX509Id`

*Defined as:* `xmlSecKeyDataX509GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L165)

The X509 data klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataRawX509CertId`

*Defined as:* `xmlSecKeyDataRawX509CertGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L171)

The raw X509 certificate klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecKeyDataDEREncodedKeyValueId`

*Defined as:* `xmlSecKeyDataDEREncodedKeyValueGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L177)

The DEREncodedKeyValue key klass. Returns `xmlSecKeyDataIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecX509StoreId`

*Defined as:* `xmlSecX509StoreGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L189)

The X509 store klass. Returns `xmlSecKeyDataStoreIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformAes128CbcId`

*Defined as:* `xmlSecTransformAes128CbcGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L204)

The AES128 CBC cipher transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformAes192CbcId`

*Defined as:* `xmlSecTransformAes192CbcGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L210)

The AES192 CBC cipher transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformAes256CbcId`

*Defined as:* `xmlSecTransformAes256CbcGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L216)

The AES256 CBC cipher transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformAes128GcmId`

*Defined as:* `xmlSecTransformAes128GcmGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L222)

The AES128 GCM cipher transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformAes192GcmId`

*Defined as:* `xmlSecTransformAes192GcmGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L228)

The AES192 GCM cipher transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformAes256GcmId`

*Defined as:* `xmlSecTransformAes256GcmGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L234)

The AES256 GCM cipher transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformKWAes128Id`

*Defined as:* `xmlSecTransformKWAes128GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L240)

The AES128 key wrap transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformKWAes192Id`

*Defined as:* `xmlSecTransformKWAes192GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L246)

The AES192 key wrap transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformKWAes256Id`

*Defined as:* `xmlSecTransformKWAes256GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L252)

The AES256 key wrap transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformCamellia128CbcId`

*Defined as:* `xmlSecTransformCamellia128CbcGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L258)

The Camellia128 CBC cipher transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformCamellia192CbcId`

*Defined as:* `xmlSecTransformCamellia192CbcGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L264)

The Camellia192 CBC cipher transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformCamellia256CbcId`

*Defined as:* `xmlSecTransformCamellia256CbcGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L270)

The Camellia256 CBC cipher transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformKWCamellia128Id`

*Defined as:* `xmlSecTransformKWCamellia128GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L276)

The Camellia128 key wrap transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformKWCamellia192Id`

*Defined as:* `xmlSecTransformKWCamellia192GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L282)

The Camellia192 key wrap transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformKWCamellia256Id`

*Defined as:* `xmlSecTransformKWCamellia256GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L288)

The Camellia256 key wrap transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformChaCha20Id`

*Defined as:* `xmlSecTransformChaCha20GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L294)

The ChaCha20 stream cipher transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformChaCha20Poly1305Id`

*Defined as:* `xmlSecTransformChaCha20Poly1305GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L300)

The ChaCha20-Poly1305 AEAD cipher transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformConcatKdfId`

*Defined as:* `xmlSecTransformConcatKdfGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L306)

The ConcatKDF key derivation transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformDes3CbcId`

*Defined as:* `xmlSecTransformDes3CbcGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L312)

The Triple DES encryption transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformKWDes3Id`

*Defined as:* `xmlSecTransformKWDes3GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L318)

The Triple DES key wrap transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformDhEsId`

*Defined as:* `xmlSecTransformDhEsGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L324)

The DH-ES key agreement transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformHkdfId`

*Defined as:* `xmlSecTransformHkdfGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L330)

The HKDF key derivation transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformDsaSha1Id`

*Defined as:* `xmlSecTransformDsaSha1GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L336)

The DSA-SHA1 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformDsaSha256Id`

*Defined as:* `xmlSecTransformDsaSha256GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L342)

The DSA-SHA2-256 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformEcdhId`

*Defined as:* `xmlSecTransformEcdhGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L348)

The ECDH key agreement transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformX25519Id`

*Defined as:* `xmlSecTransformX25519GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L354)

The X25519 key agreement transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformX448Id`

*Defined as:* `xmlSecTransformX448GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L360)

The X448 key agreement transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformEcdsaSha1Id`

*Defined as:* `xmlSecTransformEcdsaSha1GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L366)

The ECDSA-SHA1 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformEcdsaSha224Id`

*Defined as:* `xmlSecTransformEcdsaSha224GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L373)

The ECDSA-SHA2-224 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformEcdsaSha256Id`

*Defined as:* `xmlSecTransformEcdsaSha256GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L379)

The ECDSA-SHA2-256 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformEcdsaSha384Id`

*Defined as:* `xmlSecTransformEcdsaSha384GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L385)

The ECDSA-SHA2-384 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformEcdsaSha512Id`

*Defined as:* `xmlSecTransformEcdsaSha512GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L391)

The ECDSA-SHA2-512 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformEcdsaSha3_224Id`

*Defined as:* `xmlSecTransformEcdsaSha3_224GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L398)

The ECDSA-SHA3-224 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformEcdsaSha3_256Id`

*Defined as:* `xmlSecTransformEcdsaSha3_256GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L404)

The ECDSA-SHA3-256 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformEcdsaSha3_384Id`

*Defined as:* `xmlSecTransformEcdsaSha3_384GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L410)

The ECDSA-SHA3-384 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformEcdsaSha3_512Id`

*Defined as:* `xmlSecTransformEcdsaSha3_512GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L416)

The ECDSA-SHA3-512 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformEcdsaRipemd160Id`

*Defined as:* `xmlSecTransformEcdsaRipemd160GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L423)

The ECDSA-RIPEMD160 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformGost2001GostR3411_94Id`

*Defined as:* `xmlSecTransformGost2001GostR3411_94GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L429)

The GOST2001-GOSTR3411_94 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformGostR3410_2012GostR3411_2012_256Id`

*Defined as:* `xmlSecTransformGostR3410_2012GostR3411_2012_256GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L436)

The GOST R 34.10-2012 - GOST R 34.11-2012 256 bit signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformGostR3410_2012GostR3411_2012_512Id`

*Defined as:* `xmlSecTransformGostR3410_2012GostR3411_2012_512GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L443)

The GOST R 34.10-2012 - GOST R 34.11-2012 512 bit signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformHmacMd5Id`

*Defined as:* `xmlSecTransformHmacMd5GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L450)

The HMAC with MD5 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformHmacRipemd160Id`

*Defined as:* `xmlSecTransformHmacRipemd160GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L456)

The HMAC with RIPEMD160 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformHmacSha1Id`

*Defined as:* `xmlSecTransformHmacSha1GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L462)

The HMAC with SHA1 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformHmacSha224Id`

*Defined as:* `xmlSecTransformHmacSha224GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L468)

The HMAC with SHA2-224 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformHmacSha256Id`

*Defined as:* `xmlSecTransformHmacSha256GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L474)

The HMAC with SHA2-256 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformHmacSha384Id`

*Defined as:* `xmlSecTransformHmacSha384GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L480)

The HMAC with SHA2-384 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformHmacSha512Id`

*Defined as:* `xmlSecTransformHmacSha512GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L486)

The HMAC with SHA2-512 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformMd5Id`

*Defined as:* `xmlSecTransformMd5GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L492)

The MD5 digest transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformMLDSA44Id`

*Defined as:* `xmlSecTransformMLDSA44GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L498)

The ML-DSA-44 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformMLDSA65Id`

*Defined as:* `xmlSecTransformMLDSA65GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L504)

The ML-DSA-65 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformMLDSA87Id`

*Defined as:* `xmlSecTransformMLDSA87GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L510)

The ML-DSA-87 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformMLKEM512Id`

*Defined as:* `xmlSecTransformMLKEM512GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L517)

The ML-KEM-512 key transport transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformMLKEM768Id`

*Defined as:* `xmlSecTransformMLKEM768GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L523)

The ML-KEM-768 key transport transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformMLKEM1024Id`

*Defined as:* `xmlSecTransformMLKEM1024GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L529)

The ML-KEM-1024 key transport transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformPbkdf2Id`

*Defined as:* `xmlSecTransformPbkdf2GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L536)

The PBKDF2 key derivation transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformRipemd160Id`

*Defined as:* `xmlSecTransformRipemd160GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L542)

The RIPEMD160 digest transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformRsaMd5Id`

*Defined as:* `xmlSecTransformRsaMd5GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L548)

The RSA-MD5 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformRsaRipemd160Id`

*Defined as:* `xmlSecTransformRsaRipemd160GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L554)

The RSA-RIPEMD160 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformRsaSha1Id`

*Defined as:* `xmlSecTransformRsaSha1GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L560)

The RSA-SHA1 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformRsaSha224Id`

*Defined as:* `xmlSecTransformRsaSha224GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L566)

The RSA-SHA2-224 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformRsaSha256Id`

*Defined as:* `xmlSecTransformRsaSha256GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L572)

The RSA-SHA2-256 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformRsaSha384Id`

*Defined as:* `xmlSecTransformRsaSha384GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L578)

The RSA-SHA2-384 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformRsaSha512Id`

*Defined as:* `xmlSecTransformRsaSha512GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L584)

The RSA-SHA2-512 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformRsaPssSha1Id`

*Defined as:* `xmlSecTransformRsaPssSha1GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L591)

The RSA-PSS-SHA1 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformRsaPssSha224Id`

*Defined as:* `xmlSecTransformRsaPssSha224GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L598)

The RSA-PSS-SHA2-224 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformRsaPssSha256Id`

*Defined as:* `xmlSecTransformRsaPssSha256GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L604)

The RSA-PSS-SHA2-256 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformRsaPssSha384Id`

*Defined as:* `xmlSecTransformRsaPssSha384GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L610)

The RSA-PSS-SHA2-384 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformRsaPssSha512Id`

*Defined as:* `xmlSecTransformRsaPssSha512GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L616)

The RSA-PSS-SHA2-512 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformRsaPssSha3_224Id`

*Defined as:* `xmlSecTransformRsaPssSha3_224GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L623)

The RSA-PSS-SHA3-224 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformRsaPssSha3_256Id`

*Defined as:* `xmlSecTransformRsaPssSha3_256GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L629)

The RSA-PSS-SHA3-256 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformRsaPssSha3_384Id`

*Defined as:* `xmlSecTransformRsaPssSha3_384GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L635)

The RSA-PSS-SHA3-384 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformRsaPssSha3_512Id`

*Defined as:* `xmlSecTransformRsaPssSha3_512GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L641)

The RSA-PSS-SHA3-512 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformRsaPkcs1Id`

*Defined as:* `xmlSecTransformRsaPkcs1GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L648)

The RSA-PKCS1 key transport transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformRsaOaepId`

*Defined as:* `xmlSecTransformRsaOaepGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L654)

The RSA-OAEP key transport transform klass (XMLEnc 1.0). Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformRsaOaepEnc11Id`

*Defined as:* `xmlSecTransformRsaOaepEnc11GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L660)

The RSA-OAEP key transport transform klass (XMLEnc 1.1). Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformSLHDSA_SHA2_128f_Id`

*Defined as:* `xmlSecTransformSLHDSA_SHA2_128fGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L666)

The SLH-DSA-SHA2-128f signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformSLHDSA_SHA2_128s_Id`

*Defined as:* `xmlSecTransformSLHDSA_SHA2_128sGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L672)

The SLH-DSA-SHA2-128s signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformSLHDSA_SHA2_192f_Id`

*Defined as:* `xmlSecTransformSLHDSA_SHA2_192fGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L678)

The SLH-DSA-SHA2-192f signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformSLHDSA_SHA2_192s_Id`

*Defined as:* `xmlSecTransformSLHDSA_SHA2_192sGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L684)

The SLH-DSA-SHA2-192s signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformSLHDSA_SHA2_256f_Id`

*Defined as:* `xmlSecTransformSLHDSA_SHA2_256fGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L690)

The SLH-DSA-SHA2-256f signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformSLHDSA_SHA2_256s_Id`

*Defined as:* `xmlSecTransformSLHDSA_SHA2_256sGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L696)

The SLH-DSA-SHA2-256s signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformEdDSAEd25519Id`

*Defined as:* `xmlSecTransformEdDSAEd25519GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L703)

The EdDSA-Ed25519 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformEdDSAEd25519ctxId`

*Defined as:* `xmlSecTransformEdDSAEd25519ctxGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L709)

The EdDSA-Ed25519ctx signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformEdDSAEd25519phId`

*Defined as:* `xmlSecTransformEdDSAEd25519phGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L715)

The EdDSA-Ed25519ph signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformEdDSAEd448Id`

*Defined as:* `xmlSecTransformEdDSAEd448GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L721)

The EdDSA-Ed448 signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformEdDSAEd448phId`

*Defined as:* `xmlSecTransformEdDSAEd448phGetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L727)

The EdDSA-Ed448ph signature transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformGostR3411_94Id`

*Defined as:* `xmlSecTransformGostR3411_94GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L735)

The GOST R 34.11-94 digest transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformGostR3411_2012_256Id`

*Defined as:* `xmlSecTransformGostR3411_2012_256GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L741)

The GOST R 34.11-2012 256 bit digest transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformGostR3411_2012_512Id`

*Defined as:* `xmlSecTransformGostR3411_2012_512GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L747)

The GOST R 34.11-2012 512 bit digest transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformSha1Id`

*Defined as:* `xmlSecTransformSha1GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L754)

The SHA1 digest transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformSha224Id`

*Defined as:* `xmlSecTransformSha224GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L761)

The SHA2-224 digest transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformSha256Id`

*Defined as:* `xmlSecTransformSha256GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L767)

The SHA2-256 digest transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformSha384Id`

*Defined as:* `xmlSecTransformSha384GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L773)

The SHA2-384 digest transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformSha512Id`

*Defined as:* `xmlSecTransformSha512GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L779)

The SHA2-512 digest transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformSha3_224Id`

*Defined as:* `xmlSecTransformSha3_224GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L787)

The SHA3-224 digest transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformSha3_256Id`

*Defined as:* `xmlSecTransformSha3_256GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L793)

The SHA3-256 digest transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformSha3_384Id`

*Defined as:* `xmlSecTransformSha3_384GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L799)

The SHA3-384 digest transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

### `xmlSecTransformSha3_512Id`

*Defined as:* `xmlSecTransformSha3_512GetKlass()`

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L805)

The SHA3-512 digest transform klass. Returns `xmlSecTransformIdUnknown` if the crypto engine is not loaded or the klass is not implemented.

---

## Functions

### `xmlSecCryptoInit`

```c
int xmlSecCryptoInit(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L32)

Initializes the XMLSec crypto engine.

XMLSec library specific crypto engine initialization.

Note: The application SHOULD NOT initialize the XML Security Library more than once per process.

**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecCryptoShutdown`

```c
int xmlSecCryptoShutdown(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L33)

Shuts down the XMLSec crypto engine.

XMLSec library specific crypto engine shutdown.

Note: Once this function has been called it might be impossible to reinitialise the library correctly.

**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecCryptoKeysMngrInit`

```c
int xmlSecCryptoKeysMngrInit(xmlSecKeysMngrPtr mngr);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L34)

Adds crypto key data stores to the keys manager.

Adds crypto specific key data stores to the keys manager. 

**Parameters:**

- `mngr` — the pointer to keys manager.


**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecKeyDataAesGetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataAesGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L46)

The AES key data klass.

**Returns:** AES key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the AES key data klass is not implemented).

---

### `xmlSecKeyDataCamelliaGetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataCamelliaGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L52)

The Camellia key data klass.

**Returns:** Camellia key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the Camellia key data klass is not implemented).

---

### `xmlSecKeyDataChaCha20GetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataChaCha20GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L58)

The ChaCha20 key data klass.

**Returns:** ChaCha20 key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the ChaCha20 key data klass is not implemented).

---

### `xmlSecKeyDataConcatKdfGetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataConcatKdfGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L64)

The ConcatKDF key data klass.

**Returns:** ConcatKDF key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the ConcatKDF key data klass is not implemented).

---

### `xmlSecKeyDataDesGetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataDesGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L70)

The DES key data klass.

**Returns:** DES key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the DES key data klass is not implemented).

---

### `xmlSecKeyDataDhGetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataDhGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L76)

The DH key data klass.

**Returns:** DH key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the DH key data klass is not implemented).

---

### `xmlSecKeyDataDsaGetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataDsaGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L82)

The DSA key data klass.

**Returns:** DSA key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the DSA key data klass is not implemented).

---

### `xmlSecKeyDataEcGetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataEcGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L88)

The EC key data klass.

**Returns:** EC key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the EC key data klass is not implemented).

---

### `xmlSecKeyDataGost2001GetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataGost2001GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L94)

The GOST2001 key data klass.

**Returns:** GOST2001 key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the GOST2001 key data klass is not implemented).

---

### `xmlSecKeyDataGostR3410_2012_256GetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataGostR3410_2012_256GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L100)

The GOST R 34.10-2012 256 bit key data klass.

**Returns:** GOST R 34.10-2012 256 bit key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the GOST R 34.10-2012 key data klass is not implemented).

---

### `xmlSecKeyDataGostR3410_2012_512GetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataGostR3410_2012_512GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L106)

The GOST R 34.10-2012 512 bit key data klass.

**Returns:** GOST R 34.10-2012 512 bit key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the GOST R 34.10-2012 key data klass is not implemented).

---

### `xmlSecKeyDataHmacGetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataHmacGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L112)

The HMAC key data klass.

**Returns:** HMAC key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the HMAC key data klass is not implemented).

---

### `xmlSecKeyDataHkdfGetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataHkdfGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L118)

The HKDF key data klass.

**Returns:** HKDF key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the HKDF key data klass is not implemented).

---

### `xmlSecKeyDataMLDSAGetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataMLDSAGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L124)

The ML-DSA key data klass.

**Returns:** ML-DSA key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the ML-DSA key data klass is not implemented).

---

### `xmlSecKeyDataMLKEMGetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataMLKEMGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L130)

The ML-KEM key data klass.

**Returns:** ML-KEM key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the ML-KEM key data klass is not implemented).

---

### `xmlSecKeyDataPbkdf2GetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataPbkdf2GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L136)

The PBKDF2 key data klass.

**Returns:** PBKDF2 key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the PBKDF2 key data klass is not implemented).

---

### `xmlSecKeyDataRsaGetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataRsaGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L142)

The RSA key data klass.

**Returns:** RSA key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the RSA key data klass is not implemented).

---

### `xmlSecKeyDataSLHDSAGetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataSLHDSAGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L148)

The SLH-DSA key data klass.

**Returns:** SLH-DSA key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the SLH-DSA key data klass is not implemented).

---

### `xmlSecKeyDataEdDSAGetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataEdDSAGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L154)

The EdDSA key data klass.

**Returns:** EdDSA key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the EdDSA key data klass is not implemented).

---

### `xmlSecKeyDataXdhGetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataXdhGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L160)

The XDH key data klass.

**Returns:** XDH key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the XDH key data klass is not implemented).

---

### `xmlSecKeyDataX509GetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataX509GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L166)

The X509 key data klass.

**Returns:** X509 key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the X509 key data klass is not implemented).

---

### `xmlSecKeyDataRawX509CertGetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataRawX509CertGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L172)

The raw X509 cert key data klass.

**Returns:** raw X509 cert key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the raw X509 cert key data klass is not implemented).

---

### `xmlSecKeyDataDEREncodedKeyValueGetKlass`

```c
xmlSecKeyDataId xmlSecKeyDataDEREncodedKeyValueGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L178)

The DEREncodedKeyValue key data klass.

**Returns:** DEREncodedKeyValue key data klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the DEREncodedKeyValue key data klass is not implemented).

---

### `xmlSecX509StoreGetKlass`

```c
xmlSecKeyDataStoreId xmlSecX509StoreGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L190)

The X509 certificates key data store klass.

**Returns:** pointer to X509 certificates key data store klass or NULL if an error occurs (xmlsec-crypto library is not loaded or the X509 certificates key data store klass is not implemented).

---

### `xmlSecTransformAes128CbcGetKlass`

```c
xmlSecTransformId xmlSecTransformAes128CbcGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L205)

AES 128 CBC encryption transform klass.

**Returns:** pointer to AES 128 CBC encryption transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformAes192CbcGetKlass`

```c
xmlSecTransformId xmlSecTransformAes192CbcGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L211)

AES 192 CBC encryption transform klass.

**Returns:** pointer to AES 192 CBC encryption transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformAes256CbcGetKlass`

```c
xmlSecTransformId xmlSecTransformAes256CbcGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L217)

AES 256 CBC encryption transform klass.

**Returns:** pointer to AES 256 CBC encryption transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformAes128GcmGetKlass`

```c
xmlSecTransformId xmlSecTransformAes128GcmGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L223)

AES 128 GCM encryption transform klass.

**Returns:** pointer to AES 128 GCM encryption transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformAes192GcmGetKlass`

```c
xmlSecTransformId xmlSecTransformAes192GcmGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L229)

AES 192 GCM encryption transform klass.

**Returns:** pointer to AES 192 GCM encryption transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformAes256GcmGetKlass`

```c
xmlSecTransformId xmlSecTransformAes256GcmGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L235)

AES 256 GCM encryption transform klass.

**Returns:** pointer to AES 256 GCM encryption transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformKWAes128GetKlass`

```c
xmlSecTransformId xmlSecTransformKWAes128GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L241)

The AES-128 key wrapper transform klass.

**Returns:** AES-128 key wrapper transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformKWAes192GetKlass`

```c
xmlSecTransformId xmlSecTransformKWAes192GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L247)

The AES-192 key wrapper transform klass.

**Returns:** AES-192 key wrapper transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformKWAes256GetKlass`

```c
xmlSecTransformId xmlSecTransformKWAes256GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L253)

The AES-256 key wrapper transform klass.

**Returns:** AES-256 key wrapper transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformCamellia128CbcGetKlass`

```c
xmlSecTransformId xmlSecTransformCamellia128CbcGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L259)

Camellia 128 CBC encryption transform klass.

**Returns:** pointer to Camellia 128 CBC encryption transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformCamellia192CbcGetKlass`

```c
xmlSecTransformId xmlSecTransformCamellia192CbcGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L265)

Camellia 192 CBC encryption transform klass.

**Returns:** pointer to Camellia 192 CBC encryption transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformCamellia256CbcGetKlass`

```c
xmlSecTransformId xmlSecTransformCamellia256CbcGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L271)

Camellia 256 CBC encryption transform klass.

**Returns:** pointer to Camellia 256 CBC encryption transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformKWCamellia128GetKlass`

```c
xmlSecTransformId xmlSecTransformKWCamellia128GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L277)

Camellia 128 key wrapper transform klass.

**Returns:** pointer to Camellia 128 key wrapper transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformKWCamellia192GetKlass`

```c
xmlSecTransformId xmlSecTransformKWCamellia192GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L283)

Camellia 192 key wrapper transform klass.

**Returns:** pointer to Camellia 192 key wrapper transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformKWCamellia256GetKlass`

```c
xmlSecTransformId xmlSecTransformKWCamellia256GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L289)

Camellia 256 key wrapper transform klass.

**Returns:** pointer to Camellia 256 key wrapper transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformChaCha20GetKlass`

```c
xmlSecTransformId xmlSecTransformChaCha20GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L295)

ChaCha20 stream cipher encryption transform klass.

**Returns:** pointer to ChaCha20 stream cipher encryption transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformChaCha20Poly1305GetKlass`

```c
xmlSecTransformId xmlSecTransformChaCha20Poly1305GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L301)

ChaCha20-Poly1305 AEAD encryption transform klass.

**Returns:** pointer to ChaCha20-Poly1305 AEAD encryption transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformConcatKdfGetKlass`

```c
xmlSecTransformId xmlSecTransformConcatKdfGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L307)

ConcatKDF key derivation transform klass.

**Returns:** pointer to ConcatKDF key derivation transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformDes3CbcGetKlass`

```c
xmlSecTransformId xmlSecTransformDes3CbcGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L313)

Triple DES CBC encryption transform klass.

**Returns:** pointer to Triple DES encryption transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformKWDes3GetKlass`

```c
xmlSecTransformId xmlSecTransformKWDes3GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L319)

The Triple DES key wrapper transform klass.

**Returns:** Triple DES key wrapper transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformDhEsGetKlass`

```c
xmlSecTransformId xmlSecTransformDhEsGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L325)

DH-ES key agreement transform klass.

**Returns:** pointer to DH-ES key agreement transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformHkdfGetKlass`

```c
xmlSecTransformId xmlSecTransformHkdfGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L331)

HKDF key derivation transform klass.

**Returns:** pointer to HKDF key derivation transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformDsaSha1GetKlass`

```c
xmlSecTransformId xmlSecTransformDsaSha1GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L337)

The DSA-SHA1 signature transform klass.

**Returns:** DSA-SHA1 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformDsaSha256GetKlass`

```c
xmlSecTransformId xmlSecTransformDsaSha256GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L343)

The DSA-SHA2-256 signature transform klass.

**Returns:** DSA-SHA2-256 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformEcdhGetKlass`

```c
xmlSecTransformId xmlSecTransformEcdhGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L349)

ECDH key agreement transform klass.

**Returns:** pointer to ECDH key agreement transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformX25519GetKlass`

```c
xmlSecTransformId xmlSecTransformX25519GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L355)

X25519 key agreement transform klass.

**Returns:** pointer to X25519 key agreement transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformX448GetKlass`

```c
xmlSecTransformId xmlSecTransformX448GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L361)

X448 key agreement transform klass.

**Returns:** pointer to X448 key agreement transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformEcdsaSha1GetKlass`

```c
xmlSecTransformId xmlSecTransformEcdsaSha1GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L367)

The ECDSA-SHA1 signature transform klass.

**Returns:** ECDSA-SHA1 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformEcdsaSha224GetKlass`

```c
xmlSecTransformId xmlSecTransformEcdsaSha224GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L374)

The ECDSA-SHA2-224 signature transform klass.

**Returns:** ECDSA-SHA2-224 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformEcdsaSha256GetKlass`

```c
xmlSecTransformId xmlSecTransformEcdsaSha256GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L380)

The ECDSA-SHA2-256 signature transform klass.

**Returns:** ECDSA-SHA2-256 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformEcdsaSha384GetKlass`

```c
xmlSecTransformId xmlSecTransformEcdsaSha384GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L386)

The ECDSA-SHA2-384 signature transform klass.

**Returns:** ECDSA-SHA2-384 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformEcdsaSha512GetKlass`

```c
xmlSecTransformId xmlSecTransformEcdsaSha512GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L392)

The ECDSA-SHA2-512 signature transform klass.

**Returns:** ECDSA-SHA2-512 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformEcdsaSha3_224GetKlass`

```c
xmlSecTransformId xmlSecTransformEcdsaSha3_224GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L399)

The ECDSA-SHA3-224 signature transform klass.

**Returns:** ECDSA-SHA3-224 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformEcdsaSha3_256GetKlass`

```c
xmlSecTransformId xmlSecTransformEcdsaSha3_256GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L405)

The ECDSA-SHA3-256 signature transform klass.

**Returns:** ECDSA-SHA3-256 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformEcdsaSha3_384GetKlass`

```c
xmlSecTransformId xmlSecTransformEcdsaSha3_384GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L411)

The ECDSA-SHA3-384 signature transform klass.

**Returns:** ECDSA-SHA3-384 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformEcdsaSha3_512GetKlass`

```c
xmlSecTransformId xmlSecTransformEcdsaSha3_512GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L417)

The ECDSA-SHA3-512 signature transform klass.

**Returns:** ECDSA-SHA3-512 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformEcdsaRipemd160GetKlass`

```c
xmlSecTransformId xmlSecTransformEcdsaRipemd160GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L424)

The ECDSA-RIPEMD160 signature transform klass.

**Returns:** ECDSA-RIPEMD160 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformGost2001GostR3411_94GetKlass`

```c
xmlSecTransformId xmlSecTransformGost2001GostR3411_94GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L430)

Gets the GOST2001-GOSTR3411_94 signature transform klass.

The GOST2001-GOSTR3411_94 signature transform klass. 

**Returns:** GOST2001-GOSTR3411_94 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformGostR3410_2012GostR3411_2012_256GetKlass`

```c
xmlSecTransformId xmlSecTransformGostR3410_2012GostR3411_2012_256GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L437)

Gets GOST R 34.10-2012/R 34.11-2012 256-bit signature klass.

The GOST R 34.10-2012 - GOST R 34.11-2012 256 bit signature transform klass. 

**Returns:** GOST R 34.10-2012 - GOST R 34.11-2012 256 bit signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformGostR3410_2012GostR3411_2012_512GetKlass`

```c
xmlSecTransformId xmlSecTransformGostR3410_2012GostR3411_2012_512GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L444)

Gets GOST R 34.10-2012/R 34.11-2012 512-bit signature klass.

The GOST R 34.10-2012 - GOST R 34.11-2012 512 bit signature transform klass. 

**Returns:** GOST R 34.10-2012 - GOST R 34.11-2012 512 bit signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformHmacMd5GetKlass`

```c
xmlSecTransformId xmlSecTransformHmacMd5GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L451)

The HMAC-MD5 transform klass.

**Returns:** the HMAC-MD5 transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformHmacRipemd160GetKlass`

```c
xmlSecTransformId xmlSecTransformHmacRipemd160GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L457)

The HMAC-RIPEMD160 transform klass.

**Returns:** the HMAC-RIPEMD160 transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformHmacSha1GetKlass`

```c
xmlSecTransformId xmlSecTransformHmacSha1GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L463)

The HMAC-SHA1 transform klass.

**Returns:** the HMAC-SHA1 transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformHmacSha224GetKlass`

```c
xmlSecTransformId xmlSecTransformHmacSha224GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L469)

The HMAC-SHA224 transform klass.

**Returns:** the HMAC-SHA224 transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformHmacSha256GetKlass`

```c
xmlSecTransformId xmlSecTransformHmacSha256GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L475)

The HMAC-SHA256 transform klass.

**Returns:** the HMAC-SHA256 transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformHmacSha384GetKlass`

```c
xmlSecTransformId xmlSecTransformHmacSha384GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L481)

The HMAC-SHA384 transform klass.

**Returns:** the HMAC-SHA384 transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformHmacSha512GetKlass`

```c
xmlSecTransformId xmlSecTransformHmacSha512GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L487)

The HMAC-SHA512 transform klass.

**Returns:** the HMAC-SHA512 transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformMd5GetKlass`

```c
xmlSecTransformId xmlSecTransformMd5GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L493)

MD5 digest transform klass.

**Returns:** pointer to MD5 digest transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformMLDSA44GetKlass`

```c
xmlSecTransformId xmlSecTransformMLDSA44GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L499)

The ML-DSA-44 signature transform klass.

**Returns:** ML-DSA-44 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformMLDSA65GetKlass`

```c
xmlSecTransformId xmlSecTransformMLDSA65GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L505)

The ML-DSA-65 signature transform klass.

**Returns:** ML-DSA-65 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformMLDSA87GetKlass`

```c
xmlSecTransformId xmlSecTransformMLDSA87GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L511)

The ML-DSA-87 signature transform klass.

**Returns:** ML-DSA-87 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformMLKEM512GetKlass`

```c
xmlSecTransformId xmlSecTransformMLKEM512GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L518)

The ML-KEM-512 key transport transform klass.

**Returns:** ML-KEM-512 key transport transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformMLKEM768GetKlass`

```c
xmlSecTransformId xmlSecTransformMLKEM768GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L524)

The ML-KEM-768 key transport transform klass.

**Returns:** ML-KEM-768 key transport transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformMLKEM1024GetKlass`

```c
xmlSecTransformId xmlSecTransformMLKEM1024GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L530)

The ML-KEM-1024 key transport transform klass.

**Returns:** ML-KEM-1024 key transport transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformPbkdf2GetKlass`

```c
xmlSecTransformId xmlSecTransformPbkdf2GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L537)

PBKDF2 key derivation transform klass.

**Returns:** pointer to PBKDF2 key derivation transform or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformRipemd160GetKlass`

```c
xmlSecTransformId xmlSecTransformRipemd160GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L543)

RIPEMD-160 digest transform klass.

**Returns:** pointer to RIPEMD-160 digest transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformRsaMd5GetKlass`

```c
xmlSecTransformId xmlSecTransformRsaMd5GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L549)

The RSA-MD5 signature transform klass.

**Returns:** RSA-MD5 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformRsaRipemd160GetKlass`

```c
xmlSecTransformId xmlSecTransformRsaRipemd160GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L555)

The RSA-RIPEMD160 signature transform klass.

**Returns:** RSA-RIPEMD160 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformRsaSha1GetKlass`

```c
xmlSecTransformId xmlSecTransformRsaSha1GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L561)

The RSA-SHA1 signature transform klass.

**Returns:** RSA-SHA1 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformRsaSha224GetKlass`

```c
xmlSecTransformId xmlSecTransformRsaSha224GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L567)

The RSA-SHA2-224 signature transform klass.

**Returns:** RSA-SHA2-224 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformRsaSha256GetKlass`

```c
xmlSecTransformId xmlSecTransformRsaSha256GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L573)

The RSA-SHA2-256 signature transform klass.

**Returns:** RSA-SHA2-256 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformRsaSha384GetKlass`

```c
xmlSecTransformId xmlSecTransformRsaSha384GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L579)

The RSA-SHA2-384 signature transform klass.

**Returns:** RSA-SHA2-384 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformRsaSha512GetKlass`

```c
xmlSecTransformId xmlSecTransformRsaSha512GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L585)

The RSA-SHA2-512 signature transform klass.

**Returns:** RSA-SHA2-512 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformRsaPssSha1GetKlass`

```c
xmlSecTransformId xmlSecTransformRsaPssSha1GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L592)

The RSA-PSS-SHA1 signature transform klass.

**Returns:** RSA-PSS-SHA1 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformRsaPssSha224GetKlass`

```c
xmlSecTransformId xmlSecTransformRsaPssSha224GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L599)

The RSA-PSS-SHA2-224 signature transform klass.

**Returns:** RSA-PSS-SHA2-224 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformRsaPssSha256GetKlass`

```c
xmlSecTransformId xmlSecTransformRsaPssSha256GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L605)

The RSA-PSS-SHA2-256 signature transform klass.

**Returns:** RSA-PSS-SHA2-256 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformRsaPssSha384GetKlass`

```c
xmlSecTransformId xmlSecTransformRsaPssSha384GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L611)

The RSA-PSS-SHA2-384 signature transform klass.

**Returns:** RSA-PSS-SHA2-384 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformRsaPssSha512GetKlass`

```c
xmlSecTransformId xmlSecTransformRsaPssSha512GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L617)

The RSA-PSS-SHA2-512 signature transform klass.

**Returns:** RSA-PSS-SHA2-512 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformRsaPssSha3_224GetKlass`

```c
xmlSecTransformId xmlSecTransformRsaPssSha3_224GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L624)

The RSA-PSS-SHA3-224 signature transform klass.

**Returns:** RSA-PSS-SHA3-224 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformRsaPssSha3_256GetKlass`

```c
xmlSecTransformId xmlSecTransformRsaPssSha3_256GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L630)

The RSA-PSS-SHA3-256 signature transform klass.

**Returns:** RSA-PSS-SHA3-256 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformRsaPssSha3_384GetKlass`

```c
xmlSecTransformId xmlSecTransformRsaPssSha3_384GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L636)

The RSA-PSS-SHA3-384 signature transform klass.

**Returns:** RSA-PSS-SHA3-384 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformRsaPssSha3_512GetKlass`

```c
xmlSecTransformId xmlSecTransformRsaPssSha3_512GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L642)

The RSA-PSS-SHA3-512 signature transform klass.

**Returns:** RSA-PSS-SHA3-512 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformRsaPkcs1GetKlass`

```c
xmlSecTransformId xmlSecTransformRsaPkcs1GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L649)

The RSA-PKCS1 key transport transform klass.

**Returns:** RSA-PKCS1 key transport transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformRsaOaepGetKlass`

```c
xmlSecTransformId xmlSecTransformRsaOaepGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L655)

Gets the RSA-OAEP key transport transform klass (XMLEnc 1.0).

The RSA-OAEP key transport transform klass (XMLEnc 1.0). 

**Returns:** RSA-OAEP key transport (XMLEnc 1.0) transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformRsaOaepEnc11GetKlass`

```c
xmlSecTransformId xmlSecTransformRsaOaepEnc11GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L661)

Gets the RSA-OAEP transform klass (XMLEnc 1.1).

The RSA-OAEP key transport transform klass (XMLEnc 1.1). 

**Returns:** RSA-OAEP key transport transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformSLHDSA_SHA2_128fGetKlass`

```c
xmlSecTransformId xmlSecTransformSLHDSA_SHA2_128fGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L667)

The SLH-DSA-SHA2-128f signature transform klass.

**Returns:** SLH-DSA-SHA2-128f signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformSLHDSA_SHA2_128sGetKlass`

```c
xmlSecTransformId xmlSecTransformSLHDSA_SHA2_128sGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L673)

The SLH-DSA-SHA2-128s signature transform klass.

**Returns:** SLH-DSA-SHA2-128s signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformSLHDSA_SHA2_192fGetKlass`

```c
xmlSecTransformId xmlSecTransformSLHDSA_SHA2_192fGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L679)

The SLH-DSA-SHA2-192f signature transform klass.

**Returns:** SLH-DSA-SHA2-192f signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformSLHDSA_SHA2_192sGetKlass`

```c
xmlSecTransformId xmlSecTransformSLHDSA_SHA2_192sGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L685)

The SLH-DSA-SHA2-192s signature transform klass.

**Returns:** SLH-DSA-SHA2-192s signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformSLHDSA_SHA2_256fGetKlass`

```c
xmlSecTransformId xmlSecTransformSLHDSA_SHA2_256fGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L691)

The SLH-DSA-SHA2-256f signature transform klass.

**Returns:** SLH-DSA-SHA2-256f signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformSLHDSA_SHA2_256sGetKlass`

```c
xmlSecTransformId xmlSecTransformSLHDSA_SHA2_256sGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L697)

The SLH-DSA-SHA2-256s signature transform klass.

**Returns:** SLH-DSA-SHA2-256s signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformEdDSAEd25519GetKlass`

```c
xmlSecTransformId xmlSecTransformEdDSAEd25519GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L704)

The EdDSA-Ed25519 signature transform klass.

**Returns:** EdDSA-Ed25519 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformEdDSAEd25519ctxGetKlass`

```c
xmlSecTransformId xmlSecTransformEdDSAEd25519ctxGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L710)

The EdDSA-Ed25519ctx signature transform klass.

**Returns:** EdDSA-Ed25519ctx signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformEdDSAEd25519phGetKlass`

```c
xmlSecTransformId xmlSecTransformEdDSAEd25519phGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L716)

The EdDSA-Ed25519ph signature transform klass.

**Returns:** EdDSA-Ed25519ph signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformEdDSAEd448GetKlass`

```c
xmlSecTransformId xmlSecTransformEdDSAEd448GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L722)

The EdDSA-Ed448 signature transform klass.

**Returns:** EdDSA-Ed448 signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformEdDSAEd448phGetKlass`

```c
xmlSecTransformId xmlSecTransformEdDSAEd448phGetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L728)

The EdDSA-Ed448ph signature transform klass.

**Returns:** EdDSA-Ed448ph signature transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformGostR3411_94GetKlass`

```c
xmlSecTransformId xmlSecTransformGostR3411_94GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L736)

GOST R 34.11-94 digest transform klass.

**Returns:** pointer to GOST R 34.11-94 digest transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformGostR3411_2012_256GetKlass`

```c
xmlSecTransformId xmlSecTransformGostR3411_2012_256GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L742)

GOST R 34.11-2012 256 bit digest transform klass.

**Returns:** pointer to GOST R 34.11-2012 256 bit digest transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformGostR3411_2012_512GetKlass`

```c
xmlSecTransformId xmlSecTransformGostR3411_2012_512GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L748)

GOST R 34.11-2012 512 bit digest transform klass.

**Returns:** pointer to GOST R 34.11-2012 512 bit digest transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformSha1GetKlass`

```c
xmlSecTransformId xmlSecTransformSha1GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L755)

SHA-1 digest transform klass.

**Returns:** pointer to SHA-1 digest transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformSha224GetKlass`

```c
xmlSecTransformId xmlSecTransformSha224GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L762)

SHA2-224 digest transform klass.

**Returns:** pointer to SHA2-224 digest transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformSha256GetKlass`

```c
xmlSecTransformId xmlSecTransformSha256GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L768)

SHA2-256 digest transform klass.

**Returns:** pointer to SHA2-256 digest transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformSha384GetKlass`

```c
xmlSecTransformId xmlSecTransformSha384GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L774)

SHA2-384 digest transform klass.

**Returns:** pointer to SHA2-384 digest transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformSha512GetKlass`

```c
xmlSecTransformId xmlSecTransformSha512GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L780)

SHA2-512 digest transform klass.

**Returns:** pointer to SHA2-512 digest transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformSha3_224GetKlass`

```c
xmlSecTransformId xmlSecTransformSha3_224GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L788)

SHA3-224 digest transform klass.

**Returns:** pointer to SHA3-224 digest transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformSha3_256GetKlass`

```c
xmlSecTransformId xmlSecTransformSha3_256GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L794)

SHA3-256 digest transform klass.

**Returns:** pointer to SHA3-256 digest transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformSha3_384GetKlass`

```c
xmlSecTransformId xmlSecTransformSha3_384GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L800)

SHA3-384 digest transform klass.

**Returns:** pointer to SHA3-384 digest transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecTransformSha3_512GetKlass`

```c
xmlSecTransformId xmlSecTransformSha3_512GetKlass(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L806)

SHA3-512 digest transform klass.

**Returns:** pointer to SHA3-512 digest transform klass or NULL if an error occurs (the xmlsec-crypto library is not loaded or this transform is not implemented).

---

### `xmlSecCryptoAppInit`

```c
int xmlSecCryptoAppInit(const char *config);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L813)

Initializes the crypto engine for the command-line utility.

General crypto engine initialization. This function is used by the XMLSec command-line utility and is called before the `xmlSecInit` function.

Note: The application SHOULD NOT initialize the XML Security Library more than once per process.

**Parameters:**

- `config` — the path to crypto library configuration.


**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecCryptoAppShutdown`

```c
int xmlSecCryptoAppShutdown(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L814)

Shuts down the crypto engine for the command-line utility.

General crypto engine shutdown. This function is used by the XMLSec command-line utility and is called after the `xmlSecShutdown` function.

Note: Once this function has been called it might be impossible to reinitialise the library correctly.

**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecCryptoAppDefaultKeysMngrInit`

```c
int xmlSecCryptoAppDefaultKeysMngrInit(xmlSecKeysMngrPtr mngr);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L815)

Initializes the keys manager with default stores.

Initializes `mngr` with simple keys store `xmlSecSimpleKeysStoreId` and default crypto key data stores. 

**Parameters:**

- `mngr` — the pointer to keys manager.


**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecCryptoAppDefaultKeysMngrAdoptKey`

```c
int xmlSecCryptoAppDefaultKeysMngrAdoptKey(xmlSecKeysMngrPtr mngr, xmlSecKeyPtr key);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L816)

Adds a key to the keys manager.

Adds `key` to the keys manager `mngr` created with `xmlSecCryptoAppDefaultKeysMngrInit` function. 

**Parameters:**

- `mngr` — the pointer to keys manager.
- `key` — the pointer to key.


**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecCryptoAppDefaultKeysMngrVerifyKey`

```c
int xmlSecCryptoAppDefaultKeysMngrVerifyKey(xmlSecKeysMngrPtr mngr, xmlSecKeyPtr key, xmlSecKeyInfoCtxPtr keyInfoCtx);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L818)

Verifies a key using the keys manager.

Verifies `key` with the keys manager `mngr` created with `xmlSecCryptoAppDefaultKeysMngrInit` function:

- Checks that the key certificate is present
- Checks that key certificate is valid 

**Parameters:**

- `mngr` — the pointer to keys manager.
- `key` — the pointer to key.
- `keyInfoCtx` — the key info context for verification.


**Returns:** 1 if key is verified, 0 otherwise, or a negative value if an error occurs.

---

### `xmlSecCryptoAppDefaultKeysMngrLoad`

```c
int xmlSecCryptoAppDefaultKeysMngrLoad(xmlSecKeysMngrPtr mngr, const char *uri);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L821)

Loads a keys file into the keys manager.

Loads XML keys file from `uri` to the keys manager `mngr` created with `xmlSecCryptoAppDefaultKeysMngrInit` function. 

**Parameters:**

- `mngr` — the pointer to keys manager.
- `uri` — the uri.


**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecCryptoAppDefaultKeysMngrSave`

```c
int xmlSecCryptoAppDefaultKeysMngrSave(xmlSecKeysMngrPtr mngr, const char *filename, xmlSecKeyDataType type);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L823)

Saves keys from `mngr` to XML keys file.

**Parameters:**

- `mngr` — the pointer to keys manager.
- `filename` — the destination filename.
- `type` — the type of keys to save (public/private/symmetric).


**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecCryptoAppKeysMngrCertLoad`

```c
int xmlSecCryptoAppKeysMngrCertLoad(xmlSecKeysMngrPtr mngr, const char *filename, xmlSecKeyDataFormat format, xmlSecKeyDataType type);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L826)

Loads a certificate into the keys manager.

Reads cert from `filename` and adds to the list of trusted or known untrusted certs in `mngr`. 

**Parameters:**

- `mngr` — the keys manager.
- `filename` — the certificate file.
- `format` — the certificate file format.
- `type` — the flag that indicates if the certificate in `filename` is trusted or not.


**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecCryptoAppKeysMngrCertLoadMemory`

```c
int xmlSecCryptoAppKeysMngrCertLoadMemory(xmlSecKeysMngrPtr mngr, const xmlSecByte *data, xmlSecSize dataSize, xmlSecKeyDataFormat format, xmlSecKeyDataType type);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L830)

Loads a certificate from memory into the keys manager.

Reads cert from binary buffer `data` and adds to the list of trusted or known untrusted certs in `mngr`. 

**Parameters:**

- `mngr` — the keys manager.
- `data` — the certificate binary data.
- `dataSize` — the certificate binary data size.
- `format` — the certificate data format.
- `type` — the flag that indicates if the certificate is trusted or not.


**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecCryptoAppKeysMngrCrlLoad`

```c
int xmlSecCryptoAppKeysMngrCrlLoad(xmlSecKeysMngrPtr mngr, const char *filename, xmlSecKeyDataFormat format);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L835)

Loads CRLs from a file into the keys manager.

Reads crls from `filename` and adds to the list of crls in `mngr`. 

**Parameters:**

- `mngr` — the keys manager.
- `filename` — the CRL file.
- `format` — the CRL file format.


**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecCryptoAppKeysMngrCrlLoadMemory`

```c
int xmlSecCryptoAppKeysMngrCrlLoadMemory(xmlSecKeysMngrPtr mngr, const xmlSecByte *data, xmlSecSize dataSize, xmlSecKeyDataFormat format);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L838)

Loads CRLs from memory into the keys manager.

Reads CRLs from binary buffer `data` and adds to the list of crls in `mngr`. 

**Parameters:**

- `mngr` — the keys manager.
- `data` — the CRL binary data.
- `dataSize` — the CRL binary data size.
- `format` — the CRL data format.


**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecCryptoAppKeysMngrCrlLoadAndVerify`

```c
int xmlSecCryptoAppKeysMngrCrlLoadAndVerify(xmlSecKeysMngrPtr mngr, const char *filename, xmlSecKeyDataFormat format, xmlSecKeyInfoCtxPtr keyInfoCtx);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L842)

Loads and verifies a CRL into the keys manager.

Reads and verifies the CRL from `filename`. If verification is successful, the CRL is added to the keys manager `mngr`. 

**Parameters:**

- `mngr` — the keys manager.
- `filename` — the CRL file.
- `format` — the CRL file format.
- `keyInfoCtx` — the key info context for verification parameters.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecCryptoAppKeyLoadEx`

```c
xmlSecKeyPtr xmlSecCryptoAppKeyLoadEx(const char *filename, xmlSecKeyDataType type, xmlSecKeyDataFormat format, const char *pwd, void *pwdCallback, void *pwdCallbackCtx);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L846)

Reads a key from a file.

**Parameters:**

- `filename` — the key filename.
- `type` — the key type (public / private).
- `format` — the key file format.
- `pwd` — the key file password.
- `pwdCallback` — the key password callback.
- `pwdCallbackCtx` — the user context for password callback.


**Returns:** pointer to the key or NULL if an error occurs.

---

### `xmlSecCryptoAppKeyLoadMemory`

```c
xmlSecKeyPtr xmlSecCryptoAppKeyLoadMemory(const xmlSecByte *data, xmlSecSize dataSize, xmlSecKeyDataFormat format, const char *pwd, void *pwdCallback, void *pwdCallbackCtx);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L852)

Reads a key from the memory buffer.

**Parameters:**

- `data` — the binary key data.
- `dataSize` — the size of binary key.
- `format` — the key data format.
- `pwd` — the key password.
- `pwdCallback` — the key password callback.
- `pwdCallbackCtx` — the user context for password callback.


**Returns:** pointer to the key or NULL if an error occurs.

---

### `xmlSecCryptoAppPkcs12Load`

```c
xmlSecKeyPtr xmlSecCryptoAppPkcs12Load(const char *filename, const char *pwd, void *pwdCallback, void *pwdCallbackCtx);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L858)

Reads a key and certificates from a PKCS12 file.

Reads a key and all associated certificates from the PKCS12 file. For uniformity, call xmlSecCryptoAppKeyLoadEx instead of this function. Pass in format=xmlSecKeyDataFormatPkcs12. 

**Parameters:**

- `filename` — the PKCS12 key filename.
- `pwd` — the PKCS12 file password.
- `pwdCallback` — the password callback.
- `pwdCallbackCtx` — the user context for password callback.


**Returns:** pointer to the key or NULL if an error occurs.

---

### `xmlSecCryptoAppPkcs12LoadMemory`

```c
xmlSecKeyPtr xmlSecCryptoAppPkcs12LoadMemory(const xmlSecByte *data, xmlSecSize dataSize, const char *pwd, void *pwdCallback, void *pwdCallbackCtx);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L862)

Reads a key and certificates from PKCS12 memory buffer.

Reads a key and all associated certificates from the PKCS12 data in the memory buffer. For uniformity, call xmlSecCryptoAppKeyLoadMemory instead of this function. Pass in format=xmlSecKeyDataFormatPkcs12. 

**Parameters:**

- `data` — the PKCS12 binary data.
- `dataSize` — the PKCS12 binary data size.
- `pwd` — the PKCS12 password.
- `pwdCallback` — the password callback.
- `pwdCallbackCtx` — the user context for password callback.


**Returns:** pointer to the key or NULL if an error occurs.

---

### `xmlSecCryptoAppKeyCertLoad`

```c
int xmlSecCryptoAppKeyCertLoad(xmlSecKeyPtr key, const char *filename, xmlSecKeyDataFormat format);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L867)

Loads a certificate and adds it to a key.

Reads the certificate from `filename` and adds it to the key. 

**Parameters:**

- `key` — the pointer to key.
- `filename` — the certificate filename.
- `format` — the certificate file format.


**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecCryptoAppKeyCertLoadMemory`

```c
int xmlSecCryptoAppKeyCertLoadMemory(xmlSecKeyPtr key, const xmlSecByte *data, xmlSecSize dataSize, xmlSecKeyDataFormat format);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L870)

Loads a certificate from memory and adds it to a key.

Reads the certificate from memory buffer and adds it to the key. 

**Parameters:**

- `key` — the pointer to key.
- `data` — the certificate binary data.
- `dataSize` — the certificate binary data size.
- `format` — the certificate data format.


**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecCryptoAppGetDefaultPwdCallback`

```c
void * xmlSecCryptoAppGetDefaultPwdCallback(void);
```

*Source:* [include/xmlsec/app.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/app.h#L874)

Gets default password callback.

**Returns:** default password callback.

---
