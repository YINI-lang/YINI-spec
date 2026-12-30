# YINI Grammar Test Samples

These files are parser and validator fixtures, not tutorial examples.

The `Valid` directories contain inputs that should parse for the named mode.
Some valid samples intentionally rely on behavior that should produce a warning,
such as lenient duplicate keys where the first definition wins, or a document
declaring `@yini lenient` that satisfies all strict-mode requirements.

The `Invalid` directories contain focused negative fixtures. Each invalid file
starts with a short comment naming the rule being tested and whether the primary
failure is lexical, syntactic, or semantic.

Grammar recognition alone does not validate semantic fixtures. In particular,
numeric bounds and rounding, invalid escape sequences, marker positions, and
recovery-result validity must be checked by the implementing parser or validator.
The mode-declaration mismatch fixtures are also semantic. A document declaring
`@yini strict` is invalid when parsed in lenient mode. A document declaring
`@yini lenient` produces a warning when parsed in strict mode, but is valid if it
satisfies all strict-mode content and structural requirements. The declaration
does not change the active parsing mode. See Section 2.4.1 of the specification.
The duplicate-section fixtures are semantic errors in both modes; duplicate-key
handling remains mode-specific.
The same applies to line endings inside skipped block comments and the position
of shebang-like comments.
Leading numeric signs are separate tokens. Host validation must reject whitespace
or comments between a sign and its number, and include the sign when validating
the numeric value or normalizing its source spelling. Numeric concatenation
operands remain invalid in strict mode even when grammar recognition succeeds.
In lenient mode, the parser must also check that a space, tab, or line break
outside a comment separates the concatenation operator from a numeric sign.
Block Strings accept `b` or `B`, or `block` in any capitalization, such as `BLOCK`,
`Block`, or `bLoCk`. All spellings have the same behavior and preserve the case of
the content. The former `command` prefix is invalid in both modes. The Block String
fixtures cover these spellings, literal content, and string concatenation.
For Block Strings, the host validator must also check structural indentation
and the original closing line. After the closing quotes and any ASCII spaces
or tabs, the line may end, take a `//` or `#` line comment, or continue with
a legal `+` or `,`. A `/* ... */` comment may follow that punctuation.
The `Block-String-Delimiter-Whitespace.yini` fixtures include ASCII spaces
and tabs after both delimiters and on a content line.
The lexer recognizes the multiline token. The host performs the value and
closing-line checks.
The numeric-boundary and recovery fixtures cover both lenient and strict mode.

Null literals accept `null` and `None` in any casing. Every assignment needs
an explicit value in both modes. The null fixtures cover aliases, quoted
strings, keyword-shaped keys, and missing or comment-only values.
Empty leaf sections are valid in both modes. The host validator checks
whether to emit the recommended warning.

General escaped-string fixtures use `E`/`e`. The `Classic-Aliases.yini` fixtures
explicitly cover the deprecated `C`/`c` aliases for both single-line and
triple-quoted forms in each parsing mode.

The grammar recognizes both assignment separators. The host validator enforces
the mode rules. The lenient `Assignment-Separators.yini` fixture includes compact
assignments to the key `hex` and hexadecimal literals in value positions. The
host validates the entire numeric spelling and the adjacency of its tokens,
including an explicit exponent sign or the `hex:` prefix. The strict
`Invalid-Colon-Assignment.yini` fixture checks strict rejection.

User-facing examples live in `../../Examples/`.
