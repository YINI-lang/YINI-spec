# About the YINI Format

YINI is a human-readable configuration and settings file format (similar but not identical to INI files) for computer software that consists of plain text with a very simple structure and notation, consisting of Key–Value pairs, grouped into sections.

`YINI` (also `yINI`, `Yini` or `yini`)
## So, what is special about YINI?
In YINI:
- Strings are enclosed by either single quotes `'` or double quotes `"`, depending on your preference.
- Triple-quoted strings (enclosed in `"""`) are supported. For example:
  ```yini
  description = """This is a multi-line
  string in YINI format."""
  ```
- Root-level and section-level **key-value** pairs canonically use `=`. See the [separator rules](../YINI-Specification.md#43-type-rules) for the lenient alternative.
  
## Links
* **Specification:**
The actual YINI Specification can be found here: **[YINI spec](<../YINI-Specification.md>)**.

* **Grammar:**
This repository includes a YINI grammar defined using ANTLR 4, which closely follows the YINI specification. You can find the lexer and parser here: **[Lexer](<../Grammar-ANTLR4/YiniLexer.g4>)** and **[Parser](<../Grammar-ANTLR4/YiniParser.g4>)**.

* **Contributing:**
Feedback, bug reports, suggestions, and code contributions are welcome! Head over to **[Docs/Contributing](https://github.com/YINI-lang/YINI-spec/blob/develop/Docs/Contributing.md)**

## Author 🤓
Marko K. Seppänen has been programming since the mid-1980s, starting with BASIC, C, and assembly language, and later exploring a wide range of programming languages and paradigms.

He holds a Master's degree in Software Engineering and Technology, with a focus on Programming Languages, from Chalmers University of Technology (Gothenburg, Sweden).

He has over nine years of professional software development experience, primarily in consulting, having worked with companies such as Volvo Technology, Scale AI, and Plejd, as well as companies in the SaaS, FinTech, and CleanTech sectors.

His professional expertise includes full-stack development, software engineering, and developer tooling, particularly using TypeScript, JavaScript, Python, and PHP. He is the creator and maintainer of YINI.

## Trivia
### The Name
In the beginning, `YINI` was known by its working name `MINI`, which later evolved into `MINI-CONFIG` / `miniCONFIG` standing for Minimalistic INI Configuration Object Notation File. Initially, the "M" in `MINI` represented Marko (after the author), but this was later changed to represent **Minimalistic**. As the specification matured beyond the draft stage, it was renamed to simply `YINI`, which come from **Yet another INI** (to keep it simple).

---

## License
This project is licensed under the Apache License 2.0.

---

**^YINI ≡**  
> A simple, structured, and human-friendly configuration format.  

[yini-lang.org](https://yini-lang.org/?utm_source=github&utm_campaign=yini_spec&utm_content=doc_footer&utm_medium=referral) · [YINI-lang on GitHub](https://github.com/YINI-lang)  
