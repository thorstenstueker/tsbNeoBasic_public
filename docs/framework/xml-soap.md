# XML and SOAP

* [XmlDocument and the node classes](#xmldocument-and-the-node-classes)
* [Queries: XQL and XPath](#queries-xql-and-xpath)
* [XmlReader (event-based parsing)](#xmlreader)
* [SOAPMethod and SOAPResult](#soapmethod-and-soapresult)

---

## XmlDocument and the node classes

An `XmlDocument` holds a parsed XML tree (a DOM). Every part of the tree is an `XmlNode`;
specialised subclasses are `XmlElement`, `XmlAttribute`, `XmlTextNode`, `XmlCDATASection`,
`XmlComment`, `XmlProcessingInstruction` and `XmlDocument` itself. Parent links are weak, so a
tree does not keep itself alive through reference cycles.

### XmlDocument

| Member | Signature | Description |
|--------|-----------|-------------|
| Constructor | `Sub Constructor()` | Empty document. |
| Constructor | `Sub Constructor(xml As String)` | Parses text (raises `XmlException` on errors). |
| Constructor | `Sub Constructor(f As FolderItem)` | Parses a file. |
| LoadXml | `Sub LoadXml(xml As String)` / `Sub LoadXml(f As FolderItem)` | Replaces the content. |
| SaveXml | `Sub SaveXml(f As FolderItem)` | Writes the document to a file. |
| DocumentElement | `Computed DocumentElement As XmlElement` (read-only) | The root element. |
| Encoding | `Computed Encoding As String` (read-only) | Encoding from the XML declaration. |
| PreserveWhitespace | `Property PreserveWhitespace As Boolean` | Keep whitespace-only text nodes when parsing. |
| CreateElement | `Function CreateElement(name As String) As XmlElement` / `(uri, name)` | New element (namespace variant: the name may have a prefix, `"s:order"`; when the node is written, it gets the `xmlns` declaration it needs unless an ancestor already declares that prefix for the same URI). |
| CreateTextNode | `Function CreateTextNode(text As String) As XmlTextNode` | New text node. |
| CreateCDATASection | `Function CreateCDATASection(text As String) As XmlCDATASection` | New CDATA section. |
| CreateComment | `Function CreateComment(text As String) As XmlComment` | New comment. |
| CreateProcessingInstruction | `Function CreateProcessingInstruction(target As String, data As String) As XmlProcessingInstruction` | New processing instruction. |
| CreateAttribute | `Function CreateAttribute(name As String) As XmlAttribute` / `(uri, name)` | New attribute node. |
| Transform | `Function Transform(xsl As String) As String` | XSLT is not supported: raises `UnsupportedOperationException`. |

### XmlNode

| Member | Signature | Description |
|--------|-----------|-------------|
| Type | `Computed Type As Integer` (read-only) | Node type, see `XmlNodeType` below. |
| Name | `Computed Name As String` | Qualified name (`prefix:local`). |
| LocalName, Prefix, NamespaceURI | `Computed … As String` | Namespace parts. |
| Value | `Computed Value As String` | Text of text, CDATA, comment and attribute nodes. |
| Parent | `Computed Parent As XmlNode` (read-only) | Parent node. |
| OwnerDocument | `Computed OwnerDocument As XmlDocument` (read-only) | The document. |
| ChildCount | `Computed ChildCount As Integer` (read-only) | Number of children. |
| Child | `Function Child(index As Integer) As XmlNode` | Child by 0-based index. |
| FirstChild, LastChild, NextSibling, PreviousSibling | `Computed … As XmlNode` (read-only) | Navigation (`Nil` at the ends). |
| AppendChild | `Function AppendChild(newChild As XmlNode) As XmlNode` | Adds a child at the end. |
| InsertBefore | `Function InsertBefore(newChild As XmlNode, refChild As XmlNode) As XmlNode` | Inserts a child. |
| RemoveChild | `Sub RemoveChild(oldChild As XmlNode)` | Removes a child. |
| ReplaceChild | `Function ReplaceChild(newChild As XmlNode, oldChild As XmlNode) As XmlNode` | Replaces a child. |
| Clone | `Function Clone(deep As Boolean) As XmlNode` | Copy (with children if `deep`). |
| AttributeCount | `Computed AttributeCount As Integer` (read-only) | Number of attributes. |
| GetAttribute | `Function GetAttribute(name As String) As String` / `(uri, name)` | Attribute value ("" if missing). |
| SetAttribute | `Sub SetAttribute(name As String, value As String)` / `(uri, name, value)` | Sets an attribute. |
| GetAttributeNode | `Function GetAttributeNode(name As String) As XmlAttribute` / `(index As Integer)` | Attribute node. |
| SetAttributeNode | `Sub SetAttributeNode(a As XmlAttribute)` | Adds an attribute node. |
| RemoveAttribute | `Sub RemoveAttribute(name As String)` | Removes an attribute. |
| ToString | `Function ToString() As String` | The node as XML text. |
| XQL, XPath | see below | Queries. |
| Compare | `Function Compare(other As XmlNode) As Integer` | 0 if both refer to the same node. |

`XmlNodeList` (result of queries) has `Length()` and `Item(index As Integer) As XmlNode`.

`XmlException` adds `Line`, `Node` and `Token` to the usual exception members. For a parse error (`XmlDocument` and `XmlReader`) `Line` is the line of the error and `Message` says what is wrong; `Node` and `Token` stay empty.

### XmlNodeType

Module with the node type constants: `ELEMENT_NODE` (1), `ATTRIBUTE_NODE` (2),
`TEXT_NODE` (3), `CDATA_SECTION_NODE` (4), `ENTITY_REFERENCE_NODE` (5), `ENTITY_NODE` (6),
`PROCESSING_INSTRUCTION_NODE` (7), `COMMENT_NODE` (8), `DOCUMENT_NODE` (9),
`DOCUMENT_TYPE_NODE` (10), `DOCUMENT_FRAGMENT_NODE` (11), `NOTATION_NODE` (12),
`OTHER_NODE` (13).

### Example: building and reading a document

```basic
Var doc As New XmlDocument
Var root As XmlNode = doc.AppendChild(doc.CreateElement("inventory"))
Var item As XmlNode = root.AppendChild(doc.CreateElement("item"))
item.SetAttribute("sku", "LAMP-01")
item.AppendChild(doc.CreateTextNode("Desk lamp"))
Print doc.ToString
// <?xml version="1.0" encoding="UTF-8"?>
// <inventory><item sku="LAMP-01">Desk lamp</item></inventory>

Var parsed As New XmlDocument(doc.ToString)
Var first As XmlNode = parsed.DocumentElement.FirstChild
Print first.GetAttribute("sku") + " = " + first.FirstChild.Value
```

---

## Queries: XQL and XPath

`node.XQL(query)` and `node.XPath(query, map As Dictionary = Nil)` return an `XmlNodeList`.
Queries are **XPath 1.0**, evaluated with `node` as the context node:

* location paths, absolute and relative, with `/`, `//`, `.`, `..`, `@`, and all axes
  (`child`, `descendant`, `descendant-or-self`, `parent`, `ancestor`, `ancestor-or-self`,
  `following-sibling`, `preceding-sibling`, `following`, `preceding`, `attribute`, `self`);
* node tests `name`, `*`, `prefix:name`, `prefix:*`, `text()`, `node()`, `comment()`,
  `processing-instruction()`;
* predicates with positions (`[2]`, `[last()]`, `[position() > 1]`) and any expression;
* operators `or`, `and`, `=`, `!=`, `<`, `<=`, `>`, `>=`, `+`, `-`, `*`, `div`, `mod`, `|`;
* the XPath 1.0 functions: `last`, `position`, `count`, `local-name`, `namespace-uri`, `name`,
  `string`, `concat`, `starts-with`, `contains`, `substring-before`, `substring-after`,
  `substring`, `string-length`, `normalize-space`, `translate`, `boolean`, `not`, `true`,
  `false`, `lang`, `number`, `sum`, `floor`, `ceiling`, `round` (also `ends-with`,
  `upper-case`, `lower-case`). `id()` finds nothing (there are no DTDs).

`map` maps namespace prefixes used in the query to namespace URIs (`map.Value("p") =
"urn:price"` makes `//p:price` find elements of that namespace whatever prefix the document
uses). Without a map, a prefixed name matches the element's name as written. A query whose
result is not a node-set (`count(//item)`) returns an empty list; an invalid query raises an
`XmlException`.

```basic
Var xml As String = "<orders><order id='7' state='open'><total>19.90</total></order>" + _
  "<order id='8' state='paid'><total>5.00</total></order></orders>"
Var d As New XmlDocument(xml)
Var open As XmlNodeList = d.XQL("//order[@state='open']")
For i As Integer = 0 To open.Length - 1
  Var o As XmlNode = open.Item(i)
  Print "order " + o.GetAttribute("id") + ": " + o.XQL("total").Item(0).FirstChild.Value
Next
```

---

## XmlReader

`XmlReader` parses XML and raises an event for every part instead of building a tree. Use it
for large files.

| Member | Signature | Description |
|--------|-----------|-------------|
| Constructor | `Sub Constructor()` / `Sub Constructor(encoding As String, separator As String = "")` | New reader. |
| Parse | `Sub Parse(data As String, isFinal As Boolean = True)` | Parses text. |
| Parse | `Sub Parse(f As FolderItem)` | Parses a file. |
| StopParsing | `Sub StopParsing()` | Stops after the current event. |
| PreserveWhitespace | `Property PreserveWhitespace As Boolean = True` | Report whitespace-only character data. |

| Event | Description |
|-------|-------------|
| `StartDocument()`, `EndDocument()` | Begin and end. |
| `XmlDecl(version As String, xmlEncoding As String, standalone As Boolean)` | The XML declaration; `standalone` is `True` for `standalone="yes"`. |
| `StartElement(name As String, attributeList As XmlAttributeList)` | An opening tag. |
| `EndElement(name As String)` | A closing tag. |
| `CharacterData(s As String)` | Text. |
| `StartCDATA()`, `EndCDATA()` | Around a CDATA section (its text arrives as `CharacterData`). |
| `Comment(data As String)` | A comment. |
| `ProcessingInstruction(target As String, data As String)` | A processing instruction. |

`XmlAttributeList` has `Count()`, `Name(index)`, `Value(index)` and `Value(name)`.

```basic
Class TitleCollector Inherits XmlReader
  Property InTitle As Boolean
  Property Titles() As String
  Handles Sub StartElement(name As String, attributeList As XmlAttributeList)
    InTitle = (name = "title")
    If InTitle Then Titles.Add("")
  End Sub
  Handles Sub CharacterData(s As String)
    If InTitle Then Titles(Titles.LastIndex) = Titles(Titles.LastIndex) + s
  End Sub
  Handles Sub EndElement(name As String)
    InTitle = False
  End Sub
End Class

Var r As New TitleCollector
r.Parse(SpecialFolder.Documents.Child("feed.xml"))
For Each t As String In r.Titles
  Print t
Next
```

---

## SOAPMethod and SOAPResult

`SOAPMethod` calls SOAP 1.1 web services. Requests are sent **synchronously** over HTTP or
HTTPS. A WSDL description can supply the endpoint, namespace and SOAP actions; after loading it,
the operations of the service can be called like methods of the SOAPMethod object.

### SOAPMethod

| Member | Signature | Description |
|--------|-----------|-------------|
| Constructor | `Sub Constructor()` | Empty method; set `URL`, `MethodNamespace`, `Action` yourself. |
| Constructor | `Sub Constructor(wsdlURL As String)` | Loads a WSDL from a URL. |
| LoadWSDLFromURL | `Sub LoadWSDLFromURL(wsdlURL As String)` | Loads a WSDL. |
| LoadWSDLFromXML | `Sub LoadWSDLFromXML(xml As String)` | Loads a WSDL from text. |
| URL | `Property URL As String` | Endpoint. |
| MethodNamespace | `Property MethodNamespace As String` | Namespace of the operation element. |
| Action | `Property Action As String` | SOAPAction header. |
| Name | `Property Name As String` | Default operation name for `Invoke`. |
| Timeout | `Property Timeout As Integer = 30` | Seconds. |
| UseSOAP12 | `Property UseSOAP12 As Boolean` | Accepted for compatibility (SOAP 1.1 is sent). |
| Parameter | `Parameter(name As String)` get/assign `String` | Parameter value. |
| Parameter | `Sub Parameter(name As String, type As String, Assigns value As String)` | Value with an XML schema type. |
| SetParameter | `Sub SetParameter(name As String, value As String)` | Same as assigning `Parameter`. |
| ClearParameters | `Sub ClearParameters()` | Removes all parameters. |
| AddHeader | `Sub AddHeader(name As String, value As String)` | Additional HTTP header. |
| Envelope | `Function Envelope(methodName As String) As String` | The SOAP envelope that would be sent. |
| Invoke | `Function Invoke(methodName As String = "") As SOAPResult` | Sends the request. |
| *operation*(args…) | late bound | With a WSDL: `sm.OperationName(arg1, arg2)` sets the parameters in WSDL order, invokes, and returns the first result value. |

### SOAPResult

| Member | Signature | Description |
|--------|-----------|-------------|
| Error | `Property Error As Boolean` | A transport error or SOAP fault occurred. |
| ErrorMessage | `Property ErrorMessage As String` | Description (fault string). |
| HTTPStatus | `Property HTTPStatus As Integer` | HTTP status of the response. |
| Document | `Property Document As XmlDocument` | The complete response. |
| Body | `Computed Body As XmlNode` (read-only) | The SOAP body element. |
| ResponseNode | `Computed ResponseNode As XmlNode` (read-only) | The operation's response element. |
| Result | `Function Result(name As String) As String` / `Function Result(index As Integer) As String` | A result value by name or position. |
| ResultCount | `Function ResultCount() As Integer` | Number of result values. |

```basic
// explicit call without WSDL
Var sm As New SOAPMethod
sm.URL = "http://services.example.net/units.asmx"
sm.MethodNamespace = "http://example.net/units"
sm.Action = "http://example.net/units/InchToCm"
sm.Parameter("inches") = "12"
Var r As SOAPResult = sm.Invoke("InchToCm")
If r.Error Then
  Print "failed: " + r.ErrorMessage
Else
  Print r.Result(0)
End If

// with WSDL: operations become methods
Var svc As New SOAPMethod("http://services.example.net/units.asmx?WSDL")
Print svc.InchToCm("12")
```
