# MsCng Certificate Keys

**API Group:** `xmlsec_mscng_certkeys`

Certificate-based key handling for the MsCng back-end.

XDH (X25519) key support functions for Microsoft Cryptography API: Next Generation (CNG).

DSA key support functions for Microsoft Cryptography API: Next Generation (CNG).

DH key support functions for Microsoft Cryptography API: Next Generation (CNG).

Certificate keys support functions for Microsoft Cryptography API: Next Generation (CNG).

## Macros

### `xmlSecMSCngKeyDataGetPubKey`

*Defined as:* `xmlSecMSCngKeyDataGetPubkey`

*Source:* [include/xmlsec/mscng/certkeys.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/certkeys.h#L33)

Deprecated alias for xmlSecMSCngKeyDataGetPubkey.

---

### `xmlSecMSCngKeyDataGetPrivKey`

*Defined as:* `xmlSecMSCngKeyDataGetPrivkey`

*Source:* [include/xmlsec/mscng/certkeys.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/certkeys.h#L37)

Deprecated alias for xmlSecMSCngKeyDataGetPrivkey.

---

## Functions

### `xmlSecMSCngCertAdopt`

```c
xmlSecKeyDataPtr xmlSecMSCngCertAdopt(PCCERT_CONTEXT pCert, xmlSecKeyDataType type);
```

*Source:* [include/xmlsec/mscng/certkeys.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/certkeys.h#L25)

Creates key data value from the cert.

**Parameters:**

- `pCert` — the pointer to cert.
- `type` — the expected key type.
On success, the function takes ownership of the certificate context; the caller must not free it afterwards.

**Returns:** the newly created key data on success or NULL if an error occurs. The returned key data must be destroyed by the caller.

---

### `xmlSecMSCngKeyDataGetPubkey`

```c
BCRYPT_KEY_HANDLE xmlSecMSCngKeyDataGetPubkey(xmlSecKeyDataPtr data);
```

*Source:* [include/xmlsec/mscng/certkeys.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/certkeys.h#L27)

Native MSCng public key retrieval from xmlsec keydata. The returned key must not be destroyed by the caller.

**Parameters:**

- `data` — the key data to retrieve public key from.


**Returns:** key on success or 0 otherwise.

---

### `xmlSecMSCngKeyDataGetPrivkey`

```c
NCRYPT_KEY_HANDLE xmlSecMSCngKeyDataGetPrivkey(xmlSecKeyDataPtr data);
```

*Source:* [include/xmlsec/mscng/certkeys.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/certkeys.h#L28)

Gets the native MSCng private key from the key data.

**Parameters:**

- `data` — the key data to retrieve the private key from.


**Returns:** the private key on success or 0 otherwise. The returned key is owned by the key data; the caller must not destroy it. Note that DH and X25519 private keys are stored as a BCRYPT_KEY_HANDLE (not an NCRYPT_KEY_HANDLE) and are not accessible via this function; it returns 0 for such keys.

---
