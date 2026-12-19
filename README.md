# Other

**Other** is a bug-required esoteric programming language. Try it in the [live playground](https://niklas-h1y.github.io/Other/).

## Language rules

- **No bugs = fatal error.** If every executable line completes without a runtime error, compilation is rejected: `CompilationError: 0 bugs found. Code is too clean to compile!`
- **Bugs unlock execution.** The compiler evaluates each non-empty, non-comment line as JavaScript. A line that throws a runtime error is logged as an approved bug and skipped; later lines still run.
- **Print the survivors.** Use `print(value)` to write output to the console. Each line is evaluated independently, so declarations do not carry over to later lines.
- **Unnecessary ratio.** The playground reports the percentage of executable lines that crashed. Aim for 50% or more. It is a metric, not a requirement.

Comments begin with `//`. The playground is a single self-contained `index.html` with no external dependencies; GitHub Pages can serve it directly.

Part of the esolang trilogy: *Nothing*, *Unnecessary*, and *Other*. If it works, it probably doesn't belong here.
