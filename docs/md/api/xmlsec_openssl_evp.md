# OpenSSL EVP Helpers

**API Group:** `xmlsec_openssl_evp`

Key and key data helpers using the OpenSSL EVP interface.

## Functions

### `xmlSecOpenSSLKeyGetEvp`

```c
EVP_PKEY * xmlSecOpenSSLKeyGetEvp(xmlSecKeyPtr key);
```

*Source:* [include/xmlsec/openssl/evp.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/evp.h#L27)

Gets the EVP_PKEY from the key.

Returns NULL if the key has no value or the value is not an OpenSSL EVP key data object. 

**Parameters:**

- `key` — the pointer to OpenSSL EVP key.


**Returns:** a borrowed pointer to EVP_PKEY, or NULL if an error occurs; the caller must NOT free it.

---

### `xmlSecOpenSSLEvpKeyDataAdoptEvp`

```c
int xmlSecOpenSSLEvpKeyDataAdoptEvp(xmlSecKeyDataPtr data, EVP_PKEY *pKey);
```

*Source:* [include/xmlsec/openssl/evp.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/evp.h#L29)

Sets the value of key data.

On success, ownership of `pKey` transfers to xmlsec; on failure the caller retains ownership. 

**Parameters:**

- `data` — the pointer to OpenSSL EVP key data.
- `pKey` — the pointer to EVP key.


**Returns:** 0 on success or a negative value otherwise.

---

### `xmlSecOpenSSLEvpKeyDataGetEvp`

```c
EVP_PKEY * xmlSecOpenSSLEvpKeyDataGetEvp(xmlSecKeyDataPtr data);
```

*Source:* [include/xmlsec/openssl/evp.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/evp.h#L31)

Gets the EVP_PKEY from the key data.

Returns NULL if the key data is not an OpenSSL EVP key data object. 

**Parameters:**

- `data` — the pointer to OpenSSL EVP data.


**Returns:** a borrowed pointer to EVP_PKEY, or NULL if an error occurs; the caller must NOT free it.

---

### `xmlSecOpenSSLEvpKeyDup`

```c
EVP_PKEY * xmlSecOpenSSLEvpKeyDup(EVP_PKEY *pKey);
```

*Source:* [include/xmlsec/openssl/evp.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/evp.h#L38)

Increments the reference count of `pKey`.

**Parameters:**

- `pKey` — the pointer to EVP_PKEY.


**Returns:** the same EVP_PKEY with its reference count incremented, or NULL if an error occurs.

---

### `xmlSecOpenSSLEvpKeyAdopt`

```c
xmlSecKeyDataPtr xmlSecOpenSSLEvpKeyAdopt(EVP_PKEY *pKey);
```

*Source:* [include/xmlsec/openssl/evp.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/openssl/evp.h#L39)

Creates xmlsec key data object from OpenSSL key object.

On success, ownership of `pKey` transfers to the returned key data; on failure the caller retains ownership. 

**Parameters:**

- `pKey` — the pointer to EVP_PKEY.


**Returns:** pointer to the newly created xmlsec key data or NULL if an error occurs.

---
