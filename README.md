# Other

**Other** is a syntax-error-required esoteric programming language. Try it in the [live playground](https://niklas-h1y.github.io/Other/).

## Language rules

- **No syntax errors = fatal error.** If every executable line is syntactically valid, compilation is rejected: `CompilationError: 0 syntax errors found. Code is too clean to compile!`
- **At least one syntax error = successful compilation.** The compiler checks each non-empty, non-comment line as JavaScript. Lines with syntax errors are logged and skipped; valid lines still execute.
- **Persistent program scope.** Valid lines execute in one shared scope, so variables declared with `let` or `const` remain available to later lines. Runtime errors are logged separately and do not stop subsequent lines.
- **Self-hosting interpreter prototype.** Choose **Load Self-Hosting Demo** in the playground. It loads an interpreter implemented in Other's JavaScript-compatible source. That interpreter reads a small native Other language with `PRINT`, `LET`, and `ADD` instructions, skips invalid instructions, and requires at least one syntax error in the interpreted program too.
- **Unnecessary ratio.** The playground reports the percentage of executable lines with syntax errors. Aim for 50% or more for the bonus.

## Cloud workspace

The playground includes a GitHub-style repository explorer backed by Supabase:

- Create an account with your email and a password, or sign in to an existing account.
- Create, open, edit, save, refresh, and delete `.other` files.
- Saved files are private to the account that owns them.
- Compilation and execution happen in the browser; saving a file does not automatically execute it.
- The database uses row-level security. The browser only contains the Supabase project URL and publishable key; no database password or service-role key is shipped to the client.

The app loads `@supabase/supabase-js` from the esm.sh CDN. It remains a single HTML file with no build step, but requires an internet connection for Supabase and the client library.

The browser's JavaScript engine is still the bootstrap runtime; this is a self-hosted interpreter prototype, not yet a standalone native compiler. Comments begin with `//`.

Part of the esolang trilogy: *Nothing*, *Unnecessary*, and *Other*. If it works, it probably doesn't belong here.
