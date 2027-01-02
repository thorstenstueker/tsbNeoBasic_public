# Security and responsibility

- **Third-party PDF files** are not trustworthy. Damaged files are rejected with `TsbZugferdException`
  or read as far as they are readable; tested with randomly altered files ([test.en.md](test.en.md)). There was no targeted
  security review. On servers, limit the size before a file is read, and catch every
  `RuntimeException`.
- **The XML from `ExtractXML`** is text from a stranger. Before a payment, compare IBAN and amounts with known
  data: a forged invoice can be formally valid.
- **Texts in the invoice** are escaped for XML (`&`, `<`, `>`, `"`), control characters are removed. Customer names cannot
  change the structure. `EmbedXML` accepts finished XML unchecked.
- **No signature, no encryption.** The module does not protect the file against changes.
- **Personal data:** invoices contain it. Storage and retention are the responsibility of the program.
- **Tax law:** the module writes what it is given. Whether the data and tax category are correct is decided by whoever
  issues the invoice.
