# MsCng X.509 Support

**API Group:** `xmlsec_mscng_x509`

X.509 certificate handling for the MsCng back-end.

X509 certificates verification support functions for MSCng.

X509 certificates implementation for MSCng.

## Macros

### `xmlSecMSCngKeyDataX509Id`

*Defined as:* `xmlSecMSCngKeyDataX509GetKlass()`

*Source:* [include/xmlsec/mscng/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/x509.h#L27)

The MSCng X509 data klass.

---

### `xmlSecMSCngKeyDataRawX509CertId`

*Defined as:* `xmlSecMSCngKeyDataRawX509CertGetKlass()`

*Source:* [include/xmlsec/mscng/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/x509.h#L34)

The MSCng raw X509 certificate klass.

---

### `xmlSecMSCngX509StoreId`

*Defined as:* `xmlSecMSCngX509StoreGetKlass()`

*Source:* [include/xmlsec/mscng/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/x509.h#L41)

The MSCng X509 store klass.

---

## Functions

### `xmlSecMSCngKeyDataX509GetKlass`

```c
xmlSecKeyDataId xmlSecMSCngKeyDataX509GetKlass(void);
```

*Source:* [include/xmlsec/mscng/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/x509.h#L29)

The MSCng X509 key data klass.

**Returns:** the X509 data klass.

---

### `xmlSecMSCngKeyDataRawX509CertGetKlass`

```c
xmlSecKeyDataId xmlSecMSCngKeyDataRawX509CertGetKlass(void);
```

*Source:* [include/xmlsec/mscng/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/x509.h#L36)

The raw X509 certificates key data klass.

**Returns:** raw X509 certificates key data klass.

---

### `xmlSecMSCngX509StoreGetKlass`

```c
xmlSecKeyDataStoreId xmlSecMSCngX509StoreGetKlass(void);
```

*Source:* [include/xmlsec/mscng/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/x509.h#L43)

The MSCng X509 certificates key data store klass.

**Returns:** pointer to MSCng X509 certificates key data store klass.

---

### `xmlSecMSCngKeyDataX509GetKeyCert`

```c
PCCERT_CONTEXT xmlSecMSCngKeyDataX509GetKeyCert(xmlSecKeyDataPtr data);
```

*Source:* [include/xmlsec/mscng/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/x509.h#L45)

Gets the certificate from which the key was extracted.

**Parameters:**

- `data` — the pointer to X509 key data.


**Returns:** the key's certificate or NULL if key data was not used for key extraction.

---

### `xmlSecMSCngKeyDataX509AdoptKeyCert`

```c
int xmlSecMSCngKeyDataX509AdoptKeyCert(xmlSecKeyDataPtr data, PCCERT_CONTEXT cert);
```

*Source:* [include/xmlsec/mscng/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/x509.h#L46)

Adds certificate to the X509 key data and sets it as the key's certificate in `data`. On success, the `data` owns the cert.

**Parameters:**

- `data` — the pointer to key data.
- `cert` — the pointer to certificate.


**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecMSCngKeyDataX509AdoptCert`

```c
int xmlSecMSCngKeyDataX509AdoptCert(xmlSecKeyDataPtr data, PCCERT_CONTEXT cert);
```

*Source:* [include/xmlsec/mscng/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/x509.h#L48)

Adds a certificate to `data`.

Adds `cert` to `data` as a certificate. On success, `data` owns the `cert`. 

**Parameters:**

- `data` — the pointer to key data.
- `cert` — the pointer to the certificate.


**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecMSCngKeyDataX509AdoptCrl`

```c
int xmlSecMSCngKeyDataX509AdoptCrl(xmlSecKeyDataPtr data, PCCRL_CONTEXT crl);
```

*Source:* [include/xmlsec/mscng/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/x509.h#L50)

Adds CRL to the X509 key data.

**Parameters:**

- `data` — the pointer to X509 key data.
- `crl` — the pointer to MSCng X509 CRL.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecMSCngX509StoreAdoptCert`

```c
int xmlSecMSCngX509StoreAdoptCert(xmlSecKeyDataStorePtr store, PCCERT_CONTEXT cert, xmlSecKeyDataType type);
```

*Source:* [include/xmlsec/mscng/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/x509.h#L52)

Adds trusted or untrusted certificate to the store.

Adds trusted (root) or untrusted certificate to the store. 

**Parameters:**

- `store` — the pointer to the X509 key data store instance.
- `pCert` — the pointer to PCCERT_CONTEXT X509 certificate.
- `type` — the certificate type (trusted/untrusted).


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecMSCngX509StoreAdoptCrl`

```c
int xmlSecMSCngX509StoreAdoptCrl(xmlSecKeyDataStorePtr store, PCCRL_CONTEXT crl);
```

*Source:* [include/xmlsec/mscng/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/x509.h#L55)

Adds CRL to the store for revocation checking.

**Parameters:**

- `store` — the pointer to the X509 key data store instance.
- `crl` — the pointer to PCCRL_CONTEXT X509 CRL.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecMSCngX509StoreVerifyCrl`

```c
int xmlSecMSCngX509StoreVerifyCrl(xmlSecKeyDataStorePtr store, PCCRL_CONTEXT crl, xmlSecKeyInfoCtxPtr keyInfoCtx);
```

*Source:* [include/xmlsec/mscng/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/x509.h#L57)

Verifies `crl`.

**Parameters:**

- `store` — the pointer to the X509 key data store instance.
- `crl` — the CRL to verify.
- `keyInfoCtx` — the key info context for verification parameters.


- The CRL signature is valid (signed by a trusted issuer certificate)
- thisUpdate <= verification_time <= nextUpdate

**Returns:** 1 if verified, 0 if not verified, or a negative value if an error occurs.

---

### `xmlSecMSCngX509StoreAdoptKeyStore`

```c
int xmlSecMSCngX509StoreAdoptKeyStore(xmlSecKeyDataStorePtr store, HCERTSTORE keyStore);
```

*Source:* [include/xmlsec/mscng/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/x509.h#L60)

Adds `keyStore` to the list of key stores.

**Parameters:**

- `store` — the pointer to the X509 key data store instance.
- `keyStore` — the pointer to keys store.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecMSCngX509StoreAdoptTrustedStore`

```c
int xmlSecMSCngX509StoreAdoptTrustedStore(xmlSecKeyDataStorePtr store, HCERTSTORE trustedStore);
```

*Source:* [include/xmlsec/mscng/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/x509.h#L62)

Adds `trustedStore` to the trusted certs list.

Adds `trustedStore` to the list of trusted certs stores. 

**Parameters:**

- `store` — the pointer to the X509 key data store instance.
- `trustedStore` — the pointer to certs store.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecMSCngX509StoreAdoptUntrustedStore`

```c
int xmlSecMSCngX509StoreAdoptUntrustedStore(xmlSecKeyDataStorePtr store, HCERTSTORE untrustedStore);
```

*Source:* [include/xmlsec/mscng/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/x509.h#L64)

Adds `untrustedStore` to the untrusted certs list.

Adds `untrustedStore` to the list of untrusted certs stores. 

**Parameters:**

- `store` — the pointer to the X509 key data store instance.
- `untrustedStore` — the pointer to certs store.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecMSCngX509StoreVerify`

```c
PCCERT_CONTEXT xmlSecMSCngX509StoreVerify(xmlSecKeyDataStorePtr store, HCERTSTORE certs, xmlSecKeyInfoCtxPtr keyInfoCtx);
```

*Source:* [include/xmlsec/mscng/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/x509.h#L66)

Verifies `certs` list.

**Parameters:**

- `store` — the pointer to X509 certificate context store klass.
- `certs` — the untrusted certificates stack.
- `keyInfoCtx` — the pointer to <dsig:KeyInfo/> element processing context.


**Returns:** pointer to the first verified certificate from `certs`.

---

### `xmlSecMSCngX509StoreFindCert`

```c
PCCERT_CONTEXT xmlSecMSCngX509StoreFindCert(xmlSecKeyDataStorePtr store, xmlChar *subjectName, xmlChar *issuerName, xmlChar *issuerSerial, xmlChar *ski, xmlSecKeyInfoCtxPtr keyInfoCtx);
```

*Source:* [include/xmlsec/mscng/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/x509.h#L75)

Searches `store` for a certificate that matches given criteria.

**Parameters:**

- `store` — the pointer to the X509 key data store instance.
- `subjectName` — the desired certificate name.
- `issuerName` — the desired certificate issuer name.
- `issuerSerial` — the desired certificate issuer serial number.
- `ski` — the desired certificate SKI.
- `keyInfoCtx` — the pointer to <dsig:KeyInfo/> element processing context.


**Returns:** pointer to found certificate or NULL if certificate is not found or an error occurs.

---

### `xmlSecMSCngX509StoreFindCert_ex`

```c
PCCERT_CONTEXT xmlSecMSCngX509StoreFindCert_ex(xmlSecKeyDataStorePtr store, xmlChar *subjectName, xmlChar *issuerName, xmlChar *issuerSerial, xmlSecByte *ski, xmlSecSize skiSize, xmlSecKeyInfoCtxPtr keyInfoCtx);
```

*Source:* [include/xmlsec/mscng/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/x509.h#L81)

Searches `store` for a certificate that matches given criteria.

**Parameters:**

- `store` — the pointer to the X509 key data store instance.
- `subjectName` — the desired certificate name.
- `issuerName` — the desired certificate issuer name.
- `issuerSerial` — the desired certificate issuer serial number.
- `ski` — the desired certificate SKI.
- `skiSize` — the desired certificate SKI size.
- `keyInfoCtx` — the pointer to <dsig:KeyInfo/> element processing context.


**Returns:** pointer to found certificate or NULL if certificate is not found or an error occurs.

---

### `xmlSecMSCngX509FindCertBySubject`

```c
PCCERT_CONTEXT xmlSecMSCngX509FindCertBySubject(HCERTSTORE store, LPTSTR wcSubject, DWORD dwCertEncodingType);
```

*Source:* [include/xmlsec/mscng/x509.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/x509.h#L88)

Searches for a cert by `subject` in the store.

Searches for a cert with given `subject` in the `store` 

**Parameters:**

- `store` — the pointer to certs store
- `wcSubject` — the cert subject (Unicode)
- `dwCertEncodingType` — the cert encoding type


**Returns:** cert handle on success or NULL otherwise

---
