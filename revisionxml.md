# XML — Short Notes for DSSSB Exam

Concise, exam-focused revision notes covering key **XML** concepts frequently asked in **DSSSB Computer Science** examinations.

## 1. Introduction to XML

* **XML (eXtensible Markup Language):** A W3C-recommended, platform- and language-independent markup language designed to **store and transport data**, not to display it.

* **Self-Descriptive:** Unlike HTML, XML has **no predefined tags**; authors create custom tags that describe the structure and meaning of data.

* **Plain Text Format:** Stored as plain text (typically UTF-8 or UTF-16), making it readable by humans and exchangeable across different systems and platforms.

* **File Extension:** `.xml` (common MIME types: `application/xml` or `text/xml`).

## 2. XML vs. HTML

| Feature | XML | HTML | 
| ----- | ----- | ----- | 
| **Primary Purpose** | Stores and transports data (*what* the data is) | Displays and formats data (*how* data appears) | 
| **Tags** | User-defined / extensible (`<student>`, `<price>`) | Predefined fixed tags (`<h1>`, `<p>`, `<table>`) | 
| **Case Sensitivity** | **Strictly case-sensitive** (`<Book>` $\neq$ `<book>`) | Case-insensitive (`<P>` is equivalent to `<p>`) | 
| **Closing Tags** | Mandatory for every non-empty element | Optional for several tags (e.g., `<br>`, `<img>`, `<p>`) | 
| **Nesting & Quotes** | Strict proper nesting; attribute values **must** be quoted | Forgiving browser parsing; unquoted attributes often tolerated | 
| **Whitespace** | Preserves multiple whitespace characters | Collapses consecutive whitespace into a single space | 

## 3. XML Syntax Rules & Well-Formed XML

An XML document that follows all basic syntax rules is called **Well-Formed XML**:

1. **XML Prolog (Optional but recommended):** Must appear on the very first line if included:

   ```
   <?xml version="1.0" encoding="UTF-8"?>
   
   ```

2. **Single Root Element:** Every XML document must have exactly **one** root element enclosing all other elements.

3. **Mandatory Closing Tags:** Every non-empty opened tag must have a matching closing tag (`<tag>...</tag>`), or use self-closing syntax for empty elements (`<tag />`).

4. **Case Sensitivity:** Start and end tags must match in exact case (`<Name>Amit</Name>`).

5. **Proper Nesting:** Tags must close in the exact reverse order in which they were opened (`<b><i>text</i></b>` is valid; `<b><i>text</b></i>` is invalid).

6. **Quoted Attribute Values:** Attribute values must always be wrapped in single (`'...'`) or double (`"..."`) quotes (`<book id="101">`).

7. **Naming Rules:** Names can contain letters, digits, hyphens, underscores, and periods; must begin with a letter or underscore (`_`); cannot contain spaces; and cannot begin with `xml` (in any case).

8. **Comments:** Written as `<!-- comment -->` (double hyphens `--` are not permitted inside comment text).

## 4. Predefined Entity References & `CDATA`

Five characters have special syntactic meaning in XML and must be escaped using entity references inside character data:

| Character | Entity Reference | Meaning | 
| ----- | ----- | ----- | 
| `<` | `&lt;` | Less than | 
| `>` | `&gt;` | Greater than | 
| `&` | `&amp;` | Ampersand | 
| `'` | `&apos;` | Apostrophe / single quote | 
| `"` | `&quot;` | Quotation mark / double quote | 

* **`CDATA` Section:** Allows blocks of text containing `<` or `&` to pass through without being parsed as markup:

  ```
  <![CDATA[ if (a < b && c > d) { count++; } ]]>
  
  ```

## 5. XML Tree Structure, Elements & Attributes

* **XML Tree:** An XML document forms a hierarchical tree starting at a single **root element** and branching into **parent**, **child**, and **sibling** elements.

* **Elements vs. Attributes:**

  * **Elements** hold data values, can contain child elements, and scale easily as data grows.

  * **Attributes** provide metadata about an element (`<note date="2026-11-28">`), cannot contain multiple values, and cannot represent tree structures.

## 6. Valid XML: DTD vs. XML Schema (XSD)

A **Valid XML** document is **well-formed** AND adheres to the structural rules defined in a **DTD** or **XML Schema**:

* **DTD (Document Type Definition):**

  * Defines allowed elements, attributes, and entities using non-XML syntax.

  * Can be internal (`<!DOCTYPE root [ ... ]>`) or external (`<!DOCTYPE root SYSTEM "file.dtd">`).

  * **Limitation:** Lacks support for rich data types (treats most content as `#PCDATA` text) and XML Namespaces.

* **XML Schema / XSD (XML Schema Definition):**

  * Written in **valid XML syntax** (typically `.xsd` files), so it can be parsed and validated using XML tools.

  * Supports **rich built-in data types** (`xs:string`, `xs:integer`, `xs:decimal`, `xs:date`, `xs:boolean`), constraints (`minInclusive`, `pattern`), and **XML Namespaces**.

## 7. XML Namespaces, Parsers & Related Technologies

* **XML Namespaces (`xmlns`):** Prevents name conflicts when combining elements from different XML vocabularies (such as `<table>` in HTML vs. `<table>` in furniture records).

  * **Syntax:** `<h:table xmlns:h="http://www.w3.org/TR/html4/">` (the URI acts as a unique identifier rather than a required network resource).

* **XML Parsers:**

  * **DOM (Document Object Model) Parser:** Loads the **entire** XML document into memory as a tree; supports traversal and modification, but consumes more memory.

  * **SAX (Simple API for XML) Parser:** **Event-driven**, sequential, read-only parser; uses minimal memory and suits large XML documents.

* **Related W3C XML Technologies:**

  * **XPath:** Path expression language used to navigate and select nodes/elements in an XML document.

  * **XSLT (eXtensible Stylesheet Language Transformations):** Transforms XML documents into other formats such as HTML, text, or another XML structure.

  * **XQuery:** Query language for extracting and manipulating data from XML documents/databases (similar in role to SQL).

  * **AJAX (`XMLHttpRequest`):** Exchanges data asynchronously between a browser and server in the background without full page reloads.
