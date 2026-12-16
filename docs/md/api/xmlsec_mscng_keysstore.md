# MSCng Keys Store

**API Group:** `xmlsec_mscng_keysstore`

MSCng-specific key store implementation.

Keys store implementation for Microsoft Cryptography API: Next Generation (CNG).

## Macros

### `xmlSecMSCngKeysStoreId`

*Defined as:* `xmlSecMSCngKeysStoreGetKlass()`

*Source:* [include/xmlsec/mscng/keysstore.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/keysstore.h#L22)

An MSCng keys store klass id.

---

## Functions

### `xmlSecMSCngKeysStoreGetKlass`

```c
xmlSecKeyStoreId xmlSecMSCngKeysStoreGetKlass(void);
```

*Source:* [include/xmlsec/mscng/keysstore.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/keysstore.h#L24)

The MSCng keys store klass.

**Returns:** MSCng keys store klass.

---

### `xmlSecMSCngKeysStoreAdoptKey`

```c
int xmlSecMSCngKeysStoreAdoptKey(xmlSecKeyStorePtr store, xmlSecKeyPtr key);
```

*Source:* [include/xmlsec/mscng/keysstore.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/keysstore.h#L25)

Adds `key` to the `store`.

**Parameters:**

- `store` — the pointer to the MSCng keys store.
- `key` — the pointer to key.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecMSCngKeysStoreLoad`

```c
int xmlSecMSCngKeysStoreLoad(xmlSecKeyStorePtr store, const char *uri, xmlSecKeysMngrPtr keysMngr);
```

*Source:* [include/xmlsec/mscng/keysstore.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/keysstore.h#L27)

Reads keys from an XML file.

**Parameters:**

- `store` — the pointer to the MSCng keys store.
- `uri` — the filename.
- `keysMngr` — the pointer to associated keys manager.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecMSCngKeysStoreSave`

```c
int xmlSecMSCngKeysStoreSave(xmlSecKeyStorePtr store, const char *filename, xmlSecKeyDataType type);
```

*Source:* [include/xmlsec/mscng/keysstore.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/mscng/keysstore.h#L30)

Writes keys from `store` to an XML file.

**Parameters:**

- `store` — the pointer to the MSCng keys store.
- `filename` — the filename.
- `type` — the saved keys type (public, private, ...).


**Returns:** 0 on success or a negative value if an error occurs.

---
