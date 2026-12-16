# NSS PKI Keys

**API Group:** `xmlsec_nss_pkikeys`

PKI key-data handling for the NSS back-end.

Private/public keys implementation for NSS.

## Functions

### `xmlSecNssPKIAdoptKey`

```c
xmlSecKeyDataPtr xmlSecNssPKIAdoptKey(SECKEYPrivateKey *privkey, SECKEYPublicKey *pubkey);
```

*Source:* [include/xmlsec/nss/pkikeys.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/pkikeys.h#L22)

Build a KeyData object from the given Private Key and Public Key handles.

On success, ownership of the `privkey` and `pubkey` handles transfers to the returned key data (the caller must not release them); on a NULL return the caller retains ownership and must release the handles itself. 

**Parameters:**

- `privkey` — the NSS Private Key handle
- `pubkey` — the NSS Public Key handle


**Returns:** pointer to KeyData object or NULL if an error occurs.

---

### `xmlSecNssPKIKeyDataGetPubKey`

```c
SECKEYPublicKey * xmlSecNssPKIKeyDataGetPubKey(xmlSecKeyDataPtr data);
```

*Source:* [include/xmlsec/nss/pkikeys.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/pkikeys.h#L25)

Gets the Public Key from the key data.

Returns NULL if the key data is not an NSS PKI key data object. 

**Parameters:**

- `data` — the pointer to NSS Key data.


**Returns:** pointer to SECKEYPublicKey or NULL if an error occurs. Caller is responsible for freeing the key when done

---

### `xmlSecNssPKIKeyDataGetPrivKey`

```c
SECKEYPrivateKey * xmlSecNssPKIKeyDataGetPrivKey(xmlSecKeyDataPtr data);
```

*Source:* [include/xmlsec/nss/pkikeys.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/pkikeys.h#L27)

Gets the Private Key from the key data.

Returns NULL if the key data is not an NSS PKI key data object. 

**Parameters:**

- `data` — the pointer to NSS Key data.


**Returns:** pointer to SECKEYPrivateKey or NULL if an error occurs. Caller is responsible for freeing the key when done

---

### `xmlSecNssPKIKeyDataGetKeyType`

```c
KeyType xmlSecNssPKIKeyDataGetKeyType(xmlSecKeyDataPtr data);
```

*Source:* [include/xmlsec/nss/pkikeys.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/pkikeys.h#L29)

Gets the Key Type from the key data.

**Parameters:**

- `data` — the pointer to NSS Key data.


**Returns:** Key Type

---

### `xmlSecNssPKIKeyDataDuplicate`

```c
int xmlSecNssPKIKeyDataDuplicate(xmlSecKeyDataPtr dst, xmlSecKeyDataPtr src);
```

*Source:* [include/xmlsec/nss/pkikeys.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/nss/pkikeys.h#L31)

Duplicates the keydata from src to dst.

xmlSecNssPKIKeyDataDuplicate 

**Parameters:**

- `dst` — the pointer to NSS Key data to copy to.
- `src` — the pointer to NSS Key data to copy from.

**Returns:** -1 on error, 0 on success

---
