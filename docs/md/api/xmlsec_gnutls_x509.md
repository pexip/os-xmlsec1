# GnuTLS X.509 Support

**API Group:** `xmlsec_gnutls_x509`

X.509 certificate handling for the GnuTLS back-end.

X509 certificates verification support functions for GnuTLS.

X509 certificates support functions for GnuTLS.

X509 certificates implementation for GnuTLS. X509 certificates implementation for GnuTLS.

## Macros

### `xmlSecGnuTLSKeyDataX509Id`

*Defined as:* `xmlSecGnuTLSKeyDataX509GetKlass()`

*Source:* [include/xmlsec/gnutls/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/gnutls/x509.h#L31)

The GnuTLS X509 data klass.

---

### `xmlSecGnuTLSKeyDataRawX509CertId`

*Defined as:* `xmlSecGnuTLSKeyDataRawX509CertGetKlass()`

*Source:* [include/xmlsec/gnutls/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/gnutls/x509.h#L62)

The GnuTLS raw X509 certificate klass.

---

### `xmlSecGnuTLSX509StoreId`

*Defined as:* `xmlSecGnuTLSX509StoreGetKlass()`

*Source:* [include/xmlsec/gnutls/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/gnutls/x509.h#L74)

The GnuTLS X509 store klass.

---

## Functions

### `xmlSecGnuTLSKeyDataX509GetKlass`

```c
xmlSecKeyDataId xmlSecGnuTLSKeyDataX509GetKlass(void);
```

*Source:* [include/xmlsec/gnutls/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/gnutls/x509.h#L33)

The GnuTLS X509 key data klass.

The GnuTLS X509 key data klass ([http://www.w3.org/TR/xmldsig-core/#sec-X509Data](http://www.w3.org/TR/xmldsig-core/#sec-X509Data)). 

**Returns:** the X509 data klass.

---

### `xmlSecGnuTLSKeyDataX509GetKeyCert`

```c
gnutls_x509_crt_t xmlSecGnuTLSKeyDataX509GetKeyCert(xmlSecKeyDataPtr data);
```

*Source:* [include/xmlsec/gnutls/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/gnutls/x509.h#L36)

Gets the certificate from which the key was extracted.

**Parameters:**

- `data` — the pointer to X509 key data.


**Returns:** a borrowed pointer to the key's certificate, or NULL if key data was not used for key extraction or an error occurs; the caller must NOT free it.

---

### `xmlSecGnuTLSKeyDataX509AdoptKeyCert`

```c
int xmlSecGnuTLSKeyDataX509AdoptKeyCert(xmlSecKeyDataPtr data, gnutls_x509_crt_t cert);
```

*Source:* [include/xmlsec/gnutls/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/gnutls/x509.h#L37)

Adds certificate to the X509 key data and sets it as the key's certificate in `data`.

On success, ownership of `cert` transfers to xmlsec; on failure the caller retains ownership. 

**Parameters:**

- `data` — the pointer to X509 key data.
- `cert` — the pointer to GnuTLS X509 certificate.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecGnuTLSKeyDataX509AdoptCert`

```c
int xmlSecGnuTLSKeyDataX509AdoptCert(xmlSecKeyDataPtr data, gnutls_x509_crt_t cert);
```

*Source:* [include/xmlsec/gnutls/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/gnutls/x509.h#L40)

Adds certificate to the X509 key data.

On success, ownership of `cert` transfers to xmlsec; on failure the caller retains ownership. 

**Parameters:**

- `data` — the pointer to X509 key data.
- `cert` — the pointer to GnuTLS X509 certificate.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecGnuTLSKeyDataX509GetCert`

```c
gnutls_x509_crt_t xmlSecGnuTLSKeyDataX509GetCert(xmlSecKeyDataPtr data, xmlSecSize pos);
```

*Source:* [include/xmlsec/gnutls/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/gnutls/x509.h#L42)

Gets a certificate from X509 key data.

**Parameters:**

- `data` — the pointer to X509 key data.
- `pos` — the desired certificate position.


**Returns:** a borrowed pointer to the certificate, or NULL if `pos` is larger than the number of certificates in `data` or an error occurs; the caller must NOT free it.

---

### `xmlSecGnuTLSKeyDataX509GetCertsSize`

```c
xmlSecSize xmlSecGnuTLSKeyDataX509GetCertsSize(xmlSecKeyDataPtr data);
```

*Source:* [include/xmlsec/gnutls/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/gnutls/x509.h#L44)

Gets the number of certificates in `data`.

**Parameters:**

- `data` — the pointer to X509 key data.


**Returns:** the number of certificates in `data`.

---

### `xmlSecGnuTLSKeyDataX509AdoptCrl`

```c
int xmlSecGnuTLSKeyDataX509AdoptCrl(xmlSecKeyDataPtr data, gnutls_x509_crl_t crl);
```

*Source:* [include/xmlsec/gnutls/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/gnutls/x509.h#L46)

Adds crl to the X509 key data.

**Parameters:**

- `data` — the pointer to X509 key data.
- `crl` — the pointer to GnuTLS X509 crl.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecGnuTLSKeyDataX509GetCrl`

```c
gnutls_x509_crl_t xmlSecGnuTLSKeyDataX509GetCrl(xmlSecKeyDataPtr data, xmlSecSize pos);
```

*Source:* [include/xmlsec/gnutls/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/gnutls/x509.h#L48)

Gets a crl from X509 key data.

**Parameters:**

- `data` — the pointer to X509 key data.
- `pos` — the desired crl position.


**Returns:** the pointer to crl or NULL if `pos` is larger than the number of crls in `data` or an error occurs.

---

### `xmlSecGnuTLSKeyDataX509GetCrlsSize`

```c
xmlSecSize xmlSecGnuTLSKeyDataX509GetCrlsSize(xmlSecKeyDataPtr data);
```

*Source:* [include/xmlsec/gnutls/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/gnutls/x509.h#L50)

Gets the number of crls in `data`.

**Parameters:**

- `data` — the pointer to X509 key data.


**Returns:** the number of crls in `data`.

---

### `xmlSecGnuTLSX509CertGetKey`

```c
xmlSecKeyDataPtr xmlSecGnuTLSX509CertGetKey(gnutls_x509_crt_t cert);
```

*Source:* [include/xmlsec/gnutls/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/gnutls/x509.h#L52)

Extracts public key from the `cert`.

**Parameters:**

- `cert` — the certificate.


**Returns:** a new key data that the caller owns and must destroy with `xmlSecKeyDataDestroy()`, or NULL if an error occurs.

---

### `xmlSecGnuTLSKeyDataRawX509CertGetKlass`

```c
xmlSecKeyDataId xmlSecGnuTLSKeyDataRawX509CertGetKlass(void);
```

*Source:* [include/xmlsec/gnutls/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/gnutls/x509.h#L64)

The raw X509 certificates key data klass.

**Returns:** raw X509 certificates key data klass.

---

### `xmlSecGnuTLSX509StoreGetKlass`

```c
xmlSecKeyDataStoreId xmlSecGnuTLSX509StoreGetKlass(void);
```

*Source:* [include/xmlsec/gnutls/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/gnutls/x509.h#L76)

The GnuTLS X509 certificates key data store klass.

**Returns:** pointer to GnuTLS X509 certificates key data store klass.

---

### `xmlSecGnuTLSX509StoreVerify`

```c
gnutls_x509_crt_t xmlSecGnuTLSX509StoreVerify(xmlSecKeyDataStorePtr store, xmlSecPtrListPtr certs, xmlSecPtrListPtr crls, const xmlSecKeyInfoCtx *keyInfoCtx);
```

*Source:* [include/xmlsec/gnutls/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/gnutls/x509.h#L78)

Verifies `certs` list.

Unlike the OpenSSL back-end equivalent, `crls` must not be NULL: verification is always performed against the given CRLs, and a NULL `crls` results in an immediate failure (NULL return). 

**Parameters:**

- `store` — the pointer to X509 key data store klass.
- `certs` — the untrusted certificates.
- `crls` — the CRLs (must not be NULL).
- `keyInfoCtx` — the pointer to <dsig:KeyInfo/> element processing context.


**Returns:** pointer to the first verified certificate from `certs`, or NULL if verification fails.

---

### `xmlSecGnuTLSX509StoreAdoptCert`

```c
int xmlSecGnuTLSX509StoreAdoptCert(xmlSecKeyDataStorePtr store, gnutls_x509_crt_t cert, xmlSecKeyDataType type);
```

*Source:* [include/xmlsec/gnutls/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/gnutls/x509.h#L82)

Adds cert to the trusted or untrusted store.

Adds trusted (root) or untrusted certificate to the store. 

**Parameters:**

- `store` — the pointer to X509 key data store klass.
- `cert` — the pointer to GnuTLS X509 certificate.
- `type` — the certificate type (trusted/untrusted).


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecGnuTLSX509StoreVerifyCrl`

```c
int xmlSecGnuTLSX509StoreVerifyCrl(xmlSecKeyDataStorePtr store, gnutls_x509_crl_t crl, xmlSecKeyInfoCtxPtr keyInfoCtx);
```

*Source:* [include/xmlsec/gnutls/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/gnutls/x509.h#L85)

Verifies `crl` by checking its time validity (thisUpdate/nextUpdate) first, then the CRL signature.

**Parameters:**

- `store` — the pointer to X509 key data store klass.
- `crl` — the CRL to verify.
- `keyInfoCtx` — the key info context for verification parameters.


**Returns:** 1 if verified, 0 if not verified, or a negative value on error.

---

### `xmlSecGnuTLSX509StoreAdoptCrl`

```c
int xmlSecGnuTLSX509StoreAdoptCrl(xmlSecKeyDataStorePtr store, gnutls_x509_crl_t crl);
```

*Source:* [include/xmlsec/gnutls/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/gnutls/x509.h#L88)

Adds CRL to the store.

**Parameters:**

- `store` — the pointer to X509 key data store klass.
- `crl` — the pointer to GnuTLS X509 CRL.


**Returns:** 0 on success or a negative value if an error occurs.

---
