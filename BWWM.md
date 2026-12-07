# The BWWM file format (Multi-part BWW)

**Status:** community specification, version 1.0 (2026-12-07). Companion to [SPEC.md](SPEC.md); not part of Bagpipe Music Writer.

`.bwwm` is an open XML container format for holding one or more independent, ordinary `.bww` texts (for example, melody and harmony or seconds parts of a multi-part Great Highland Bagpipe arrangement) in a single file, with stable part IDs, display names, optional descriptions, and explicit display ordering.

Each part block is a complete `.bww` document as specified in [SPEC.md](SPEC.md). Conventions: "must" and "should" are used in their ordinary sense.

## 1. A whole file at a glance

The order of the part definitions and blocks below is deliberately different from the display order (`order`). Each `<block>` holds a complete `.bww` text, wrapped here in a CDATA section:

```xml
<bwwm version="1">
  <header>
    <part id="harmony" name="Harmony" order="2" />
    <part id="melody" name="Melody" description="Lead pipes" order="1" />
  </header>
  <blocks>
    <block part="harmony"><![CDATA[Bagpipe Reader:1.0
MIDINoteMappings,(54,56,58,59,61,63,64,66,68,56,58,60,61,63,65,66,68,70,55,57,59,60,62,64,65,67,69)
FrequencyMappings,(370,415,466,494,554,622,659,740,831,415,466,523,554,622,699,740,831,932,392,440,494,523,587,659,699,784,880)
InstrumentMappings,(71,71,45,33,1000,60,70)
GracenoteDurations,(20,40,30,50,100,200,800,1200,250,250,250,500,200)
FontSizes,(90,100,88,80,250)
TuneFormat,(1,0,M,L,500,500,500,500,P,0,0)
"Example",(T,C,0,0,Times New Roman,18,700,0,0,18,0,0,0)
& sharpf sharpc 2_4 C_4 D_4 !t
]]></block>
    <block part="melody"><![CDATA[Bagpipe Reader:1.0
MIDINoteMappings,(54,56,58,59,61,63,64,66,68,56,58,60,61,63,65,66,68,70,55,57,59,60,62,64,65,67,69)
FrequencyMappings,(370,415,466,494,554,622,659,740,831,415,466,523,554,622,699,740,831,932,392,440,494,523,587,659,699,784,880)
InstrumentMappings,(71,71,45,33,1000,60,70)
GracenoteDurations,(20,40,30,50,100,200,800,1200,250,250,250,500,200)
FontSizes,(90,100,88,80,250)
TuneFormat,(1,0,M,L,500,500,500,500,P,0,0)
"Example",(T,C,0,0,Times New Roman,18,700,0,0,18,0,0,0)
& sharpf sharpc 2_4 LA_4 B_4 !t
]]></block>
  </blocks>
</bwwm>
```

- The root element `<bwwm version="1">` identifies the container version.
- `<header>` declares the parts and their display order; `<blocks>` holds the `.bww` source for each part.
- A reader returns the parts sorted by ascending `order` (`melody`, then `harmony`), regardless of their order in `<header>` or `<blocks>`.
- Each block's content is an ordinary standalone `.bww` file parsed according to [SPEC.md](SPEC.md).

## 2. XML encoding, names and security

- **XML 1.0:** A `.bwwm` file is an XML 1.0 document. UTF-8 is recommended; an optional XML declaration (`<?xml version="1.0" encoding="UTF-8"?>`) is permitted.
- **Unqualified, case-sensitive names:** All required element names (`bwwm`, `header`, `part`, `blocks`, `block`) and attribute names (`version`, `id`, `name`, `order`, `description`, `part`) are lowercase, case-sensitive, and unqualified (no XML namespace). Namespaced elements—including elements under a default `xmlns="..."` namespace—do not match the required names and must be rejected.
- **DTDs and external entities:** DTD processing must be prohibited and no external entity resolver configured. Any document containing a `<!DOCTYPE ...>` declaration must be rejected.
- **Untrusted input:** As with `.bww` files, `.bwwm` files may come from untrusted sources; readers should bound document size, part counts, and the size of each decoded `.bww` block.

## 3. Document structure (version 1)

### 3.1 Root and sections

- The document root must be `<bwwm>` with attribute `version="1"`. A missing `version` attribute or any value other than `"1"` is invalid.
- `<bwwm>` must contain **exactly one** direct `<header>` child element and **exactly one** direct `<blocks>` child element, and no other child elements. (`<header>` and `<blocks>` may appear in either order; the canonical form in section 6 puts `<header>` first.)

### 3.2 Header and `<part>` definitions

- `<header>` must contain **one or more** `<part>` child elements and no other child elements.
- A `<part>` element must not contain any child elements.
- Each `<part>` element carries the following attributes:

| Attribute | Required | Rules |
|---|---|---|
| `id` | Yes | Non-empty, not whitespace-only, case-sensitive stable part key. Must be unique across `<header>` (exact code-point comparison). Retained verbatim; readers must not trim leading or trailing whitespace. |
| `name` | Yes | Non-empty, not whitespace-only display name. Retained verbatim (not trimmed). |
| `order` | Yes | Unique positive integer (`>= 1`) written using unsigned ASCII decimal digits only (for example `1`, `2`, `10`; not `0`, `-1`, `+1`, or ` 1`). Values need not be consecutive. Readers return parts sorted by ascending numeric `order`, regardless of XML element order in `<header>` or `<blocks>`. |
| `description` | No | Optional description. When absent, there is no description; when present, its value is retained verbatim, including an empty string `""`. |

### 3.3 Blocks and `<block>` elements

- `<blocks>` may contain only `<block>` child elements (no other child elements).
- Each `<block>` element must have a `part` attribute: non-empty, not whitespace-only, case-sensitive key matching a `<part id="...">` in `<header>` (retained verbatim).
- **Strict 1:1 mapping:** Every `<part>` defined in `<header>` must have **exactly one** matching `<block>`. A `<block>` referencing an undefined `part` ID, duplicate `<block>` elements for the same `part` ID, or a declared `<part>` with no `<block>` are all invalid.
- Blocks may appear in any order inside `<blocks>`.
- **Block content:** A `<block>` may contain only text (ordinary character data, CDATA sections, and/or XML character or predefined entity references). Nested child elements inside `<block>` are invalid. The XML-decoded block text must not be empty or whitespace-only.

### 3.4 Extra attributes and non-element content

Readers validate the required root, sections, and child elements, and reject unknown child elements anywhere in the structure, but do not reject unrelated attributes or non-element text (such as whitespace or comments) outside `<block>` elements.

## 4. XML text, CDATA and line endings

- A block's `.bww` text is the XML-decoded text content of the `<block>` element.
- Wrapping `.bww` text in a CDATA section (`<![CDATA[...]]>`) is convenient because `.bww` uses `&` to begin staves and double quotes for text lines.
- The sequence `]]>` cannot appear inside a single CDATA section. Writers must split around it—for example, by ending the CDATA section after `]]` and placing `>` in an adjacent CDATA section (`<![CDATA[...]]]]><![CDATA[>...]]>`) or as text (`>` / `&gt;`) between CDATA sections.
- XML 1.0 normalizes literal CRLF (`\r\n`) and CR (`\r`) line endings to LF (`\n`), including inside CDATA sections. To preserve a literal carriage return in the decoded `.bww` text, encode it as `&#13;` outside CDATA—for example:

  ```xml
  <block part="melody"><![CDATA[line one]]>&#13;&#10;<![CDATA[line two]]></block>
  ```

- XML character references and predefined entities are decoded before the BWW parser or part export receives the text.

## 5. Validation, BWW diagnostics and export

- **Container errors:** Malformed XML (reported with the XML parser's line and column), DTD declarations, and any structural violation from sections 2 and 3 must reject the BWWM document.
- **BWW-level diagnostics:** Each block's decoded text is passed to an ordinary BWW parser ([SPEC.md](SPEC.md)). BWW parser diagnostics—such as unknown tokens or bar-length issues—belong to that part's parse result and must not reject an otherwise structurally valid BWWM container. Line and column numbers in BWW diagnostics refer to the decoded `.bww` text of that block, not to the surrounding XML document.
- **Exporting a part:** Exporting a part by its case-sensitive `id` returns only that part's XML-decoded `.bww` text, with no XML wrapper and no BWWM metadata, preserving the decoded text and its line endings verbatim. Requesting an unknown `id` is an error.

## 6. Canonical form (for programs that write BWWM)

When a program writes a canonical `.bwwm` file:

1. Encode as UTF-8 XML 1.0 with no DTD, root `<bwwm version="1">`, `<header>` first, and `<blocks>` second.
2. Order `<part>` elements in `<header>` and `<block>` elements in `<blocks>` by ascending `order` (using consecutive integers `1`, `2`, … when creating a new file).
3. Write `<part>` attributes in the order `id`, `name`, `order`, and `description` (omitting `description` when absent), with no extra attributes.
4. Store canonical `.bww` text ([SPEC.md, section 7](SPEC.md#7-canonical-form-for-programs-that-write-bww)) in each `<block part="...">` wrapped in CDATA, splitting around any `]]>` sequence.

## 7. Example

[`examples/arrangement-2-4.bwwm`](examples/arrangement-2-4.bwwm) is a complete two-part 2/4 march arrangement (`melody` and `harmony`) in canonical form.

## Appendix A. Multi-part score alignment (informative)

BWWM v1 is a container format and does not itself require parts to match bar for bar—it can hold drafts, alternate settings, or parts at different stages of editing.

Tools that engrave multiple BWWM parts together as a stacked multi-staff score typically require the selected parts to agree on:

- the number of written bars;
- the meter and written duration of every corresponding bar;
- matching repeat barlines, endings, and brackets.

Staff labels in a stacked score commonly use `description` when present and non-blank, falling back to `name`. System and line breaks typically follow the first part in display order.
