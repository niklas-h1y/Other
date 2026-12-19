# Other

**Other** is a syntax-error-required esoteric programming language. Try it in the [live playground](https://niklas-h1y.github.io/Other/).

## Language rules

- **No syntax errors = fatal error.** If every executable line is syntactically valid, compilation is rejected: `CompilationError: 0 syntax errors found. Code is too clean to compile!`
- **At least one syntax error = successful compilation.** The compiler checks each non-empty, non-comment line as JavaScript. Lines with syntax errors are logged and skipped; valid lines still execute.
- **Runtime errors are not syntax errors.** A valid line that throws at runtime is logged separately and skipped; execution continues.
- **Print the survivors.** Use `print(value)` to write output to the console. Each line is evaluated independently, so declarations do not carry over to later lines.
- **Unnecessary ratio.** The playground reports the percentage of executable lines with syntax errors. Aim for 50% or more for the bonus.

Comments begin with `//`. The playground is a single self-contained `index.html` with no external dependencies; GitHub Pages can serve it directly.

Part of the esolang trilogy: *Nothing*, *Unnecessary*, and *Other*. If it works, it probably doesn't belong here.
