# YINI Specification Change History

This file records changes to earlier versions of the YINI specification. Entries describe the specification at the time of each version. The current [YINI specification](../YINI-Specification.md) defines the language rules.

For the three most recent version groups, see [§16.4, Spec Changes](../YINI-Specification.md#164-spec-changes).


Date format: YYYY-MM-DD

---

## v1.0.0 RC 5, 2026-04-09
- **Changed:** The document terminator (`/END`) is now required in strict mode and remains optional in lenient mode.
- **Clarified:** Updated the specification text, validation rules, and strict/lenient mode table to reflect that strict mode requires `/END` at the end of the document.
- **Clarified:** Clarified whitespace rules for section headers: repeated/basic section headers do not require a space before the section name, while numeric shorthand headers (such as `^7`) do.
- **Clarified:** Defined top-level structure rules for lenient and strict mode. In RC5, lenient-mode orphan members could be exposed at the root or under an implicit base section; strict mode required exactly one explicit top-level section. The implementation-dependent lenient mapping was superseded by the standardized document-root mapping in RC6.
- **Updated:** Added a third large real-world configuration example (C) for parsing in strict mode.
  - See Section **15.7**.
  - The full YINI and JSON versions of these examples are also included under\
    [Large-Scale Real-World Configuration Examples](../Examples/Large-Scale%20Real-World%20Configuration%20Examples).

---

## v1.0.0 RC 4, 2026-03-29
- **Removed:** Support for colon-based list syntax (`key: value1, value2` and multi-line `key:` list form).
- **Clarified:** Lists in YINI are defined only with `=` and square brackets `[ ... ]`.
- **Rationale:** The colon-list syntax added convenience but did not add core expressive power, and its removal improves clarity, predictability, and grammar simplicity.
- **Changed:** Removed support for the additional alternative section marker `€`, due to no clear practical benefit compared to the existing markers.
- **Clarified:** The supported section markers are now explicitly `^` (primary), `§`, and `<`.
- **Fixed:** Corrected an error in Example 15.1.
- **Updated:** Added two large real-world configuration examples (A and B), featuring nested inline objects, lists, and complex structures.
  - See Sections **15.5** and **15.6**.
  - The full YINI and JSON versions of these examples are also included under\
    [Large-Scale Real-World Configuration Examples](../Examples/Large-Scale%20Real-World%20Configuration%20Examples).
- **Clarified:** Added clarifying bullets to Sections 1.2 and 1.4.
- **Fixed:** Fixed a few typos and made various minor wording and consistency improvements.

---

## v1.0.0 RC 3, 2025-09-01
- The specification has been revised to clarify that the document terminator `/END` is no longer a mandatory requirement in strict mode. The terminator is now defined as optional in both lenient and strict parsing modes. Implementing parsers MAY optionally provide an option to require this in both lenient and strict mode.

---

## v1.0.0 RC 2, 2025-08-11
- Added case-insensitive support for digits `A` (10) and `B` (11) as alternative syntax in duodecimal (base-12) notation.

---

## v1.0.0 RC 1, 2025-07-26
- Added support for YINI marker `@yini`, section 2.4, "YINI Marker (`@yini`)".
- Discontinued alternative marker character `~` (visually ambiguous) in favor of `<`.
- Promoted the section markers `§` and `€` to "Experimental" from only being "Reserved".
- Dropped the use of `=` in object literals, objects now use `:` (similar as to JSON, etc).

---

## v1.0.0 Beta 7, 2025-06-12
- Clarified where special/control characters (U+0000–U+001F) are allowed in Backticked Identifiers, Raw Strings, Classic Strings, and Triple-Quoted Strings. These characters are now disallowed in Backticked Identifiers and Classic Strings unless they are escaped, with exceptions for TAB and SPACE in the latter.
- Updated Hyper Strings to support <Unicode-WS> for indentation and whitespace normalization.
- Added table of all "Unicode Whitespace Characters" in <Unicode-WS>.
- Added support for Triple-quoted strings with the prefix `C`, which interprets escape codes. Additionally, they can optionally be prefixed with `R` but this is not required since they are Raw by default.
- Added "`base`"  as an alternative name for the implicit root section, in addition to the previously suggested "`root`".
- Changed policy in 14.1, "Fallback Rules" to keep invalid key names or section headers as-is.
- Added note about optional "Abort Sensitivity Levels" in parsing.
- Added a couple of sections in future:
  * 10.1.1, "Short-hand Section Marker"
  * 10.1.2, "Inline Objects"
- Updated section heading rule:
  * Section heading markers (`^`, `~`, or `§`) may be repeated up to six times to indicate levels 1–6. 
  * Beyond level 6, numeric shorthand MUST be used (see Section 5.3.1).
- Added support for objects (`{ ... }`). 
- Changed handling of trailing comma to:
  - A missing value (empty value) for a **section-top-level** key-value assignment and that is not inside `[ ]` or `{ }`) is equivalent to `Null`.
  - A missing **last element/member** inside `[ ... ]` or `{ ... }` is always considered a trailing comma and does not produce a null value/element (the comma is ignored).

---

## v1.0.0 Beta 6, 2025-05-20
- Reworked the use of `#` **based on feedback**: it is no longer a section marker and is now used exclusively as a comment symbol (more in line with formats like classic INI, Bash, etc).
  * **(An important caveat):** comments starting with `#` MUST be followed by a space or tab.
  * This requirement prevents clashes with hex-like values. Using `#` for hex numbers (e.g., `#FF0033`) is a deliberate design choice and compromise to align with conventions found in CSS (for color) and similar contexts. For example: `#FF0033` is a hex value, whereas `# FF0033` is treated as a comment.
- Due to the change where `#` is no longer used as a section marker, the tilde (`~`) was initially considered as the new default. However, multiple tildes on a line tend to visually blend together. In the end, the caret (`^`) was chosen instead for its clarity, visual distinctiveness, and compatibility with the 7-bit ASCII range.
- Added support for full line comment using `;` and disable line using `--`.
- Added section 16.6, "Appendix C – Common Mistakes and Pitfalls".

---

## v1.0.0 Beta 5, 2025-05-13
- Added new section 16.2, "Acknowledgments".
- Changed the default mode (after feedback of not requiring the /END) to non-stict (lenient) from Strict-mode:
  * Thus the "Document Terminator" is now only optional.
  * Renamed section name to 12.3, "Lenient vs. Strict Modes".
- Added tab as illegal character in backticked identifiers.
- Deprecated `>` for use as section marker, due to its tendency to be confused with quoting syntax in forums, emails, and messaging platforms, etc.
- Added missing escape codes in strings (matching those from C/C++), with one exception: YINI uses `\OOO` instead of `\oOOO` for octal values, as the `o` clearly indicates that an octal sequence follows, whereas the C-style form does not.
- Reserved `{ }` for future syntax (inline objects).
- Renamed the term "Phrased identifiers" to "Backticked identifiers", it's simpler.
– Removed support (after feedback by user JoshYx at Reddit) for the alternative document terminator `###`. Although it was intended as a shorter, a one character shorter alternative to `/END`, it contradicted YINI's core principle of simplicity. Its presence risked confusing users unfamiliar with YINI's syntax and ultimately undermined clarity.

---

## v1.0.0 Beta 4, 2025-04-27
- Fixed an issue with very short YINI files in the grammar: both members and sections are now explicitly optional. 

---

## v1.0.0 Beta 3, 2025-04-25
- Reworked and reordered large sections, with an updated Table of Contents.
- Reworded many sections for clarity.
- Included the Changelog section (moved from About document).
- Added new sections "Advanced Constructs", "Validation Rules", "Compatibility and Versioning", "Appendices and Reserved Areas"  to enhance specification completeness.
- Readded "Terminology" section.
- Added a handfull of examples into section "Realistic Config Use Cases".

---

## v1.0.0 Beta 2, 2025-04-23
- Added (new) support for triple-quoted strings (`"""`).
- Added support for alternative hexadecimal literals using `#`.
- Added support for binary literals using `%`.
- Reintroduced support for the alternative terminator marker `###`.
- Clarified list handling in the "Values & Native Types" section.
- Added a syntax summary section to improve clarity.
- Added a section detailing items and items in lists.

---

## v1.0.0 Beta 1, 2025-04-19
- Removed `###` as an alternative document terminator, leaving `/END` as the terminator.
- Added the `\0` escape sequence for classic strings.
- Clarified bracketed lists and trailing commas, and added an example of nested lists using the colon notation.
- Added a versioning section and updated the full configuration example.

---

## v1.0.0 Alpha 3, 2024-10-14
- Added a table of contents and reorganized the specification sections.
- During later updates under the Alpha 3 heading, renamed pure strings to raw strings.
- Later added backtick-enclosed phrase identifiers for keys and sections.
- Later required at least one space or tab between the last `#` section marker and the identifier.

---

## 1.0.0 Alpha 2, 2024-10-09
- Continued development of the early YINI specification. Later updates under the Alpha 2 heading described pure, hyper, and classic strings.

---

## v1.0 Alpha, 2024-10-08

- First "proper" public release.
- Described sections, key-value pairs, lists, strings, numbers, booleans, and null values.

---

## Version `miniCONFIG`, 2024-10-01 - 2024-10-02
- Renamed the draft from `MINI` to `miniCONFIG` and continued developing its sections, members, and value types. The specification was renamed to YINI on 2024-10-02.

---

## Version `MINI`, 2024-09-25 - 2024-10-01
The spec started with the name of `MINI`, first draft as a stub was made 2024-09-25. With multiple updates, the last on 2024-10-01.

---
