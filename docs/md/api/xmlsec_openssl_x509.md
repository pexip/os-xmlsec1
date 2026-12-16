# OpenSSL X.509 Support

**API Group:** `xmlsec_openssl_x509`

X.509 certificate handling for the OpenSSL back-end.

X509 certificates verification support functions for OpenSSL.

X509 certificates implementation for OpenSSL.

X509 key data implementation.

## Macros

### `XMLSEC_STACK_OF_X509`

*Defined as:* `STACK_OF(X509)`

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L27)

Stack of X509 certificates. DEPRECATED. Use STACK_OF(X509) directly.

---

### `XMLSEC_STACK_OF_X509_CRL`

*Defined as:* `STACK_OF(X509_CRL)`

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L33)

Stack of X509 CRLs. DEPRECATED. Use STACK_OF(X509_CRL) directly.

---

### `xmlSecOpenSSLKeyDataX509Id`

*Defined as:* `xmlSecOpenSSLKeyDataX509GetKlass()`

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L38)

The OpenSSL X509 data klass.

---

### `xmlSecOpenSSLKeyDataRawX509CertId`

*Defined as:* `xmlSecOpenSSLKeyDataRawX509CertGetKlass()`

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L64)

The OpenSSL raw X509 certificate klass.

---

### `xmlSecOpenSSLX509StoreId`

*Defined as:* `xmlSecOpenSSLX509StoreGetKlass()`

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L71)

The OpenSSL X509 store klass.

---

## Functions

### `xmlSecOpenSSLKeyDataX509GetKlass`

```c
xmlSecKeyDataId xmlSecOpenSSLKeyDataX509GetKlass(void);
```

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L40)

The OpenSSL X509 key data klass.

The OpenSSL X509 key data klass ([http://www.w3.org/TR/xmldsig-core/#sec-X509Data](http://www.w3.org/TR/xmldsig-core/#sec-X509Data)). 

**Returns:** the X509 data klass.

---

### `xmlSecOpenSSLKeyDataX509GetKeyCert`

```c
X509 * xmlSecOpenSSLKeyDataX509GetKeyCert(xmlSecKeyDataPtr data);
```

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L42)

Gets the certificate from which the key was extracted.

**Parameters:**

- `data` — the pointer to X509 key data.


**Returns:** a borrowed pointer to the key's certificate, or NULL if key data was not used for key extraction or an error occurs; the caller must NOT free it.

---

### `xmlSecOpenSSLKeyDataX509AdoptKeyCert`

```c
int xmlSecOpenSSLKeyDataX509AdoptKeyCert(xmlSecKeyDataPtr data, X509 *cert);
```

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L43)

Adds certificate to the X509 key data and sets it as the key's certificate.

On success, ownership of `cert` transfers to xmlsec; on failure the caller retains ownership. This function DOES NOT check if the key matches the key cert (use `xmlSecOpenSSLAppKeyCertLoadBIO` that performs this check). 

**Parameters:**

- `data` — the pointer to X509 key data.
- `cert` — the pointer to OpenSSL X509 certificate.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecOpenSSLKeyDataX509AdoptCert`

```c
int xmlSecOpenSSLKeyDataX509AdoptCert(xmlSecKeyDataPtr data, X509 *cert);
```

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L46)

Adds certificate to the X509 key data.

On success, ownership of `cert` transfers to xmlsec; on failure the caller retains ownership. 

**Parameters:**

- `data` — the pointer to X509 key data.
- `cert` — the pointer to OpenSSL X509 certificate.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecOpenSSLKeyDataX509GetCert`

```c
X509 * xmlSecOpenSSLKeyDataX509GetCert(xmlSecKeyDataPtr data, xmlSecSize pos);
```

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L48)

Gets a certificate from X509 key data.

**Parameters:**

- `data` — the pointer to X509 key data.
- `pos` — the desired certificate position.


**Returns:** a borrowed pointer to the certificate, or NULL if `pos` is larger than the number of certificates in `data` or an error occurs; the caller must NOT free it.

---

### `xmlSecOpenSSLKeyDataX509GetCertsSize`

```c
xmlSecSize xmlSecOpenSSLKeyDataX509GetCertsSize(xmlSecKeyDataPtr data);
```

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L50)

Gets the number of certificates in `data`.

**Parameters:**

- `data` — the pointer to X509 key data.


**Returns:** the number of certificates in `data`.

---

### `xmlSecOpenSSLKeyDataX509AdoptCrl`

```c
int xmlSecOpenSSLKeyDataX509AdoptCrl(xmlSecKeyDataPtr data, X509_CRL *crl);
```

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L52)

Adds CRL to the X509 key data.

On success, ownership of `crl` transfers to xmlsec; on failure the caller retains ownership. 

**Parameters:**

- `data` — the pointer to X509 key data.
- `crl` — the pointer to OpenSSL X509 CRL.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecOpenSSLKeyDataX509GetCrl`

```c
X509_CRL * xmlSecOpenSSLKeyDataX509GetCrl(xmlSecKeyDataPtr data, xmlSecSize pos);
```

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L54)

Gets a CRL from X509 key data.

**Parameters:**

- `data` — the pointer to X509 key data.
- `pos` — the desired CRL position.


**Returns:** a borrowed pointer to the CRL, or NULL if `pos` is larger than the number of CRLs in `data` or an error occurs; the caller must NOT free it.

---

### `xmlSecOpenSSLKeyDataX509GetCrlsSize`

```c
xmlSecSize xmlSecOpenSSLKeyDataX509GetCrlsSize(xmlSecKeyDataPtr data);
```

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L56)

Gets the number of CRLs in `data`.

**Parameters:**

- `data` — the pointer to X509 key data.


**Returns:** the number of CRLs in `data`.

---

### `xmlSecOpenSSLX509CertGetKey`

```c
xmlSecKeyDataPtr xmlSecOpenSSLX509CertGetKey(X509 *cert);
```

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L58)

Extracts public key from the `cert`.

**Parameters:**

- `cert` — the certificate.


**Returns:** a new key data that the caller owns and must destroy with `xmlSecKeyDataDestroy()`, or NULL if an error occurs.

---

### `xmlSecOpenSSLKeyDataRawX509CertGetKlass`

```c
xmlSecKeyDataId xmlSecOpenSSLKeyDataRawX509CertGetKlass(void);
```

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L66)

The raw X509 certificates key data klass.

**Returns:** raw X509 certificates key data klass.

---

### `xmlSecOpenSSLX509StoreGetKlass`

```c
xmlSecKeyDataStoreId xmlSecOpenSSLX509StoreGetKlass(void);
```

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L73)

The OpenSSL X509 certificates store klass.

The OpenSSL X509 certificates key data store klass. 

**Returns:** pointer to OpenSSL X509 certificates key data store klass.

---

### `xmlSecOpenSSLX509StoreVerify`

```c
X509 * xmlSecOpenSSLX509StoreVerify(xmlSecKeyDataStorePtr store, STACK_OF(X509) *certs, STACK_OF(X509_CRL) *crls, xmlSecKeyInfoCtxPtr keyInfoCtx);
```

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L75)

Verifies the given certificates list against the store.

**Parameters:**

- `store` — the pointer to the X509 key data store.
- `certs` — the untrusted certificates stack.
- `crls` — the CRLs stack.
- `keyInfoCtx` — the pointer to the <dsig:KeyInfo/> element processing context.


**Returns:** a borrowed pointer to the first verified certificate, or NULL if an error occurs; the caller must NOT free it.

---

### `xmlSecOpenSSLX509StoreVerifyKey`

```c
int xmlSecOpenSSLX509StoreVerifyKey(xmlSecKeyDataStorePtr store, xmlSecKeyPtr key, xmlSecKeyInfoCtxPtr keyInfoCtx);
```

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L79)

Verifies `key` against the X509 store.

**Parameters:**

- `store` — the pointer to the X509 key data store.
- `key` — the pointer to the key.
- `keyInfoCtx` — the pointer to the <dsig:KeyInfo/> element processing context.
The function:

- Checks that the key certificate is present
- Checks that the key certificate is valid

**Returns:** 1 if the key is verified, 0 otherwise, or a negative value if an error occurs.

---

### `xmlSecOpenSSLX509StoreVerifyCrl`

```c
int xmlSecOpenSSLX509StoreVerifyCrl(xmlSecKeyDataStorePtr store, X509_CRL *crl, xmlSecKeyInfoCtxPtr keyInfoCtx);
```

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L82)

Verifies `crl` by checking:

**Parameters:**

- `store` — the pointer to X509 key data store klass.
- `crl` — the CRL to verify.
- `keyInfoCtx` — the key info context for verification parameters.


1. Signature is valid (signed by issuer cert in store)
2. thisUpdate <= verification_time <= nextUpdate

**Returns:** 1 if verified, 0 if not verified, or a negative value on error.

---

### `xmlSecOpenSSLX509StoreAdoptCert`

```c
int xmlSecOpenSSLX509StoreAdoptCert(xmlSecKeyDataStorePtr store, X509 *cert, xmlSecKeyDataType type);
```

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L85)

Adds cert to the trusted or untrusted store.

On success, ownership of `cert` transfers to the store; on failure the caller retains ownership. 

**Parameters:**

- `store` — the pointer to X509 key data store klass.
- `cert` — the pointer to OpenSSL X509 certificate.
- `type` — the certificate type (trusted/untrusted).


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecOpenSSLX509StoreAdoptCrl`

```c
int xmlSecOpenSSLX509StoreAdoptCrl(xmlSecKeyDataStorePtr store, X509_CRL *crl);
```

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L88)

Adds X509 CRL to the store.

On success, ownership of `crl` transfers to the store; on failure the caller retains ownership. 

**Parameters:**

- `store` — the pointer to X509 key data store klass.
- `crl` — the pointer to OpenSSL X509_CRL.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecOpenSSLX509StoreAddCertsPath`

```c
int xmlSecOpenSSLX509StoreAddCertsPath(xmlSecKeyDataStorePtr store, const char *path);
```

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L90)

Adds all certs in the `path` to the list of trusted certs.

**Parameters:**

- `store` — the pointer to OpenSSL x509 store.
- `path` — the path to the certs dir.
in `store`.

**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecOpenSSLX509StoreAddCertsFile`

```c
int xmlSecOpenSSLX509StoreAddCertsFile(xmlSecKeyDataStorePtr store, const char *filename);
```

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L92)

Adds all certs in the file to the list of trusted certs.

**Parameters:**

- `store` — the pointer to OpenSSL x509 store.
- `filename` — the certs file.
in `store`. It is possible for the file to contain multiple certs.

**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecOpenSSLX509StoreFindCert`

```c
X509 * xmlSecOpenSSLX509StoreFindCert(xmlSecKeyDataStorePtr store, xmlChar *subjectName, xmlChar *issuerName, xmlChar *issuerSerial, xmlChar *ski, xmlSecKeyInfoCtxPtr keyInfoCtx);
```

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L100)

Deprecated. Searches `store` for a certificate that matches given criteria.

**Parameters:**

- `store` — the pointer to X509 key data store klass.
- `subjectName` — the desired certificate name.
- `issuerName` — the desired certificate issuer name.
- `issuerSerial` — the desired certificate issuer serial number.
- `ski` — the desired certificate SKI.
- `keyInfoCtx` — the pointer to <dsig:KeyInfo/> element processing context.


**Returns:** a borrowed pointer to the found certificate, or NULL if certificate is not found or an error occurs; the caller must NOT free it.

---

### `xmlSecOpenSSLX509StoreFindCert_ex`

```c
X509 * xmlSecOpenSSLX509StoreFindCert_ex(xmlSecKeyDataStorePtr store, xmlChar *subjectName, xmlChar *issuerName, xmlChar *issuerSerial, xmlSecByte *ski, xmlSecSize skiSize, xmlSecKeyInfoCtxPtr keyInfoCtx);
```

*Source:* [include/xmlsec/openssl/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/x509.h#L106)

Deprecated. Searches `store` for a certificate that matches given criteria.

**Parameters:**

- `store` — the pointer to X509 key data store klass.
- `subjectName` — the desired certificate name.
- `issuerName` — the desired certificate issuer name.
- `issuerSerial` — the desired certificate issuer serial number.
- `ski` — the desired certificate SKI.
- `skiSize` — the desired certificate SKI size.
- `keyInfoCtx` — the pointer to <dsig:KeyInfo/> element processing context.


**Returns:** a borrowed pointer to the found certificate, or NULL if certificate is not found or an error occurs; the caller must NOT free it.

---
