# Other

**Other** is a syntax-error-required esoteric programming language. Try it in the [live playground](https://niklas-h1y.github.io/Other/).

## Language rules

- **No syntax errors = fatal error.** If every executable line is syntactically valid, compilation is rejected: `CompilationError: 0 syntax errors found. Code is too clean to compile!`
- **At least one syntax error = successful compilation.** The compiler checks each non-empty, non-comment line as JavaScript. Lines with syntax errors are logged and skipped; valid lines still execute.
- **Persistent program scope.** Valid lines execute in one shared scope, so variables declared with `let` or `const` remain available to later lines. Runtime errors are logged separately and do not stop subsequent lines.
- **Self-hosting interpreter prototype.** Choose **Load Self-Hosting Demo** in the playground. It loads an interpreter implemented in Other's JavaScript-compatible source. That interpreter reads a small native Other language with `PRINT`, `LET`, and `ADD` instructions, skips invalid instructions, and requires at least one syntax error in the interpreted program too.
- **Unnecessary ratio.** The playground reports the percentage of executable lines with syntax errors. Aim for 50% or more for the bonus.

The browser's JavaScript engine is still the bootstrap runtime; this is a self-hosted interpreter prototype, not yet a standalone native compiler. Comments begin with `//`. The playground is a single self-contained `index.html` with no external dependencies.

Part of the esolang trilogy: *Nothing*, *Unnecessary*, and *Other*. If it works, it probably doesn't belong here.
