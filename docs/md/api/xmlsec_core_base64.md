# Base64 Encode/Decode

**API Group:** `xmlsec_core_base64`

Base64 encoding/decoding functions.

## Macros

### `XMLSEC_BASE64_LINESIZE`

*Defined as:* `64`

*Source:* [include/xmlsec/base64.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/base64.h#L27)

The initial default base64 encoded line size.

The initial default base64 encoded line size; it can be changed at runtime with `xmlSecBase64SetDefaultLineSize()`.

---

## Functions

### `xmlSecBase64GetDefaultLineSize`

```c
int xmlSecBase64GetDefaultLineSize(void);
```

*Source:* [include/xmlsec/base64.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/base64.h#L29)

Gets the current default line size.

**Note:** Not thread-safe: the value is a process-wide global, set it before concurrent use of the base64 APIs (see xmlSecBase64SetDefaultLineSize).


**Returns:** The current default line size.

---

### `xmlSecBase64SetDefaultLineSize`

```c
void xmlSecBase64SetDefaultLineSize(int columns);
```

*Source:* [include/xmlsec/base64.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/base64.h#L30)

Sets the current default line size.

**Note:** Not thread-safe: the value is a process-wide global. Call this function before any concurrent use of the base64 encode/decode APIs (e.g. during application initialization) and do not change it while other threads may be encoding.


**Parameters:**

- `columns` — number of columns; use 0 for no line breaks or a value greater than 1.

---

### `xmlSecBase64CtxCreate`

```c
xmlSecBase64CtxPtr xmlSecBase64CtxCreate(int encode, int columns);
```

*Source:* [include/xmlsec/base64.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/base64.h#L38)

Allocates and initializes new base64 context.

**Parameters:**

- `encode` — the encode/decode flag (1 - encode, 0 - decode).
- `columns` — the max line length; use 0 for no line breaks or a value greater than 1.


**Returns:** a pointer to newly created xmlSecBase64Ctx structure or NULL if an error occurs.

---

### `xmlSecBase64CtxDestroy`

```c
void xmlSecBase64CtxDestroy(xmlSecBase64CtxPtr ctx);
```

*Source:* [include/xmlsec/base64.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/base64.h#L40)

Destroys base64 context.

**Parameters:**

- `ctx` — the pointer to xmlSecBase64Ctx structure.

---

### `xmlSecBase64CtxInitialize`

```c
int xmlSecBase64CtxInitialize(xmlSecBase64CtxPtr ctx, int encode, int columns);
```

*Source:* [include/xmlsec/base64.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/base64.h#L41)

Initializes new base64 context.

**Parameters:**

- `ctx` — the pointer to xmlSecBase64Ctx structure.
- `encode` — the encode/decode flag (1 - encode, 0 - decode)
- `columns` — the max line length; use 0 for no line breaks or a value greater than 1.


**Returns:** 0 on success and a negative value otherwise.

---

### `xmlSecBase64CtxFinalize`

```c
void xmlSecBase64CtxFinalize(xmlSecBase64CtxPtr ctx);
```

*Source:* [include/xmlsec/base64.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/base64.h#L44)

Frees all the resources allocated by `ctx`.

**Parameters:**

- `ctx` — the pointer to xmlSecBase64Ctx structure.

---

### `xmlSecBase64CtxUpdate_ex`

```c
int xmlSecBase64CtxUpdate_ex(xmlSecBase64CtxPtr ctx, const xmlSecByte *in, xmlSecSize inSize, xmlSecByte *out, xmlSecSize outSize, xmlSecSize *outWritten);
```

*Source:* [include/xmlsec/base64.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/base64.h#L45)

Encodes or decodes the next piece of data from input buffer.

Encodes or decodes the next piece of data from input buffer. 

**Parameters:**

- `ctx` — the pointer to xmlSecBase64Ctx structure
- `in` — the input buffer
- `inSize` — the input buffer size
- `out` — the output buffer
- `outSize` — the output buffer size
- `outWritten` — the pointer to store the number of bytes written into the output


**Returns:** 0 on success and a negative value otherwise.

---

### `xmlSecBase64CtxFinal_ex`

```c
int xmlSecBase64CtxFinal_ex(xmlSecBase64CtxPtr ctx, xmlSecByte *out, xmlSecSize outSize, xmlSecSize *outWritten);
```

*Source:* [include/xmlsec/base64.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/base64.h#L51)

Finishes encoding or decoding and returns the result.

Encodes or decodes the last piece of data stored in the context and finalizes the result. 

**Parameters:**

- `ctx` — the pointer to xmlSecBase64Ctx structure
- `out` — the output buffer
- `outSize` — the output buffer size
- `outWritten` — the pointer to store the number of bytes written into the output


**Returns:** 0 on success and a negative value otherwise.

---

### `xmlSecBase64Encode`

```c
xmlChar * xmlSecBase64Encode(const xmlSecByte *in, xmlSecSize inSize, int columns);
```

*Source:* [include/xmlsec/base64.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/base64.h#L57)

Encodes data to a base64 string.

Encodes the data from input buffer and allocates the string for the result. The caller is responsible for freeing returned buffer using xmlFree() function. 

**Parameters:**

- `in` — the input buffer.
- `inSize` — the input buffer size.
- `columns` — the output max line length; use 0 for no line breaks or a value greater than 1.


**Returns:** newly allocated string with base64 encoded data or NULL if an error occurs.

---

### `xmlSecBase64Decode_ex`

```c
int xmlSecBase64Decode_ex(const xmlChar *str, xmlSecByte *out, xmlSecSize outSize, xmlSecSize *outWritten);
```

*Source:* [include/xmlsec/base64.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/base64.h#L60)

Decodes a base64 encoded string into the output buffer.

Decodes the base64 encoded string `str` into `out`. The input must be a NUL-terminated string. 

**Parameters:**

- `str` — the NUL-terminated base64 encoded string to decode.
- `out` — the output buffer.
- `outSize` — the size of the output buffer.
- `outWritten` — the pointer to store the number of bytes written into the output.


**Returns:** 0 on success and a negative value otherwise.

---

### `xmlSecBase64DecodeInPlace`

```c
int xmlSecBase64DecodeInPlace(xmlChar *str, xmlSecSize *outWritten);
```

*Source:* [include/xmlsec/base64.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/base64.h#L64)

Decodes a base64 encoded string in place.

Decodes the base64 encoded string `str` in place (i.e. puts the result into the `str` buffer). The input must be a NUL-terminated string. 

**Parameters:**

- `str` — the NUL-terminated base64 encoded string to decode in place.
- `outWritten` — the pointer to store the number of bytes written into the output.


**Returns:** 0 on success and a negative value otherwise.

---
