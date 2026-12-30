# YINI Rationale

**Applies to:** YINI Specification v1.0.0-RC.7x
**Author:** Marko K. Seppänen  
**Project:** YINI-lang

**This document explains YINI's rationale, design decisions, and the motivations behind them.**

This companion to the [YINI Specification](./YINI-Specification.md) explains why YINI exists and the reasons behind its rules. It brings together the format's background, design philosophy, comparisons with other formats, decision history, and feature-specific rationale.

This document is informative. The specification defines YINI's rules if the wording here differs. The explanations below may evolve as design decisions are refined.

The numbered portion of **this document follows the specification's section numbers, names, and order.** This **one-to-one** structure makes the motivation for a rule easy to find beside the corresponding specification section. Additional rationale-only headings are deliberately unnumbered.

A **TODO** marks a decision whose motivation still needs to be written or confirmed. 

A standalone `-` means the section is intentionally skipped here due to motivation for this not needed or is explained elsewhere.

---

## Contents

- [Background and Motivation](#background-and-motivation)
- [Design Philosophy](#design-philosophy)
- [Relationship to Other Formats](#relationship-to-other-formats)
- [Specification-aligned Design Decisions](#1-introduction)
- [Historical and Rejected Alternatives](#historical-and-rejected-alternatives)
- [Acknowledgments](#acknowledgments)

---

<a id="a-background-and-motivation"></a>

## Background and Motivation

### Why YINI was created

<a id="a1-why-was-yini-created"></a>

YINI began during a personal project that needed a configuration format in the spirit of INI, but with a well-defined specification and a small set of modern features.

None of the existing formats fully matched that project's needs. INI sometimes felt too limited and lacked one consistent specification. YAML felt too flexible, implicit, and dependent on whitespace, and sometimes cryptic (as the exact syntax was not always easy to remember). JSON's types and data model were close to what was needed, but its syntax felt noisy and restrictive for hand-edited configuration. TOML was solid and well-defined, but could become visually verbose, particularly for deeply nested data.

YINI was created to be:

- **Simple** enough for people to edit without friction.
- **Consistent** enough for machines to parse unambiguously.
- **Cleanly structured** without overly magical or implicit behavior.
- **Modern**, while retaining the readability associated with INI files.

It puts clarity and developer experience first, balancing readable source text with defined grammar and validation rules that support reliable tooling.

Designing the format was also an enjoyable technical challenge. Exploring the boundary between structure and simplicity became worthwhile in itself; wider usefulness is a welcome result.

### Problems YINI aims to solve

<a id="a2-what-was-missing-from-other-formats"></a>

The main design goals are:

- **Human readability:** Configuration is often reviewed and edited directly, so common structures should require little syntactic noise.
- **Unambiguous parsing:** A small, explicit rule set avoids depending on indentation or context-sensitive interpretation.
- **Support for common configuration data:** YINI provides nested sections, defined scalar types, lists, inline objects, multiline strings, comments, and a formal grammar.
- **Predictability:** The same valid document should have the same meaning across platforms and conforming implementations.
- **Explicit validation:** Strict mode makes structural expectations and document completion visible instead of relying only on convention or end-of-file.

Specialized types such as date-time values are intentionally outside the current core and may be considered in a future version. See [§11.1.3](#1113-date-time-type).

### Influences

<a id="b1-what-inspired-its-design"></a>

YINI draws primarily from INI, JSON, Python, Markdown, and C. It borrows familiar ideas where they support configuration work, but does not try to reproduce any one of those languages.

---

<a id="b-design-goals-and-philosophy"></a>

## Design Philosophy

<a id="b2-design-philosophy"></a>

YINI is guided by the following principles:

1. **Clarity over cleverness:** Prefer syntax that is easy to interpret correctly.
2. **Readability without sacrificing structure:** Keep files approachable while supporting nested configuration data.
3. **Simplicity with serious usability:** Remain small, but not so minimal that common configuration needs require workarounds.
4. **Predictability over magic:** Favor explicit and stable interpretation rules.
5. **Explicitness over hidden behavior:** Make structure, delimiters, and validation intent visible in the document.
6. **Structure without visual clutter:** Support hierarchy without making indentation syntactically significant.
7. **Human-friendly and parser-friendly:** Make direct editing comfortable while enabling consistent tooling.

> “I wanted something:
> - Simple and lightweight
> - Human-friendly to read and write
> - Capable of handling structured data
> - But not overly complex or verbose”
>
> — Mr. Seppänen, creator of YINI

<a id="b21-relationship-to-established-design-principles"></a>

### Relationship to Established Design Principles

YINI was not designed by applying one external principle automatically. Instead, several well-known software-design principles influenced the format in a practical way.

The format aligns with **KISS** (_"Keep It Simple, Stupid"_) by keeping the core syntax small and avoiding unnecessary constructs where simpler rules are enough. This is reflected in choices such as explicit section markers, quoted strings, bracketed lists, inline objects, and a limited set of value types.

YINI also follows the **principle of least surprise** / **least astonishment** (POLA). A YINI document should behave in a way that matches what its syntax suggests. For example, indentation may improve readability, but it does not define structure; `#` always begins a comment outside string literals and backticked identifiers; and `+` is defined only as string concatenation, not as a general arithmetic operator.

The principle **explicit is better than implicit** is reflected throughout the format. YINI favors visible section structure, explicit string delimiters (start/end characters), explicit list and object delimiters, and explicit strict-mode document completion using `/END`.

YINI uses an **explicit mode contract**. A mode declaration states how the document expects to be parsed. The parser checks that expectation against its active mode and reports an error or warning according to the direction of the mismatch, without changing modes. See [§2.4.1 of the specification](./YINI-Specification.md#241-optional-mode-declaration).

At the same time, YINI does not try to follow every possible principle to its extreme. It does not aim for maximum compactness, maximum flexibility, or a large expression system. In several cases, YINI deliberately chooses a slightly more explicit or restricted rule because configuration files are often read, reviewed, edited, and validated over time.

---

<a id="c-yini-vs-other-formats"></a>

## Relationship to Other Formats

<a id="c1-why-not-existing-formats"></a>
<a id="c2-comparison-yini-vs-other-formats"></a>

YINI occupies the space between lightweight INI-style files and more general structured-data formats. The comparisons here describe YINI's design motivation, not an objective ranking of the formats.

| Format | Relationship to YINI |
|--------|---|
| INI    | YINI keeps lightweight assignments and visually clear sections, while adding standardized nesting, value types, and validation rules. |
| JSON   | YINI uses a compatible scalar/list/object data model, while adding comments, simple unquoted identifiers, section syntax, and multiline strings for hand-edited configuration. |
| YAML   | YINI supports nested data and readable multiline text, but avoids indentation-defined structure and a broad set of implicit typing rules. |
| XML | Both can represent hierarchical structured data, but YINI uses lightweight assignments and sections rather than nested tags, aiming to reduce markup and visual overhead in hand-edited configuration. |
| TOML   | YINI shares the goal of a well-defined typed configuration format, but uses repeated section-depth markers, raw-by-default strings, and explicit strict and lenient modes. |
| JSON5  | Both improve hand editing compared with JSON, but YINI uses a section-oriented configuration syntax rather than retaining JSON's brace-oriented document structure. |
| KDL | Both emphasize readable structured data without indentation-defined hierarchy, but KDL uses a node-oriented syntax while YINI retains an assignment-and-section model closer to traditional configuration files. |
| HOCON | Both are designed for human-edited configuration and support nested structures, but HOCON provides more shorthand and substitution-oriented features, while YINI favors a smaller and more explicit syntax. |
| dotenv | Both support simple key-value configuration, but YINI adds standardized nesting, typed values, lists, objects, sections, and other structure beyond flat environment-variable assignments. |

These differences reflect YINI's intended balance:
- Structured sections without indentation semantics or long dotted paths as the only way to express depth.
- Defined strings, numbers, booleans, nulls, lists, and objects.
- Multiple comment forms and a way to disable complete lines temporarily.
- Raw-by-default strings, plus explicit escaped and multiline forms.
- A convenient lenient mode for hand editing and a stricter validation mode for tooling, generated files, and CI workflows.

YINI is not intended to replace every other configuration or serialization format. It is a pragmatic option for cases where a small, readable, structured, and deliberately specified configuration language is useful.

---

## [1. Introduction](./YINI-Specification.md#1-introduction)

### 1.1. What is YINI?
-

### 1.2. Purpose and Design Goals

See [Background and Motivation](#background-and-motivation) and [Design Philosophy](#design-philosophy).

### 1.3. Background and Intent

See [Why YINI was created](#why-yini-was-created) and [Relationship to Other Formats](#relationship-to-other-formats).

### 1.4. Key Features

The motivations for individual features are recorded under their corresponding specification sections below.

### 1.5. Terminology

The specification defines the normative terminology. This document uses the same terms so rationale can be matched directly to the relevant rule.

## [2. File Structure](./YINI-Specification.md#2-file-structure)

### 2.1. File Encoding

Requiring UTF-8 gives documents one portable text encoding. Accepting an initial UTF-8 BOM for compatibility lets a parser handle files produced by tools that add one, without making the BOM the recommended form.

### 2.2. File Extension

The `.yini` extension makes the format recognizable to people, editors, and file-based tools. It is a convention rather than a parsing rule because YINI can also be read from streams or embedded text.

#### 2.2.1. Strict-Mode Filename Suffix

The optional `.strict.yini` suffix signals an author's intent to readers and tools. Keeping mode selection external prevents a filename from silently changing parser behavior.

<a id="rationale-23-optional-shebang"></a>

### 2.3. Optional Shebang (`#!`)

An optional first-line shebang allows a YINI document to participate in command-line workflows.

**On Unix-like systems, a shebang is commonly used to select an interpreter when a file is executed directly.** More generally, the shebang identifies an executable program that is invoked with the file path as an argument, **so the target does not necessarily have to be a programming-language interpreter.**

For the corresponding Linux behavior, see the [`execve(2)` manual page](https://man7.org/linux/man-pages/man2/execve.2.html).

YINI only defines where the shebang may appear and how it is treated by the parser. Whether the shebang is acted upon, and how the referenced program is invoked, is determined by the operating system or other software handling the document.

Restricting the shebang to the beginning of the document prevents later `#!` text from conflicting with YINI's ordinary `#` comment syntax. For encoding and platform compatibility considerations, see [§14.3.3](#1433-shebang-line-optional).

Treating a misplaced `#!` as a `#` comment keeps its lexical meaning consistent. A required strict-mode error makes invalid shebang placement deterministic, while lenient mode retains the comment and recommends a warning.

### 2.4. YINI Marker (`@yini`)

The `@yini` marker is optional because **it is an identification declaration**, not syntax required to determine a document's structure or active parsing mode. A caller already selects the YINI parser and its mode externally. The marker is recommended when a document should identify itself to people or tools—especially when its filename, extension, or surrounding context is unavailable—but requiring it would reject otherwise valid YINI documents and break compatibility with documents written before the marker was introduced.

If using the `@yini` marker, then it is required near the beginning of the document **so that YINI can be identified early and predictably.** Only a shebang, comments, or whitespace may precede it, keeping the declaration separate from document data and avoiding ambiguity with metadata that appears after meaningful content.

#### 2.4.1. Optional Mode Declaration

<a id="b28-mode-declarations"></a>

A mode declaration records the document's expected validation mode:

```yini
@yini strict
@yini lenient
```

**The declaration expresses intent; it does not select or change the parser's active mode.** 

**Safety and security come first; user experience comes second.** Validation policy belongs to the application, not to the data being validated. For example, allowing a document to select lenient parsing when the application requires strict validation could cause input that the application intended to reject to be accepted. Keeping mode selection outside the document prevents the declaration from weakening that policy.

**Declared strict, parsed leniently:** The parser is applying weaker rules than the document requires. This creates false assurance: the file may contain errors that strict mode would catch but lenient mode accepts. Of the two mismatch directions, this is the more dangerous one because required validation is missing. An error prevents acceptance under that unmet requirement.

**Declared lenient, parsed strictly:** A configuration written for lenient parsing may also satisfy every strict requirement. The application can validate that file strictly without requiring the author to change its declaration first. A warning makes the difference visible without rejecting otherwise valid input. Every strict validation requirement still applies.

A file written for lenient mode may use `=` inside inline objects, which is an error in strict mode. Showing the mode-mismatch warning before the content errors helps users understand why that syntax was rejected.

This is useful for production configuration, CI validation, generated files, and shared project files where validation intent should be visible. The declaration remains optional so ordinary hand-edited files can stay lightweight and let the surrounding parser configuration decide.

## [3. Syntax Overview](./YINI-Specification.md#3-syntax-overview)

### 3.1. General Syntax Rules
-

### 3.2. Whitespace and Indentation

Section markers define the hierarchy, so authors can indent section headers and members for readability. Only SPACE (U+0020) and TAB (U+0009) are syntactic horizontal whitespace. For example, either can separate a numeric shorthand section marker from its name. Inside a Block String, leading ASCII spaces determine how much indentation to remove, as described in [§6.4, Block Strings](#64-block-strings).

LF, CRLF, and CR are the only recognized logical line endings. Keeping this set explicit prevents Unicode layout characters or other host-language whitespace rules from changing how a YINI document is tokenized. In particular, U+2028 LINE SEPARATOR and U+2029 PARAGRAPH SEPARATOR are text characters, not YINI line endings. Appendix 16.7 is therefore informational rather than an extension of YINI's accepted whitespace.

### 3.3. Comments

Comments in YINI:
- C-style foundation:
  * `//` — Primary line comments.
  * `/* ... */` — Block comments.
- Additional familiarity:
  * `#` — Common in scripting and configuration languages.
  * `;` — Traditional in INI; restricted to full-line comments in YINI.

YINI's comment system primarily follows the C-style model: `//` for line comments and `/* ... */` for block comments. It also supports `#`, which is familiar from scripting languages and configuration formats, and `;` as an INI-inspired full-line comment marker.

Comments support human-edited files without adding data to the parsed result. Recognizing comment markers only outside string literals and backticked identifiers prevents ordinary content from being mistaken for a comment.

#### 3.3.1. Inline Comments

<a id="b22-the--marker-as-a-comment-symbol"></a>
<a id="d32-why--as-hexadecimal-notation-was-removed"></a>
<a id="rejected-hash-hex"></a>

The `//` form is YINI's primary line-comment syntax because YINI's comment system was designed around the familiar C-style convention. The additional `#` form accommodates users coming from scripting languages and configuration formats where `#` is the customary comment marker. Both forms have the same line-comment behavior, although authors are encouraged to use one style consistently within a file.

Earlier drafts allowed a compact, CSS-like hexadecimal value such as `#FF0033`, while `#` followed by whitespace began a comment. That was useful for color values, but the meaning of `#` depended on the next character. Treating it as a comment marker everywhere outside strings and identifiers makes comments easier to recognize. 

The earlier rule required readers and parsers to distinguish these two lines by examining the character after `#`:

```yini
# Comment
#FF0033
```

YINI now uses the simpler rule: outside string literals and backticked identifiers, `#` always begins a comment, with no required whitespace before or after it. Hexadecimal values remain available through `0x...` and the explicit `hex:...` form. The cost is losing the familiar CSS spelling, but the result is easier to read and tokenize consistently.

```yini
name = "YINI" # This is a comment
enabled = true#This is also a comment
path = "C:\#folder" # The # inside the string is not a comment

color1 = 0xFF0033
color2 = hex:FF0033
```

**Similar behavior:** TypeScript uses JavaScript's `//` line-comment convention, while Python uses `#` for line comments. See the [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/typescript-from-scratch.html) and [Python lexical reference](https://docs.python.org/3/reference/lexical_analysis.html#comments).

### 3.3.2. Multi-line Block Comments

The `/* ... */` form completes YINI's C-style comment model and allows explanations or temporarily disabled regions to span several lines without placing a separate marker on every line. Following the conventional C-style rule, a block comment ends at the next `*/` and block comments do not nest. This keeps their boundaries easy to recognize and avoids introducing a separate YINI-specific nesting rule.

Line endings inside block comments remain logical-line boundaries. Preserving those boundaries prevents a comment from making a value on the next source line appear to start on the assignment's line.

**Similar behavior:** TypeScript inherits JavaScript's nonnested `/* ... */` block-comment form. See [ECMAScript comments](https://tc39.es/ecma262/multipage/ecmascript-language-lexical-grammar.html#sec-comments).

### 3.3.3. Full-line Comments

The `;` comment marker comes from YINI's INI heritage: many INI implementations traditionally recognize `;` at the beginning of a comment line. However, in C and related languages, `;` is commonly read as a statement terminator. Allowing it after meaningful YINI content could therefore make it look like statement-level syntax rather than a comment marker.

YINI resolves this conflict by recognizing `;` only as a full-line comment marker, after optional leading spaces or tabs. This preserves the familiar INI convention without introducing semicolon-terminated statements or a third inline-comment form.

### 3.4. Identifiers

**YINI's simple identifiers use a familiar basic ASCII pattern shared by many C-like languages, Python, and many other programming and configuration languages.**

Keeping simple identifiers close to this common denominator makes them immediately familiar and easy to recognize, scan, and tokenize consistently across parsers and tools. It also keeps token boundaries predictable and leaves punctuation available for YINI syntax, reducing the risk that future syntax additions will change how an existing identifier is interpreted.

Backticked identifiers provide an explicit alternative for names that do not fit the simple form, including names containing spaces or punctuation. Inside a backticked identifier, `` \` `` represents a literal backtick and `\\` represents a literal backslash. These escapes allow names from other data models to be represented without making the closing delimiter ambiguous. A literal backslash inside a backticked name must therefore be written as `\\`.

Whitespace around an identifier is for layout. Spaces inside backticks are part of the name, including spaces at the beginning or end. Comparing decoded names without Unicode normalization preserves the code points supplied by the author. Normalization could merge distinct names and change which setting a key identifies. See [how the specification compares names](./YINI-Specification.md#when-names-are-the-same).

**Backticked identifiers are intended to remain names rather than become another form of string literal.**

Limiting escapes to the backtick and backslash keeps the end of a name easy to recognize. The reasons for restricting control characters in names are described in [§6](#6-string-literals).

A future version could allow double-quoted identifiers such as `"my key"`.
They would use the same quoting rules as raw double-quoted string values.
Backslashes would be literal, even just before the closing quote. The name
would still follow the identifier rules. This would give JSON users a familiar
way to quote names with spaces. The spelling `"a\q"` would give the same text
in a name or a value. [Raw string rules](./YINI-Specification.md#61-raw-strings-r-strings)

A second quoting style would add a choice for authors and require updates to
parsers and formatters. JSON keys that use escapes would need conversion to
preserve their names, and a name containing a double quote would still need
backticks.

Bidirectional controls can change how a name is displayed. A zero-width space or zero-width no-break space can make two distinct names look the same. A fixed list gives every parser the same rule. The zero-width non-joiner and joiner remain available because some languages need them for correct spelling or shaping. [Formatting characters in names](./YINI-Specification.md#formatting-characters-in-names) · [Unicode guidance on joiners](https://www.unicode.org/reports/tr39/#Joining_Controls)

**Similar behavior:** C11 identifiers use the same basic ASCII form, but C11 also permits universal character names and implementation-defined characters and applies language-specific keyword and reserved-identifier rules. Kotlin uses backticks for identifiers that need characters outside its ordinary identifier form, including spaces. YINI's allowed characters and escapes differ. See the [C11 committee draft, Section 6.4.2.1](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf) and the [Kotlin language specification](https://kotlinlang.org/spec/syntax-and-grammar.html#identifiers).

### 3.5. Document Terminator

<a id="b25-why-strict-mode-requires-end"></a>

Requiring `/END` in strict mode makes completion explicit. A missing marker can reveal some truncated or partly copied documents that an end-of-file check would accept. The cost is an extra line in every strict document, so lenient mode keeps it optional for hand-edited files. 

This is especially useful in validation-oriented workflows, CI pipelines, generated configuration, file transfer, embedding, and copy-and-paste operations. Together with strict mode's structural requirements, it makes incomplete fragments more likely to be rejected rather than silently accepted as complete documents.

The marker improves detection but cannot prove that all intended content is present: a fragment containing a complete section and `/END` may still be valid. It is an explicit completion signal, not an integrity check. Lenient mode leaves the marker optional because its priority is lower-friction hand editing. See the [terminator rules in the specification](./YINI-Specification.md#35-document-terminator).

**Historical authorial intent behind the spelling (non-normative):**

The `/END` spelling reflects two associations that influenced the author's original choice of marker. The leading `/` recalls an informal convention sometimes used to sign off a message with a slash followed by a name, giving the marker a visual sense of closure. `END` was influenced by the familiar BASIC-family keyword used to end program execution.

Together, these associations motivated the spelling `/END`. This historical note explains the origin of the name only; it does not add any syntax or semantics beyond the document-terminator rules defined by the specification.

### 3.6. Disable Line

Disabled lines let authors temporarily exclude configuration without deleting it. Although an ordinary comment marker could also prevent a line from being parsed, using the separate `--` form distinguishes inactive configuration from explanatory comments.

This distinction is especially useful when skimming a document. Editors and syntax highlighters can present disabled configuration differently from normal comments, for example by using a separate color or visual style. Readers can therefore identify settings that have been temporarily switched off without confusing them with documentation or other commentary.

The rule is deliberately line-oriented: outside strings, backticked identifiers,
and comments, `--` after optional leading spaces or tabs disables the remaining
configuration content on that line. The line ending still separates logical
lines. Each source line that should be disabled must have its own marker.
Keeping `--` as ordinary content inside strings prevents embedded text, such as
SQL comments, from being removed from a multiline value.

## [4. Keys and Values](./YINI-Specification.md#4-keys-and-values)

### 4.1. Key Naming Rules

Requiring the same identifier forms for keys and section names avoids separate naming systems. A unique key within its container gives each name one value.
See the [duplicate-key rationale in §12.2.1](#1221-structural-requirements).

### 4.2. Value Types (Simple, Compound, Special)

For version 1.0.0, YINI intentionally limits its native value types to the same core categories provided by JSON: string, number, boolean, null, list, and object. This keeps the first stable version focused on the types required for common configuration data while maintaining a familiar, interoperable data model.

Native date, time, date-time, and other specialized types are desirable, but they were classified as nice-to-have rather than essential for version 1.0.0. Values of these kinds can be represented as strings in the current version. Deferring native support does not rule it out; these types remain candidates on YINI's roadmap for versions after 1.0.0.

### 4.3. Type Rules

The familiar INI-style form `key = value` is canonical for root-level and section-level assignments. Inside objects, `:` gives object members a recognizable spelling of their own. When editing by hand, authors may confuse the two. Lenient mode accepts either separator in both contexts so that this mistake does not stop the file from loading. The tradeoff is two spellings for the same data and a weaker visual distinction in lenient files. Documentation and examples teach the canonical forms, formatters prefer them, and strict mode requires them.

Accepting both lenient spellings, including mixtures, keeps acceptance predictable across implementations. See the specification's [assignment separators](./YINI-Specification.md#43-type-rules) and [object member separators](./YINI-Specification.md#92-object-member-separators).

Syntax determines a value's type. Quoting strings keeps text distinct from number and keyword literals. Requiring an opening bracket or brace on the assignment line distinguishes a compound value from a missing value followed by another line.

Requiring quotes in both modes reduces the ambiguity behind YAML 1.1's "Norway problem". In YINI, `"NO"` is a string, unquoted `NO` is `false`, and unquoted `SE` is an error. Omitting the quotes can still produce an unintended boolean when the text matches a boolean word.

## [5. Section Headers](./YINI-Specification.md#5-section-headers)

### 5.1. Syntax

A header makes a section boundary visible without relying on indentation. Optional spacing allows compact repeated-marker headers such as `^name`; adding a space can make the name easier to read. Numeric shorthand requires a space or tab to keep the depth number separate from the name.

An empty section can reserve a named place in a configuration. A recommended warning helps authors notice an unfinished section while allowing that structure. A parent containing subsections already has content, so it does not qualify for this warning.

### 5.2. Section Markers (`^`, `§`, `>`, or `<`)

<a id="b24-summary-of-marker-characters"></a>

The caret is the primary marker because it is ASCII, visually distinct, and easy to repeat to show depth. The `§` marker offers a visual alternative but is less portable in ASCII-only tooling. The `>` marker is ASCII but may be treated as a quotation prefix by email or Markdown-like tools; `<` offers another ASCII choice.

The alternative markers address different practical considerations, including ASCII portability, visual distinctiveness, Unicode toolchain support, and compatibility with environments that interpret certain characters specially. Supporting multiple markers gives authors flexibility but increases the syntax that readers, parsers, and tools must recognize. YINI therefore designates `^` as the primary and recommended marker, while treating the other markers as alternatives for specific needs.

| Marker | Status | Example | Rationale or caveat |
|---|---|---|---|
| `^` | Primary | `^^ Section2` | Portable ASCII and the recommended form. |
| `§` | Alternative | `§§ Section2` | Visually distinctive, but less portable than ASCII. |
| `>` | Alternative ASCII fallback | `>> Section2` | Easy to type, but may be interpreted as a quotation prefix. |
| `<` | Alternative ASCII fallback | `<< Section2` | Portable ASCII and easy to count. |

#### Decision history

<a id="section-marker-history"></a>

Earlier drafts experimented with `#`, `~`, `>`, and other section markers. The caret became the primary marker because it is visually distinct, repeatable, and available in 7-bit ASCII. The `~` marker was discontinued because repeated tildes were difficult to count, and the ASCII `<` fallback replaced it. The `€` marker was dropped after v1.0.0-rc.3 because it offered no clear practical benefit over the supported markers. The `>` marker was initially discontinued and later restored with its portability caveat.

The history of `#` as a possible section marker is separate from its former use for CSS-style hexadecimal values. In current YINI, `#` is a comment marker outside strings and identifiers.

### 5.3. Nested Sections

Repeated markers show depth in the header itself, much like `#` and `##` in Markdown headings.

```yini
^ App
  ^^ Network
    port = 8080
```

`Network` stays under `App` if an editor changes the indentation of either header. The two carets show its depth without repeating the parent path. Requiring each deeper level to follow its parent avoids creating an unspecified intermediate section. Returning to an established shallower depth remains straightforward.

TODO: Explain the chosen maximum depth of 255.

#### 5.3.1. Section Marker Separators

<a id="b27-section-marker-separators-and-repeated-marker-depth"></a>

--TODO: tell from where this was inspired, java? etc... Also a user wish--

Optional underscores make longer repeated-marker sequences easier to count without changing their depth. For example, `^^^_^^^_^^^` is easier to scan than `^^^^^^^^^`.

Keeping `_` available at the start of a section name preserves the same identifier rules for keys and sections. In `^_name`, the underscore starts the name because it is not between two identical markers. A space, as in `^ _name`, makes the boundary easier to read while keeping compact headers valid.

Earlier drafts used a lower maximum repeated-marker depth. Adding separators made levels 1–9 readable enough to write directly, allowing the limit to increase from 6 to 9.

#### 5.3.2. Shorthand Section Heading

Numeric shorthand prevents headers from growing into long runs of markers. Repeated markers keep shallower depth visually apparent, while a number is easier to read once that run becomes long. Allowing both forms through depth 9 adds two spellings for those levels; requiring the numeric form beyond 9 puts a limit on that visual complexity. For example, level 10 uses a form such as `^10 Section` instead of ten repeated markers.

## [6. String Literals](./YINI-Specification.md#6-string-literals)

NUL (U+0000) is an invisible control character with numeric value zero. The Escaped String `e"\0"` produces a string containing one NUL character. A pasted NUL between `A` and `B` can look like `AB` in an editor even though the application receives three characters. Writing `E"A\0B"` makes the NUL visible. Literal tabs are useful in text, and source line breaks let authors lay out multiline values. Keeping DEL and C1 available lets a string carry text from an existing data source without changing it. Keys and section names have a different job. A hidden character can make a name impossible to find by typing what appears on screen. The [source character table](./YINI-Specification.md#literal-control-characters) gives the rules for each context.

### 6.1. Raw Strings (R-Strings)

<a id="b26-string-type-motivations"></a>
<a id="b261-raw-strings"></a>

Raw strings are the default because configuration often contains paths, URLs, patterns, and other text where a backslash should stay literal. 

Common examples include file paths, URLs, regular-expression-like fragments, shell commands, and snippets containing backslashes. Taking that text exactly as written avoids the familiar problem where `\n`, `\t`, or `\U` unexpectedly changes an ordinary configuration value.

The trade-off is that an author must choose a different string form when the value needs an escaped quote or a control such as NUL that cannot appear literally. The optional `R` prefix can make raw intent visible without changing the value. This balance is the main reason Raw strings became YINI's default string form.

**Similar behavior:** Rust and C# raw string literals also leave backslashes uninterpreted, although their delimiters and other rules differ from YINI's. See the [Rust Reference](https://doc.rust-lang.org/reference/tokens.html#raw-string-literals) and [C# language specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/lexical-structure#6456-string-literals).

<a id="62-classic-strings-c-strings"></a>

### 6.2. Escaped Strings (E-Strings)

<a id="b262-classic-strings"></a>

The `E` or `e` prefix opts into escape processing when an author wants to write a newline, tab, quote, or other character as an escape. Requiring a prefix keeps ordinary backslashes literal by default and gives the author control at the cost of another string form to learn. *Classic String* is the deprecated name for this form, and the deprecated `C` and `c` prefixes have the same behavior as `E` and `e`.

YINI originally called this form a *Classic String*. The `C` and `c` prefixes stood for *Classic* and paid homage to the C language, whose string escape sequences inspired the design. YINI later introduced the name *Escaped String* and the `E` and `e` prefixes. The main reason for the rename was, **clarity over guessing**, to give this string type a name that tells readers it interprets escape sequences.

#### 6.2.1. Escape Sequences

<a id="b23-non-standard-octal-escape"></a>
<a id="b210-escape-sequence-xhh-but-yini-strings-are-unicode"></a>

The `o` in `\o123` tells the reader that the digits are octal. Checking the whole run catches a mistyped or extra digit at the point where it was written. Silently splitting `\o3770` would give the application two characters when the author may have meant one. A separate quoted digit makes that boundary visible.

The short spelling `\0` is convenient for NUL. Someone familiar with C might read `\012` as a newline. Reporting an error lets the author choose between LF and NUL followed by the text `12`.

The familiar `\xhh` spelling can suggest a raw byte, but YINI strings contain Unicode text rather than byte arrays. It therefore denotes Unicode code point U+00hh. For example, `\xFF` produces U+00FF, not an uninterpreted byte with value `0xFF`. This matches the resulting character for the corresponding two-digit escape in Python 3 and JavaScript. These choices retain familiar escape forms while giving each one a defined text-based interpretation.

Escaped Strings also recognize `` \` `` as a literal backtick. This gives the character one explicit escaped spelling in escape-aware text and matches the spelling used inside backticked identifiers.

TODO: Confirm why Escaped Strings recognize `` \` `` in addition to the escapes for their quote delimiters, and explain any other individual escape whose purpose needs clarification.

**Similar behavior:** TypeScript and Python string literals also use exactly two hexadecimal digits for `\xhh` and produce the character U+00hh. See [ECMAScript string literals](https://tc39.es/ecma262/multipage/ecmascript-language-lexical-grammar.html#sec-literals-string-literals) and [Python escape sequences](https://docs.python.org/3/reference/lexical_analysis.html#escape-sequences).

### 6.3. Triple-Quoted Strings

<a id="b263-triple-quoted-strings"></a>

Triple quotes make multi-line text possible without concatenating many single-line literals. They suit embedded text blocks, templates, SQL, prompts, email bodies, certificates, long descriptions, and script fragments.

Keeping spaces, tabs, blank lines, and the positions of line breaks preserves the text's layout. For line endings, YINI gives portability priority over keeping the exact source characters: LF, CRLF, and CR all become LF in the parsed value. Changing a file's line-ending form in an editor or during checkout therefore does not change its multiline string values.

Raw means that backslashes stay literal. The same line-ending rule applies to Raw, Escaped, and Block Strings, so authors do not need to choose a string form for portability. When exact CR or CRLF characters are needed, an Escaped String can express them with `\r` or `\r\n`. Those escape results stay unchanged.

**Similar behavior:** Python also uses triple quotes for multiline strings and converts source line endings to LF, even in raw literals. Unlike YINI, Python interprets escape sequences in strings without a prefix. Python uses `r` to make backslashes literal, while YINI makes backslashes literal by default. See [Python string literals](https://docs.python.org/3/reference/lexical_analysis.html#string-and-bytes-literals) and [Python physical lines](https://docs.python.org/3/reference/lexical_analysis.html#physical-lines).

#### Rejected alternative: H-Strings

<a id="d33-hyper-strings-h-strings"></a>
<a id="rejected-h-strings"></a>

Earlier drafts defined Hyper Strings, or H-Strings, with an `H` or `h` prefix. They were intended for long prose-like values such as descriptions, labels, help text, and messages where source formatting should remain readable but exact whitespace did not need to be preserved.

H-Strings treated backslashes literally. They allowed multiline content and normalized consecutive line endings and defined whitespace characters to one U+0020 space, while trimming leading and trailing line endings and whitespace. In effect, they folded visually formatted source text into flowing prose:

In the historical proposal, a line ending meant CR, LF, or CRLF. The normalized whitespace set included the relevant Unicode `Zs`, `Zl`, and `Zp` separator categories and selected `Cc` control characters, primarily from the C0 range U+0000–U+001F. This was an H-String-specific proposal; it does not make those characters syntactic whitespace or line endings in current YINI.

```yini
H"My name is
  John Doe,
  and this is a test string."
```

The historical form above would have produced:

```txt
My name is John Doe, and this is a test string.
```

<a id="why-h-strings-were-removed"></a>

This feature was removed because it introduced another string form with separate whitespace-normalization rules. That increased the language's conceptual surface, parser complexity, documentation burden, and the number of overlapping choices for multiline text. Ordinary Raw strings and Triple-Quoted strings cover the common configuration use cases without those additional rules. H-Strings are historical and are not valid YINI syntax.

--TODO: mention, that if there is strong argument for this it might get reintroduced, propably not due to not wanting to add yet another string type since the effect of H-strings can be done in the host program pretty easily. ---

### 6.4. Block Strings

Block Strings let authors write multiline text as one readable, indented block without quoting or concatenating each line. The name “Block String” describes the form and its broader purpose more accurately than “Command String”: these strings are intended for shell scripts, SQL queries, and similar multiline content. This is similar to [YAML's literal block scalar (`|`)](https://yaml.org/spec/1.2.2/#812-literal-style), using YINI's `block"""..."""`, `b"""..."""`, or `B"""..."""` syntax. Removing structural indentation lets the text fit within an indented configuration while preserving indentation that belongs to the content itself.

The full prefix `block` provides a descriptive spelling; `b` and `B` provide shorter spellings. The word `block` can use any combination of uppercase and lowercase ASCII letters, such as `block`, `BLOCK`, `Block`, or `bLoCk`. All spellings have identical behavior in both parsing modes. Capitalization of the prefix does not change the case of the content.

Only the structural indentation is removed, measured in ordinary ASCII spaces (`U+0020`). Tabs, Unicode spaces, and ordinary spaces beyond that margin belong to the text. A general whitespace-trimming function such as `trimStart()` could silently remove meaningful content. YAML also [uses spaces for indentation](https://yaml.org/spec/1.2.2/#61-indentation-spaces), keeping indentation separate from literal block content.

A line can look blank and still contain data. A tab or a Unicode space on such a line is preserved, and the line must have the same required ASCII-space margin as other content lines. It can also set that margin if it is the first line containing a non-space character. To include an empty line, leave it empty or use no more ASCII spaces than the structural margin.

For example, after an earlier content line has set a margin of two ASCII spaces:

| Source content line | Result after removing the margin |
|---|---|
| Two ASCII spaces followed by a tab | The tab is kept. |
| A tab with no leading ASCII spaces | Invalid: the required two-space margin is missing. |
| Four ASCII spaces | Two ASCII spaces are kept. |
| Two ASCII spaces followed by a nonbreaking space (`U+00A0`) | The nonbreaking space is kept. |

A practical example is a Makefile recipe, which normally starts with a tab. Removing that tab can change how the Makefile is read. Even a line containing only a tab can matter: in a rule, GNU make treats it as an empty recipe. See [GNU make's recipe syntax](https://www.gnu.org/software/make/manual/make.html#Recipe-Syntax). YINI preserves these characters so the application receives the content the author wrote.

Block Strings resemble YAML's [literal block scalar with strip chomping (`|-`)](https://yaml.org/spec/1.2.2/#8112-block-chomping-indicator) in that no final newline is added automatically. However, YINI preserves explicitly written trailing empty content lines, whereas YAML's `|-` removes trailing empty lines. In YINI, an empty content line before the closing delimiter includes a final LF.

Line breaks between content lines are kept, including blank lines. Each becomes LF (`\n`), whether the source file uses LF, CRLF, or CR. This gives the same text the same value across source line-ending forms. YAML also [normalizes line endings to LF](https://yaml.org/spec/1.2.2/#54-line-break-characters) in its literal blocks (`|`).

A stray space or tab after the opening or closing quotes is easy to miss in an editor. Allowing it lets authors add or remove that whitespace without changing the string. On a content line, a trailing space or tab can belong to the text, so YINI keeps it after removing the structural margin.

Closing quotes at the start of a line, after any ASCII spaces, give the reader a clear place where the text ends. If someone types `"""Docstring"""` there, the parser can point to the unexpected word on that line. Treating the whole line as text could hide a mistyped ending and pull later settings into the string. A short piece of text containing triple double quotes is easy to write with single quotes, as in `'"""Docstring"""'`.

Two familiar punctuation marks can follow the closing quotes. With `""" + "!"`, the reader sees immediately that another string will be joined. With `""",`, a block can be one of several list items or object member values. Both forms put the punctuation next to the value it belongs to, just as they do for an ordinary quoted string.

Authors can also put a short note beside a finished Block String with `""" // note` or `""" # note`. The closing quotes show where the value ends, and the line comment runs to the end of that line. Inside the block, the same characters may belong to a script or another piece of text, so YINI keeps them.

The line break ending the opening line and the line break before the closing line are left out. YINI adds no extra line breaks. This avoids an unexpected final newline becoming part of the text, such as a command or argument. Authors can include a final LF by writing an empty content line before the closing delimiter:

```yini
cmd = b"""
  npm i

"""
```

This produces `"npm i\n"`; without the empty content line, it produces `"npm i"`. The same rule applies to multiple content lines:

| Content inside the block | Parsed value (`\n` represents one LF) |
|---|---|
| One line | `"echo first"` |
| Two lines | `"echo first\necho second"` |
| Two lines followed by an empty content line | `"echo first\necho second\n"` |

YINI does not execute or otherwise interpret the content. The application decides whether to submit it as a SQL query, run it as a script, or use it for another purpose. For scripts, the application chooses the shell or terminal interface. If needed, it converts LF to CRLF for a script file or submits each line through the terminal's input API. It can also add a final newline when the input interface requires one. Keeping the source file's line endings would not ensure that they match the target. Commands may still depend on a particular operating system or shell.

### 6.5. String Types Summary
-

### 6.6. String Concatenation

<a id="b29-string-concatenation-and-non-arithmetic-"></a>

The `+` operator joins strings without adding arithmetic or a general expression language. Requiring the first operand to be a string rules out expressions such as `1 + 2 + "3"`, which could otherwise suggest either addition or concatenation. Strict mode requires every operand to be a string for an explicit, simple contract. Lenient mode permits later scalar operands for convenience, but needs conversion rules as a result. 

When a concatenation operator touches a number's sign, the two symbols can look
like one operator. A space makes it easy to see where the signed number starts.
In lenient mode, `"a" + +42` and `"a" + -42` are valid, while `"a"++42` and
`"a"+-42` are syntax errors. A line break after the operator also separates it
from the sign. See
[§6.6 in the specification](./YINI-Specification.md#66-string-concatenation).

For example, this lenient-mode expression:

```yini
value = "1" + 2 + 3
```

produces the string `"123"`. By contrast, the following is invalid:

```yini
value = 1 + 2 + "3"
```

It produces neither `"123"` nor `"33"`; the expression does not begin with a string, and YINI defines no numeric addition. Lists and objects stay excluded because their string forms would require another set of potentially implementation-dependent choices.

### 6.7. Scalar Conversion in Lenient Concatenation

The conversion rules give permitted scalar operands one predictable spelling. 

Converting through a host-language number would look simple, but could round a large value or turn `1e3` into `1000` in one implementation while another preserves the exponent form. Normalizing the source spelling avoids that divergence. Digit separators and unnecessary plus signs are removed, and `E` is normalized to `e`, giving superficial spelling differences one portable result while preserving meaningful decimal points and exponent digits. Negative zero keeps its sign instead of being silently collapsed to positive zero.

Non-decimal integers are converted exactly to base-10 text, so their string result does not depend on preserving a YINI-specific base prefix. Implementations must perform that conversion without routing the value through a potentially lossy floating-point representation. The trade-off is that decimal normalization preserves more of the source's numeric spelling than a shortest-number formatter would, but that is preferable to implementation-dependent output.

## [7. Number Literals](./YINI-Specification.md#7-number-literals)

### 7.1. Numbers

Rejecting unnecessary leading zeros avoids competing spellings that readers may interpret differently.

Exact signed 64-bit integers and explicitly rounded binary64 floating-point
values give YINI a bounded numeric contract across languages. Larger integers
within that range require a lossless representation even when the host's usual
number type would round them. Ordinary floating-point rounding remains valid,
while overflow and rounding a nonzero value to zero produce errors in both modes.
This keeps common configuration numbers practical without letting the host
language silently determine their meaning. Concatenation retains its separate
source-spelling normalization under §6.7.

**Similar behavior:** Python also rejects nonzero decimal integer literals with leading zeros, such as `01`. YINI additionally rejects forms such as `00`, `00.5`, and `01e3`. See [Python integer literals](https://docs.python.org/3/reference/lexical_analysis.html#integer-literals).

### 7.2. Digit Separators

Underscores let authors group digits for readability. For example, a rate limit written as `1_000_000` has the same value as `1000000` and is easier to scan. Limiting underscore placement keeps the number boundary clear.

**Similar behavior:** Python and C# also use underscores to group digits without changing their value. Both permit a separator immediately after some base prefixes, although their complete placement rules differ from YINI's. See [Python numeric literals](https://docs.python.org/3/reference/lexical_analysis.html#integer-literals) and [C# integer literals](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types#integer-literals).

### 7.3. Exponent Format

Exponent notation expresses very large or small decimal values compactly. TODO: Explain any compatibility reasons behind its exact accepted spelling.

**Similar behavior:** TypeScript and Python also accept `e` or `E` followed by an optional sign and decimal digits, as in `3e4` and `2E-3`. See [ECMAScript numeric literals](https://tc39.es/ecma262/multipage/ecmascript-language-lexical-grammar.html#sec-literals-numeric-literals) and [Python floating-point literals](https://docs.python.org/3/reference/lexical_analysis.html#floating-point-literals).

### 7.4. Number Formats

YINI deliberately keeps a `0`-prefixed form for each non-decimal base: `0b`, `0o`, `0z`, and `0x`. Selected aliases offer shorter or more descriptive spellings. Octal has no extra alias. This adds notation to learn, but each form has a fixed meaning. Aliases do not change the numeric value or range.

The removed `#` hexadecimal form was compact and familiar for colors, design systems, and UI configuration, but conflicted with the comment marker. Supporting both uses required a whitespace-sensitive distinction that was workable but unnecessarily surprising.

The `hex:` alternative preserves a readable, explicit type cue without overloading a punctuation character, while `0x` remains available for authors who prefer a conventional programming-language prefix:

```yini
color1 = hex:FF0033
color2 = 0xFF0033

invalid = hex: FF0033  // No space is allowed after the prefix.
```

Using one unambiguous meaning for `#` simplifies tokenization and supports YINI's preference for predictable syntax.

Binary makes flags and bit masks easy to read. The `%` binary prefix is deprecated because it is less conventional, and `%` is commonly associated with modulo operations or percentages in programming. Preferring the explicit `0b` prefix improves readability for developers unfamiliar with number bases.

A base prefix tells the parser how to read the digits. The same signed range applies in every base, so overflow depends on the value of the literal. For example, `0xFFFFFFFFFFFFFFFF` denotes the positive integer `18446744073709551615`, which exceeds the signed maximum. An application can carry that unsigned mask as quoted text such as `"0xFFFFFFFFFFFFFFFF"` and interpret it itself. See the [numeric interpretation rules](./YINI-Specification.md#71-numbers).

**Historical note:** The `%` alias was inspired by the author's experience with assembly programming on the Commodore Amiga under AmigaOS. It offered a shorter spelling familiar from assemblers; see [vasm's Motorola syntax](https://github.com/Leffmann/vasm/blob/master/doc/syntax_mot.texi) and [ca65's binary prefix](https://cc65.github.io/doc/ca65.html#ss4.2).

Octal suits Unix file permissions.

Duodecimal supports settings for base-12 counters or educational tools; `0z10` means decimal `12`. The `A`/`B` digits follow the letter-digit pattern used in hexadecimal. The `X`/`E` aliases support another established dozenal convention. See the [Dozenal Society's digit discussion](https://dozenal.org/).

**Similar behavior:** TypeScript and Python also use `0b`, `0o`, and `0x` prefixes for binary, octal, and hexadecimal integer literals. YINI additionally defines word-based and symbolic forms. See [ECMAScript numeric literals](https://tc39.es/ecma262/multipage/ecmascript-language-lexical-grammar.html#sec-literals-numeric-literals) and [Python integer literals](https://docs.python.org/3/reference/lexical_analysis.html#integer-literals).

## [8. Boolean and Null Literals](./YINI-Specification.md#8-boolean-and-null-literals)

### 8.1. Booleans

The `yes`/`no` and `on`/`off` aliases express familiar configuration choices, such as `enabled = yes` or `logging = on`. They produce the same boolean values as `true` and `false`, in both modes. Case-insensitive matching also allows spellings such as `Yes` and `OFF` without changing their meaning. Quoted forms such as `"no"` remain strings.

### 8.2. Null Literal

YINI requires an explicit value so an omission cannot become null. This follows its preference for explicit, predictable configuration. The rule also catches this pitfall:

```yini
color = #FF9900
```

The author may intend a colour, but `#` starts a comment and leaves the assignment without a value. Earlier lenient rules accepted this as null with a warning, so an application could receive null instead of the intended colour. That implicit conversion was removed. Both modes now reject the assignment. See the [missing-value rule in the specification](./YINI-Specification.md#82-null-literal).

Write the intended value explicitly:

```yini
colourText = "#FF9900"
colourNumber = 0xFF9900
noColour = null
```

The case-insensitive `None` alias offers a familiar spelling, especially for Python users, while representing the same null value. Lowercase `null` remains the recommended spelling and the form used for JSON output and scalar-to-string conversion.

## [9. Object Literals](./YINI-Specification.md#9-object-literals)

### 9.1. Objects (using `{` and `}`)

Inline objects express a small nested group as a value without opening a new section. Requiring member separators and unique names keeps that group representable as a map.

Both YINI modes allow a trailing comma after the last inline object member. TypeScript and Python allow the same form for objects and dictionaries. In each case, the comma adds no entry. See the [YINI trailing-comma rule](./YINI-Specification.md#trailing-commas-in-lists-and-inline-objects), [ECMAScript object initializers](https://tc39.es/ecma262/multipage/ecmascript-language-expressions.html#sec-object-initializer), and [Python dictionary displays](https://docs.python.org/3/reference/expressions.html#dictionary-displays).

### 9.2. Object Member Separators

The canonical `:` follows familiar map syntax and marks entries within an object value. The reasons for lenient alternatives and canonical output are explained in [§4.3](#43-type-rules). Mixing separators inside one object is discouraged because it reduces visual consistency. See the [object member separator rules in the specification](./YINI-Specification.md#92-object-member-separators).

## [10. List Literals](./YINI-Specification.md#10-list-literals)

### 10.1. Bracketed Lists (`[...]`)

<a id="d31-why-colon-based-lists-were-removed"></a>
<a id="rejected-colon-lists"></a>

Brackets show exactly where a list begins and ends, including when it spans lines or contains nested values. A comma between two elements still separates the same values when it starts the next line.

Earlier drafts showed `[1, 2, ]` producing `[1, 2, null]` because missing values defaulted to `null` in lenient mode. Under that convention, the rule against starting a list line with a comma could help readers avoid mistaking a separator for an extra `null` element.

Earlier drafts experimented with a colon-based list shorthand. Although it saved some punctuation, it added no expressive capability beyond bracketed lists and introduced another grammar path, more edge cases, and a second mental model for the same data.

Keeping lists delimited by `[ ... ]` gives authors one recognizable list representation and keeps both the specification and parser implementations smaller and easier to maintain. The lenient assignment `items: [1, 2]` uses the same bracketed value.

Once YINI made missing values an error, it was easier to allow a trailing comma in both modes. For example, `[1, 2,]` has two elements. In `[1,,2]`, an element is missing between the commas, so both modes report an error. With a comma after each entry, you can copy, paste, or reorder lines in multiline lists and inline objects without adjusting the punctuation. See the [trailing-comma rule in the specification](./YINI-Specification.md#trailing-commas-in-lists-and-inline-objects).

**Similar behavior:** TypeScript and Python also allow a trailing comma after the last array or list element without creating another element. See [ECMAScript array initializers](https://tc39.es/ecma262/multipage/ecmascript-language-expressions.html#sec-array-initializer) and [Python list displays](https://docs.python.org/3/reference/expressions.html#list-displays).

## [11. Reserved and Future Constructs](./YINI-Specification.md#11-reserved-and-future-constructs)

### 11.1. Future / Reserved Features _(For Future Use)_

<a id="d4-future-considerations"></a>

Listing possible future constructs keeps readers from mistaking them for current syntax. --TODO: Explain which spellings, if any, are reserved now and what compatibility promise that reservation makes.--

#### 11.1.1. Anchors and Aliases

--TODO: Record the use case and the reason this feature is deferred.--

#### 11.1.2. Includes

--TODO: Confirm the intended include use cases and the authorial reason for deferring the feature.--

A form such as `@include "somefile.yini"` is a possible future feature, but it is not current YINI syntax. Any adopted design would need rules for path resolution, cycles, encoding, parser mode, duplicate names, security boundaries, and the point at which included content enters the data model.

#### 11.1.3. Date-time Type

Native date, time, and date-time values are desirable future features, but they were not considered essential for YINI's first stable release. Version 1.0.0 therefore keeps its native value model aligned with JSON and represents date and time values as strings.

Adding native types responsibly requires decisions about accepted calendars and literal syntax, local times, time-zone names and offsets, precision, normalization, validation, and round-trip preservation. Deferring the feature avoids committing version 1.0.0 to these decisions before their behavior has been designed and validated.

Date, time, and date-time types remain on YINI's post-1.0.0 roadmap, but the current specification defines no native date-time syntax or semantics.

#### Possible future annotations

Annotations such as `@deprecated` or `@experimental` could eventually attach metadata to a section or key and influence validation or semantics without changing the document's basic structure. They are possible future ideas, not current YINI syntax.

#### Possible terminology for future `@` constructs

If YINI adds more `@` constructs, the following terminology could distinguish their roles:

- **Directives or pragmas:** Parser hints that affect mode or behavior without adding document data, such as the current `@yini strict` and `@yini lenient` declarations or a possible future version declaration.
- **Preprocessing directives:** Instructions such as a possible `@include` that transform or expand the document before or during parsing.
- **Annotations:** Metadata such as possible `@deprecated` or `@experimental` markers attached to a key or section and affecting validation or semantics rather than structure.

This terminology is a design proposal and does not reserve or introduce any new syntax.

## [12. Validation Rules](./YINI-Specification.md#12-validation-rules)

### 12.1. Reserved Syntax

Reservation protects structural punctuation from acquiring unrelated meanings in ordinary values or identifiers. --TODO: Clarify the intended compatibility policy for future reserved constructs.--

#### 12.1.1. Reserved Characters

--TODO: Explain any reserved character whose purpose is not already covered in its syntax section.--

#### 12.1.2. Reserved Keywords

--TODO: Explain which keywords are reserved for a future feature and why each needs reservation now.--

### 12.2. Well-Formedness Requirements

Collecting validation requirements gives implementers a checklist across the syntax chapters. This section should restate those rules rather than introduce a different meaning for them.

#### 12.2.1. Structural Requirements

- **Declare:** Introduce an entity with a given name.
- **Define:** Specify the entity's content or initial value.

**Author's words:** *The first-wins rule was also chosen by following a common principle from programming languages: once an entity has been declared and defined (a key-value pair is seen as both a declaration and a definition in YINI), it cannot simply be redeclared without being flagged as a duplicate. On the other hand, explicitly giving an existing declaration a new definition is a different matter, but that goes a little beyond the scope of this rationale.*

---

Duplicate names force a choice: a later definition could replace, merge with, or be ignored in favor of the earlier one. Replacement or merging would let a later definition silently change a setting written above it. A YINI key-value pair both declares its key and defines its value. Following the common rule against redeclaring an already defined entity, a duplicate key does not replace the first value: lenient mode keeps the first value and warns, while strict mode rejects the duplicate. Explicit redefinition is a separate question. Duplicate sections are errors in both modes because a section may contain members and child sections, making an ignored duplicate block's boundaries and contents harder to interpret predictably.

First-wins can also surprise an author expecting an override, which is why the warning matters. Member and child-section names share a namespace so each container can become one object without collisions.


#### 12.2.2. Character Encoding

See §2.1. --TODO: Add any motivation specific to validation of malformed UTF-8.--

#### 12.2.3. Line Endings

Recognizing LF, CRLF, and CR lets files from different environments be parsed. Strict mode rejects mixed forms to make inconsistency visible; lenient mode accepts them with a warning.

These checks use the file's original line endings, so normalization cannot hide mixed forms. Characters produced by escapes belong to the value and do not count as source line endings.

#### 12.2.4. Valid Value Types

The limited set of types keeps parsed values predictable. See §4.2.

#### 12.2.5. Document Terminator

See [§3.5](#35-document-terminator).

#### 12.2.6. Escaping and String Literals

Using an explicit prefix to enable escape processing keeps backslashes literal in Raw Strings. See [§6.1, Raw Strings](#61-raw-strings-r-strings) and [§6.2, Escaped Strings](#62-escaped-strings-e-strings).

#### 12.2.7. Shortest Valid YINI Documents in Strict Mode
-

### 12.3. Lenient vs. Strict Modes

Lenient mode is the default. It keeps hand-edited files lightweight by allowing settings at the document root and making the [document terminator (`/END`)](#35-document-terminator) optional.

Strict mode requires [exactly one explicit top-level section](#1313-strict-mode) and `/END`. These checks help catch incomplete files in CI and production. Supporting both modes adds rules for authors and implementers to track.

The opening [`@yini` marker](#24-yini-marker-yini) is optional in either mode, and both modes allow trailing commas in lists and inline objects. See the specification's [mode comparison](./YINI-Specification.md#1231-table-lenient-vs-strict-mode).

--TODO: Explain the reason for each mode difference not already addressed in its syntax section.--

#### 12.3.1. Table: Lenient vs. Strict Mode
-

## [13. Implementation Rules](./YINI-Specification.md#13-implementation-rules)

### 13.1. Top-Level Sections and Document Root

A defined document root gives parsers a common abstract shape and supports consistent conversion to object-based formats.

#### 13.1.1. Lenient Mode: Orphan Members

Mounting orphan members directly beside top-level sections gives a document one shared root mapping. An implicit `base` wrapper might make orphan members easy for one API to group, but it changes the data shape and introduces a name the author did not write. The direct-root rule keeps YINI-to-JSON mapping consistent; an API may still add its own wrapper outside the YINI data model.

Because orphan members and explicit top-level sections become siblings, they share the document-root namespace. An orphan member and a top-level section with the same name must therefore be rejected instead of forcing a converter to choose whether that name denotes a scalar value or an object.

#### 13.1.2. Top-Level Section Mounting

Mounting top-level sections directly preserves their names and nesting in the parsed result. The no-skipped-level rule ensures every child has an explicit parent.

#### 13.1.3. Strict Mode

One explicit top-level section gives strict documents a visible root and rules out orphan members. See also §3.5 for the separate terminator requirement.

### 13.2. Line Handling and Whitespace

YINI accepts source files using LF, CRLF, or CR, but multiline string values always use LF for source line breaks. This gives portability priority over preserving the exact line-ending characters. Changing a file's line-ending form should not silently change its configuration values.

Source line endings are normalized before escape sequences are interpreted. This lets Escaped Strings request exact CR or CRLF characters with `\r` or `\r\n`. Normalizing those escape results would change the characters the author requested.

**Similar behavior:** Both Python and YAML convert source CRLF and CR line endings to LF. Python does this even in raw string literals, and YAML does it even in literal blocks (`|`). YINI follows the same rule. See [Python physical lines](https://docs.python.org/3/reference/lexical_analysis.html#physical-lines) and [YAML line break characters](https://yaml.org/spec/1.2.2/#54-line-break-characters).

Validation checks the original source line endings, so strict mode still rejects mixed forms. Applications decide how to use Block String content and convert line endings for the target when needed; see §6.4.

### 13.3. Value and Null Handling

See [§8.2 of the specification](./YINI-Specification.md#82-null-literal) for missing-value handling. First-wins duplicate-key handling in lenient mode avoids silently replacing an earlier setting and requires a warning. See §12.2.1.

### 13.4. Boolean Canonicalization

Mapping the accepted boolean spellings to two logical values prevents source spelling from leaking into the data model.

### 13.5. Objects

--TODO: Add implementation-specific motivation beyond the object syntax and separator decisions in §9.--

### 13.6. Lists

--TODO: Add implementation-specific motivation beyond the bracket and separator decisions in §10.--

### 13.7. String Concatenation

--TODO: Add implementation-specific motivation beyond the rules and scalar conversion in §§6.6–6.7.--

### 13.8. String Literal Types

TODO: Add implementation-specific motivation beyond the distinctions in §§6.1–6.5.

### 13.9. Comments

TODO: Add implementation-specific motivation beyond the lexical boundaries in §3.3.

### 13.10. Additional Implementation Guidance

A line number helps the author find a mistake. For an invalid escape in a
long string, a column can point directly to the backslash. A warning about an
empty file has no source text to point to.
[Diagnostic location guidance](./YINI-Specification.md#1310-additional-implementation-guidance)

Stable diagnostic categories let editors and other tools recognize the same
condition across parser updates, even if the message wording changes. A
duplicate key can keep the same category while its severity depends on the
active mode.

### 13.11. Security Considerations

Strings can carry text that requires invisible formatting characters. Making literal occurrences visible during source review helps readers see which characters are actually present without altering the string's value.  
**Similarly, for identifiers,** a tool can flag names that would match after Unicode normalization so an author can verify whether the distinction was intentional. [Specification guidance](./YINI-Specification.md#1311-security-considerations)

## [14. Compatibility and Versioning](./YINI-Specification.md#14-compatibility-and-versioning)

### 14.1. Fallback Rules

Diagnostic recovery can help an editor show further errors, but accepting an implementation-dependent rewrite of an invalid name would make the parsed data vary across parsers.

The removed lenient fallback allowed retaining or remapping illegal characters; that flexibility made the result uncertain. An invalid key or section name must not silently become a valid source name chosen by an implementation. A parser may use an internal placeholder or recovery node to continue producing diagnostics, but that recovery artifact is not valid YINI data and must be reported.

Both modes require an error diagnostic for invalid names. A parser may continue
to locate further problems, but that recovery does not make the document valid.

#### 14.1.1. Invalid Sections or Keys

Removing the former retain-or-remap fallback avoids assigning different names to
the same invalid source text. Requiring an error in both modes gives that text
one common validity outcome.

#### 14.1.2. Graceful Degradation

Continuing after an error helps an editor show several problems at once. It does
not establish that the recovered data is safe to use as valid configuration.
Keeping recovery results explicitly partial and the document invalid allows
helpful diagnostics without letting a parser's chosen repairs change what counts
as valid YINI. Warnings for defined lenient forms, such as first-wins duplicate
keys, remain separate from errors for duplicate sections and invalid syntax.

### 14.2. Versioning Strategy

Version labels signal when a format change can affect existing documents or parsers. TODO: Clarify what compatibility promises apply to the specification versus the grammar package.

A future document-level declaration such as `@yini version 1.0`, `@version 1.0`, or a shorter form such as `@ver 1.0` could make the intended language version visible. No such spelling is defined by the current specification. Choosing one would require a compatibility policy and rules for unsupported, older, and newer versions before it could become valid syntax.

### 14.3. Encoding Notes

See §§2.1 and 2.3. TODO: Add compatibility reasoning specific to BOM and shebang handling.

#### 14.3.1 Required Encoding

See §2.1. TODO: Explain any compatibility consequences of rejecting non-UTF-8 input.

#### 14.3.2 Byte Order Mark (BOM)

Accepting an initial UTF-8 BOM as an option helps interoperability with tools that emit one, while keeping BOM-free UTF-8 the preferred form.

**Similar behavior:** XML 1.0 also treats an initial UTF-8 BOM as an encoding signature rather than document content. See [XML 1.0, §4.3.3](https://www.w3.org/TR/xml/#charencoding).

#### 14.3.3 Shebang Line (Optional)

The primary motivation for supporting shebangs is explained in [§2.3](#rationale-23-optional-shebang).

The shebang also interacts with encoding and platform behavior. YINI parsers may accept a UTF-8 BOM before it, but authors who intend a document to be executed directly should omit the BOM because external tools or operating systems may require `#!` to be the first bytes of the file.

YINI's rules govern parser recognition only. They do not require an operating system or other external program to recognize or act upon the shebang.

### 14.4. JSON Compatibility

Object-like structure and the shared scalar types make JSON a useful interchange target. A broad promise of lossless conversion would be attractive, but a converter may lose numeric precision and JSON has no place for comments, markers, or the terminator. Converting JSON back also requires choices about sections versus inline objects and about values or names YINI can represent. The qualified claim promises equivalent parsed data only where the converter can preserve it; a YINI identifier's text should become the same JSON object key in that case.

## [15. Examples](./YINI-Specification.md#15-examples)

### 15.1. Minimal Example
-

### 15.2. Realistic Config Use Cases
-

#### 15.2.1. User Preferences Configuration
-

#### 15.2.2. Application Settings with Sections
-

#### 15.2.3. Script Metadata
-

#### 15.2.4. Feature Flags
-

#### 15.2.5. Feature Toggles with Alternative Syntax
-

### 15.3. Examples of YINI → JSON Mapping

The examples illustrate the qualified data-model relationship explained in [§14.4](#144-json-compatibility).

#### 15.3.1. Simple Flat Structure to JSON
-

#### 15.3.2. Nested Sections (multiple levels) to JSON
-

#### 15.3.3. Lists (Arrays) to JSON
-

#### 15.3.4. Nulls and Booleans to JSON
-

### 15.4. Examples of JSON → YINI Mapping

See [§14.4](#144-json-compatibility).

#### 15.4.1. Simple JSON Object to YINI
-

#### 15.4.2. Nested JSON Objects to YINI
-

#### 15.4.3. JSON Array to YINI
-

### 15.5. Large-Scale Real-World Configuration Example A: Corporate SaaS Platform
-

### 15.6. Large-Scale Real-World Configuration Example B: High-Security Distributed Control System
-

### 15.7. Large-Scale Real-World Configuration Example C: Industrial Monitoring & Automation Platform
-

## [16. Appendices and Reserved Areas](./YINI-Specification.md#16-appendices-and-reserved-areas)

### 16.1. License
-

### 16.2. Acknowledgments

See [Acknowledgments](#acknowledgments).

### 16.3. Author(s)
-

### 16.4. Spec Changes

This section records changes to the specification rather than introducing additional design rationale.

Archiving earlier entries in [Specification change history](./Docs/SPEC-HISTORY.md) keeps the specification shorter while preserving its history.

### 16.5. Formal Grammar

The maintained ANTLR4 grammar is stored separately in the repository's [`Grammar-ANTLR4/`](./Grammar-ANTLR4/) directory. Keeping the grammar in dedicated source files avoids duplicating a long implementation artifact in the prose specification and allows grammar tooling to consume it directly. The grammar accompanying YINI Specification 1.0.0-RC.7 is version 1.4.0-RC.1.

Keeping validation separate lets the same grammar recognize syntax in both
modes. The parser can then give a specific message when a recognized form
violates a rule, such as a colon used for a section assignment in strict mode.
The specification defines which forms are valid. [Formal grammar and validation](./YINI-Specification.md#165-formal-grammar)

### 16.6. Common Mistakes and Pitfalls

The specification's examples illustrate consequences of decisions explained under the corresponding syntax sections above.

### 16.7. 🧾 Unicode Whitespace Characters

The appendix is an informational character reference. It does not extend the set of characters accepted as YINI syntactic whitespace or line endings.

---

## Historical and Rejected Alternatives

<a id="d3-rejected-ideas-or-alternatives"></a>

Rejected ideas are documented beside the current feature they affected, so readers can compare the alternative directly with the adopted rule:

- [Earlier section-marker choices](#section-marker-history)
- [`#` as hexadecimal notation](#rejected-hash-hex)
- [Hyper Strings (H-Strings)](#rejected-h-strings)
- [Colon-based lists](#rejected-colon-lists)

These decisions reflect a recurring preference for one clear representation over multiple overlapping forms. Features were removed when their convenience did not justify additional grammar, normalization rules, ambiguity, or implementation burden.

---

<a id="d-reflections-and-acknowledgments"></a>
<a id="d2-acknowledgments--special-thanks"></a>

## Acknowledgments

Parts of the YINI specification and its rationale have benefited from feedback and insights shared by users in the broader community. Thanks go to readers and contributors on Reddit, Medium, and other platforms, including anyone unintentionally omitted here.

Special thanks to:

- User _jaskij_ (Reddit), for feedback during v1.0.0 Beta 6 concerning special characters, Unicode handling, and indentation of nested sections for readability.
- David Demelier (_markand67_), for discussions and feedback during v1.0.0 Beta 3–4 concerning the `/END` terminator, `#` comment syntax, and related design choices.
- User _zanfar_ (Reddit), for feedback concerning `#`.
- User _lelanthran_ (Reddit), for feedback concerning `#`.
- User _saxbophone_ (Reddit), for feedback concerning `#`.
- User _JoshYx_ (Reddit), for raising concerns about forms such as `###`.
- User _tonyp7_ (Reddit), for support and encouragement.
- User _cat_in_the_wall_ (Reddit), for support and encouragement.
- Everyone else who contributed feedback, testing, discussion, or encouragement.

<a id="d1-summary"></a>

YINI aims to make structured configuration easier to read, maintain, validate, and integrate into tooling. It was also created for the enjoyment of exploring how minimalism, clarity, and useful structure can coexist. Feedback, testing, contributions, and adoption across the ecosystem are welcome.

---

**^YINI ≡**

> A clear, structured, and human-friendly configuration format.

[yini-lang.org](https://yini-lang.org/?utm_source=github&utm_campaign=yini_spec&utm_content=doc_footer&utm_medium=referral) · [YINI-lang on GitHub](https://github.com/YINI-lang)
