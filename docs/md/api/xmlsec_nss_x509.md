# NSS X.509 Support

**API Group:** `xmlsec_nss_x509`

X.509 certificate handling for the NSS back-end.

X509 certificates verification support functions for NSS.

X509 certificates implementation for NSS. X509 certificates implementation for NSS.

## Macros

### `xmlSecNssKeyDataX509Id`

*Defined as:* `xmlSecNssKeyDataX509GetKlass()`

*Source:* [include/xmlsec/nss/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/x509.h#L28)

The NSS X509 data klass.

---

### `xmlSecNssKeyDataRawX509CertId`

*Defined as:* `xmlSecNssKeyDataRawX509CertGetKlass()`

*Source:* [include/xmlsec/nss/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/x509.h#L53)

The NSS raw X509 certificate klass.

---

### `xmlSecNssX509StoreId`

*Defined as:* `xmlSecNssX509StoreGetKlass()`

*Source:* [include/xmlsec/nss/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/x509.h#L60)

The NSS X509 store klass.

---

## Functions

### `xmlSecNssKeyDataX509GetKlass`

```c
xmlSecKeyDataId xmlSecNssKeyDataX509GetKlass(void);
```

*Source:* [include/xmlsec/nss/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/x509.h#L30)

The NSS X509 key data klass.

The NSS X509 key data klass ([http://www.w3.org/TR/xmldsig-core/#sec-X509Data](http://www.w3.org/TR/xmldsig-core/#sec-X509Data)). 

**Returns:** the X509 data klass.

---

### `xmlSecNssKeyDataX509GetKeyCert`

```c
CERTCertificate * xmlSecNssKeyDataX509GetKeyCert(xmlSecKeyDataPtr data);
```

*Source:* [include/xmlsec/nss/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/x509.h#L32)

Gets the certificate from which the key was extracted.

**Parameters:**

- `data` — the pointer to X509 key data.


**Returns:** the key's certificate or NULL if key data was not used for key extraction or an error occurs.

---

### `xmlSecNssKeyDataX509AdoptKeyCert`

```c
int xmlSecNssKeyDataX509AdoptKeyCert(xmlSecKeyDataPtr data, CERTCertificate *cert);
```

*Source:* [include/xmlsec/nss/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/x509.h#L33)

Adds certificate to the X509 key data and sets it as the key's certificate in `data`.

**Parameters:**

- `data` — the pointer to X509 key data.
- `cert` — the pointer to NSS X509 certificate.
On success, the `data` owns the cert.

**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecNssKeyDataX509AdoptCert`

```c
int xmlSecNssKeyDataX509AdoptCert(xmlSecKeyDataPtr data, CERTCertificate *cert);
```

*Source:* [include/xmlsec/nss/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/x509.h#L36)

Adds certificate to the X509 key data.

**Parameters:**

- `data` — the pointer to X509 key data.
- `cert` — the pointer to NSS X509 certificate.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecNssKeyDataX509GetCert`

```c
CERTCertificate * xmlSecNssKeyDataX509GetCert(xmlSecKeyDataPtr data, xmlSecSize pos);
```

*Source:* [include/xmlsec/nss/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/x509.h#L38)

Gets a certificate from X509 key data.

**Parameters:**

- `data` — the pointer to X509 key data.
- `pos` — the desired certificate position.


**Returns:** the pointer to certificate or NULL if `pos` is larger than the number of certificates in `data` or an error occurs.

---

### `xmlSecNssKeyDataX509GetCertsSize`

```c
xmlSecSize xmlSecNssKeyDataX509GetCertsSize(xmlSecKeyDataPtr data);
```

*Source:* [include/xmlsec/nss/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/x509.h#L40)

Gets the number of certificates in `data`.

**Parameters:**

- `data` — the pointer to X509 key data.


**Returns:** the number of certificates in `data`.

---

### `xmlSecNssKeyDataX509AdoptCrl`

```c
int xmlSecNssKeyDataX509AdoptCrl(xmlSecKeyDataPtr data, CERTSignedCrl *crl);
```

*Source:* [include/xmlsec/nss/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/x509.h#L42)

Adds CRL to the X509 key data.

**Parameters:**

- `data` — the pointer to X509 key data.
- `crl` — the pointer to NSS X509 CRL.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecNssKeyDataX509GetCrl`

```c
CERTSignedCrl * xmlSecNssKeyDataX509GetCrl(xmlSecKeyDataPtr data, xmlSecSize pos);
```

*Source:* [include/xmlsec/nss/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/x509.h#L44)

Gets a CRL from X509 key data.

**Parameters:**

- `data` — the pointer to X509 key data.
- `pos` — the desired CRL position.


**Returns:** the pointer to CRL or NULL if `pos` is larger than the number of CRLs in `data` or an error occurs.

---

### `xmlSecNssKeyDataX509GetCrlsSize`

```c
xmlSecSize xmlSecNssKeyDataX509GetCrlsSize(xmlSecKeyDataPtr data);
```

*Source:* [include/xmlsec/nss/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/x509.h#L46)

Gets the number of CRLs in `data`.

**Parameters:**

- `data` — the pointer to X509 key data.


**Returns:** the number of CRLs in `data`.

---

### `xmlSecNssX509CertGetKey`

```c
xmlSecKeyDataPtr xmlSecNssX509CertGetKey(CERTCertificate *cert);
```

*Source:* [include/xmlsec/nss/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/x509.h#L47)

Extracts public key from the `cert`.

**Parameters:**

- `cert` — the certificate.


**Returns:** public key value or NULL if an error occurs.

---

### `xmlSecNssKeyDataRawX509CertGetKlass`

```c
xmlSecKeyDataId xmlSecNssKeyDataRawX509CertGetKlass(void);
```

*Source:* [include/xmlsec/nss/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/x509.h#L55)

The raw X509 certificates key data klass.

**Returns:** raw X509 certificates key data klass.

---

### `xmlSecNssX509StoreGetKlass`

```c
xmlSecKeyDataStoreId xmlSecNssX509StoreGetKlass(void);
```

*Source:* [include/xmlsec/nss/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/x509.h#L62)

The NSS X509 certificates key data store klass.

**Returns:** pointer to NSS X509 certificates key data store klass.

---

### `xmlSecNssX509StoreAdoptCert`

```c
int xmlSecNssX509StoreAdoptCert(xmlSecKeyDataStorePtr store, CERTCertificate *cert, xmlSecKeyDataType type);
```

*Source:* [include/xmlsec/nss/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/x509.h#L65)

Adds cert to the trusted or untrusted store.

Adds trusted (root) or untrusted certificate to the store. 

**Parameters:**

- `store` — the pointer to X509 key data store.
- `cert` — the pointer to NSS X509 certificate.
- `type` — the certificate type (trusted/untrusted).


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecNssX509StoreAdoptCrl`

```c
int xmlSecNssX509StoreAdoptCrl(xmlSecKeyDataStorePtr store, CERTSignedCrl *crl);
```

*Source:* [include/xmlsec/nss/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/x509.h#L68)

Adds CRL to the store.

The store's revocation checking (xmlSecNssX509StoreVerify) only validates the CRL time range, not its signature. CRLs added here are assumed to have been verified beforehand; use xmlSecNssX509StoreVerifyCrl() to verify a CRL's signature and validity period before adopting it, otherwise a forged CRL could influence revocation decisions. 

**Parameters:**

- `store` — the pointer to X509 key data store.
- `crl` — the pointer to NSS X509 CRL.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecNssX509StoreVerify`

```c
CERTCertificate * xmlSecNssX509StoreVerify(xmlSecKeyDataStorePtr store, CERTCertList *certs, xmlSecKeyInfoCtxPtr keyInfoCtx);
```

*Source:* [include/xmlsec/nss/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/x509.h#L77)

Deprecated. Verifies `certs` list.

**Parameters:**

- `store` — the pointer to X509 key data store.
- `certs` — the untrusted certificates stack.
- `keyInfoCtx` — the pointer to <dsig:KeyInfo/> element processing context.


**Returns:** pointer to the first verified certificate from `certs`.

---

### `xmlSecNssX509StoreFindCert`

```c
CERTCertificate * xmlSecNssX509StoreFindCert(xmlSecKeyDataStorePtr store, xmlChar *subjectName, xmlChar *issuerName, xmlChar *issuerSerial, xmlChar *ski, xmlSecKeyInfoCtxPtr keyInfoCtx);
```

*Source:* [include/xmlsec/nss/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/x509.h#L80)

Searches `store` for a certificate that matches given criteria.

**Parameters:**

- `store` — the pointer to X509 key data store.
- `subjectName` — the desired certificate name.
- `issuerName` — the desired certificate issuer name.
- `issuerSerial` — the desired certificate issuer serial number.
- `ski` — the desired certificate SKI.
- `keyInfoCtx` — the pointer to <dsig:KeyInfo/> element processing context.


**Returns:** pointer to found certificate or NULL if certificate is not found or an error occurs.

---

### `xmlSecNssX509StoreFindCert_ex`

```c
CERTCertificate * xmlSecNssX509StoreFindCert_ex(xmlSecKeyDataStorePtr store, xmlChar *subjectName, xmlChar *issuerName, xmlChar *issuerSerial, xmlSecByte *ski, xmlSecSize skiSize, xmlSecKeyInfoCtxPtr keyInfoCtx);
```

*Source:* [include/xmlsec/nss/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/x509.h#L86)

Deprecated. Searches `store` for a certificate that matches given criteria.

**Parameters:**

- `store` — the pointer to X509 key data store.
- `subjectName` — the desired certificate name.
- `issuerName` — the desired certificate issuer name.
- `issuerSerial` — the desired certificate issuer serial number.
- `ski` — the desired certificate SKI.
- `skiSize` — the desired certificate SKI size.
- `keyInfoCtx` — the pointer to <dsig:KeyInfo/> element processing context.


**Returns:** pointer to found certificate or NULL if certificate is not found or an error occurs.

---
