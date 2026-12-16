# Dynamic Loading

**API Group:** `xmlsec_core_dl`

Dynamic loading of XML Security crypto back-ends.

Dynamic crypto-engine library loading functions.

## Functions

### `xmlSecCryptoDLFunctionsRegisterKeyDataAndTransforms`

```c
int xmlSecCryptoDLFunctionsRegisterKeyDataAndTransforms(xmlSecCryptoDLFunctionsPtr functions);
```

*Source:* [include/xmlsec/dl.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/dl.h#L41)

Registers key data and transforms from the crypto back-end.

Registers the key data and transforms provided by the crypto back-end. 

**Parameters:**

- `functions` — the functions table.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecCryptoDLInit`

```c
int xmlSecCryptoDLInit(void);
```

*Source:* [include/xmlsec/dl.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/dl.h#L51)

Initializes the dynamic library loading engine.

Initializes the dynamic library loading engine. This function is normally called by `xmlSecInit()` and should not be called by the application directly.

Note: in case of failure the dynamic library loading engine is left partially initialized. The state is recoverable: call `xmlSecCryptoDLShutdown` and then retry `xmlSecCryptoDLInit` (the library list is empty at this point, so re-initialization is safe). 

**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecCryptoDLShutdown`

```c
int xmlSecCryptoDLShutdown(void);
```

*Source:* [include/xmlsec/dl.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/dl.h#L52)

Shuts down the dynamic library loading engine.

Shuts down the dynamic library loading engine. This function is normally called by `xmlSecShutdown()` and should not be called by the application directly. 

**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecCryptoDLLoadLibrary`

```c
int xmlSecCryptoDLLoadLibrary(const xmlChar *crypto);
```

*Source:* [include/xmlsec/dl.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/dl.h#L53)

Loads a crypto library and sets it as the global crypto engine.

Loads the xmlsec-$crypto library and sets its functions table as the global crypto functions table. If `crypto` is NULL then the default crypto engine is used. This function is NOT thread safe; the application MUST NOT call `xmlSecCryptoDLLoadLibrary`, `xmlSecCryptoDLGetLibraryFunctions`, and `xmlSecCryptoDLUnloadLibrary` from multiple threads. 

**Parameters:**

- `crypto` — the desired crypto library name ("openssl", "nss", ...). If NULL then the default crypto engine will be used.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecCryptoDLGetLibraryFunctions`

```c
xmlSecCryptoDLFunctionsPtr xmlSecCryptoDLGetLibraryFunctions(const xmlChar *crypto);
```

*Source:* [include/xmlsec/dl.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/dl.h#L54)

Loads a crypto library and returns its functions table.

Loads the xmlsec-$crypto library and returns its global crypto functions/transforms/keys data/keys store table. The returned table pointer becomes invalid after `xmlSecCryptoDLUnloadLibrary` is called for the same library. This function is NOT thread safe; the application MUST NOT call `xmlSecCryptoDLLoadLibrary`, `xmlSecCryptoDLGetLibraryFunctions`, and `xmlSecCryptoDLUnloadLibrary` from multiple threads. 

**Parameters:**

- `crypto` — the desired crypto library name ("openssl", "nss", ...).


**Returns:** the table or NULL if an error occurs.

---

### `xmlSecCryptoDLUnloadLibrary`

```c
int xmlSecCryptoDLUnloadLibrary(const xmlChar *crypto);
```

*Source:* [include/xmlsec/dl.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/dl.h#L55)

Unloads a crypto library.

Unloads the xmlsec-$crypto library. All pointers to this library's functions tables become invalid. This function is NOT thread safe; the application MUST NOT call `xmlSecCryptoDLLoadLibrary`, `xmlSecCryptoDLGetLibraryFunctions`, and `xmlSecCryptoDLUnloadLibrary` from multiple threads. 

**Parameters:**

- `crypto` — the desired crypto library name ("openssl", "nss", ...).


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecCryptoDLSetFunctions`

```c
int xmlSecCryptoDLSetFunctions(xmlSecCryptoDLFunctionsPtr functions);
```

*Source:* [include/xmlsec/dl.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/dl.h#L56)

Sets the global crypto functions table.

Sets the global crypto functions/transforms/keys data/keys store table. 

**Parameters:**

- `functions` — the new table.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecCryptoDLGetFunctions`

```c
xmlSecCryptoDLFunctionsPtr xmlSecCryptoDLGetFunctions(void);
```

*Source:* [include/xmlsec/dl.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/dl.h#L57)

Gets the global crypto functions table.

Gets the global crypto functions/transforms/keys data/keys store table. 

**Returns:** the table.

---
