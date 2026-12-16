# MSCrypto Keys Store

**API Group:** `xmlsec_mscrypto_keysstore`

MSCrypto-specific key store implementation.

Keys store implementation for Microsoft Crypto API. MSCrypto keys store that uses Simple Keys Store under the hood. Uses the MS Certificate store as a backing store for finding keys, but the MS Certificate store is not written to by the keys store. So, if store->findkey is done and the key is not found in the simple keys store, the MS Certificate store is looked up. Thus, the MS Certificate store can be used to pre-load keys and becomes an alternate source of keys for xmlsec.

## Macros

### `xmlSecMSCryptoKeysStoreId`

*Defined as:* `xmlSecMSCryptoKeysStoreGetKlass()`

*Source:* [include/xmlsec/mscrypto/keysstore.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscrypto/keysstore.h#L27)

An MSCrypto keys store klass id.

---

## Functions

### `xmlSecMSCryptoKeysStoreGetKlass`

```c
xmlSecKeyStoreId xmlSecMSCryptoKeysStoreGetKlass(void);
```

*Source:* [include/xmlsec/mscrypto/keysstore.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscrypto/keysstore.h#L29)

The MSCrypto list based keys store klass.

**Returns:** MSCrypto list based keys store klass.

---

### `xmlSecMSCryptoKeysStoreAdoptKey`

```c
int xmlSecMSCryptoKeysStoreAdoptKey(xmlSecKeyStorePtr store, xmlSecKeyPtr key);
```

*Source:* [include/xmlsec/mscrypto/keysstore.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscrypto/keysstore.h#L30)

Adds `key` to the `store`.

**Parameters:**

- `store` — the pointer to MSCrypto keys store.
- `key` — the pointer to key.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecMSCryptoKeysStoreLoad`

```c
int xmlSecMSCryptoKeysStoreLoad(xmlSecKeyStorePtr store, const char *uri, xmlSecKeysMngrPtr keysMngr);
```

*Source:* [include/xmlsec/mscrypto/keysstore.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscrypto/keysstore.h#L32)

Reads keys from an XML file.

**Parameters:**

- `store` — the pointer to MSCrypto keys store.
- `uri` — the filename.
- `keysMngr` — the pointer to associated keys manager.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecMSCryptoKeysStoreSave`

```c
int xmlSecMSCryptoKeysStoreSave(xmlSecKeyStorePtr store, const char *filename, xmlSecKeyDataType type);
```

*Source:* [include/xmlsec/mscrypto/keysstore.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscrypto/keysstore.h#L35)

Writes keys from `store` to an XML file.

**Parameters:**

- `store` — the pointer to MSCrypto keys store.
- `filename` — the filename.
- `type` — the saved keys type (public, private, ...).


**Returns:** 0 on success or a negative value if an error occurs.

---
