# XML Parser

**API Group:** `xmlsec_core_parser`

XML parsing helper functions.

XML parser functions and the XML parser transform implementation.

## Macros

### `xmlSecTransformXmlParserId`

*Defined as:* `xmlSecTransformXmlParserGetKlass()`

*Source:* [include/xmlsec/parser.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/parser.h#L41)

The XML Parser transform klass.

---

## Functions

### `xmlSecParseFile`

```c
xmlDocPtr xmlSecParseFile(const char *filename);
```

*Source:* [include/xmlsec/parser.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/parser.h#L22)

Loads an XML document from a file.

Loads an XML document from the file `filename`. The caller owns the returned document and must free it with xmlFreeDoc(). 

**Parameters:**

- `filename` — the filename.


**Returns:** pointer to the loaded XML document or NULL if an error occurs.

---

### `xmlSecParseMemory`

```c
xmlDocPtr xmlSecParseMemory(const xmlSecByte *buffer, xmlSecSize size, int recovery);
```

*Source:* [include/xmlsec/parser.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/parser.h#L23)

Loads an XML document from memory.

Loads an XML document from the memory `buffer`. The caller owns the returned document and must free it with xmlFreeDoc(). 

**Parameters:**

- `buffer` — the input buffer.
- `size` — the input buffer size.
- `recovery` — the recovery flag.


**Returns:** pointer to the loaded XML document or NULL if an error occurs.

---

### `xmlSecParseMemoryExt`

```c
xmlDocPtr xmlSecParseMemoryExt(const xmlSecByte *prefix, xmlSecSize prefixSize, const xmlSecByte *buffer, xmlSecSize bufferSize, const xmlSecByte *postfix, xmlSecSize postfixSize);
```

*Source:* [include/xmlsec/parser.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/parser.h#L26)

Loads an XML document from 3 memory chunks.

Loads an XML document from 3 chunks of memory: `prefix`, `buffer` and `postfix`. The caller owns the returned document and must free it with xmlFreeDoc(). 

**Parameters:**

- `prefix` — the first part of the input.
- `prefixSize` — the size of the first part of the input.
- `buffer` — the second part of the input.
- `bufferSize` — the size of the second part of the input.
- `postfix` — the third part of the input.
- `postfixSize` — the size of the third part of the input.


**Returns:** pointer to the loaded XML document or NULL if an error occurs.

---

### `xmlSecParsePrepareCtxt`

```c
void xmlSecParsePrepareCtxt(xmlParserCtxtPtr ctxt);
```

*Source:* [include/xmlsec/parser.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/parser.h#L32)

Prepares parser context for XML parsing.

Prepares parser context for parsing XML for XMLSec. 

**Parameters:**

- `ctxt` — the parser context

---

### `xmlSecParserGetDefaultOptions`

```c
int xmlSecParserGetDefaultOptions(void);
```

*Source:* [include/xmlsec/parser.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/parser.h#L34)

Gets default LibXML2 parser options.

**Note:** Not thread-safe: the value is a process-wide global, set it before concurrent use of the XML parsing APIs (see xmlSecParserSetDefaultOptions).


**Returns:** the current default LibXML2 parser options.

---

### `xmlSecParserSetDefaultOptions`

```c
void xmlSecParserSetDefaultOptions(int options);
```

*Source:* [include/xmlsec/parser.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/parser.h#L35)

Sets default LibXML2 parser options.

**Note:** Not thread-safe: the value is a process-wide global. Call this function before any concurrent use of the XML parsing APIs (e.g. during application initialization) and do not change it while other threads may be parsing.


**Parameters:**

- `options` — the new parser options.

---

### `xmlSecTransformXmlParserGetKlass`

```c
xmlSecTransformId xmlSecTransformXmlParserGetKlass(void);
```

*Source:* [include/xmlsec/parser.h](https://github.com/lsh123/xmlsec/blob/1.3.13/include/xmlsec/parser.h#L43)

The XML parser transform.

**Returns:** XML parser transform klass.

---
