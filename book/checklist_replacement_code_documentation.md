# Code Documentation

Code documentation can come in many forms, from inline comments to fully formatted docstrings,
they should contain necessary information to help future developers understand the code you have written.
Be mindful that we can have too much documentation and inline code comments should be use sparingly!
Documentation inside the code should not repeat things that are documented elsewhere, for example in the README file.

For more in-depth information on code documentation, see the [code documentation chapter][code-doc-chapter]

## Minimum Standards

### Function and Classes Documentation

All functions and classes should have sufficient documentation in docstrings.
The specific style of these can be an individual or team preference,
but should follow [PEP standards][pep-standard] or [Roxygen2 format][roxygen-link] for R.

Good function and class documentation reduces the need to clutter the code with comments and ensures you cover the most important information.
Always document what a function or class takes in as its inputs, what it does,
and what output it produces. If you can, provide an example of use.

### Inline Code Comments

Inline code comments should be used sparingly and should only tell you **why** the code does something, **not** how.
The how should be explained by the code its self.
More in depth explanations should instead be stored in the project documentation (LINK TO PROJECT DOCS LIST?)

[code-doc-chapter]: ./code_documentation.md
[pep-standard]: https://peps.python.org/pep-0257/
[roxygen-link]: https://roxygen2.r-lib.org/
