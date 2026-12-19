# Other

**Other** is a syntax-error-required esoteric programming language. Try it in the [live playground](https://niklas-h1y.github.io/Other/).

## Compiler rules

- **Every `.other` file must contain at least one syntax error.** The requirement is checked independently for each file, not across the project. A clean file causes compilation to fail, even if another file contains syntax errors.
- A file may contain more than one syntax error. Each malformed line is logged and skipped; valid lines in the active file continue executing.
- Runtime errors are separate from syntax errors and do not count toward the one-error requirement.
- Valid lines execute in a shared scope, so variables declared with `let` or `const` remain available to later lines.
- The playground reports the percentage of executable lines with syntax errors across the project.
- The self-hosting interpreter demo interprets a small language with `PRINT`, `LET`, and `ADD`.

## Repository workspace

The playground uses a GitHub-inspired repository layout with a file explorer, editor, execution log, and **Files / Pages / Online** tabs.

- Create and edit project files in the browser.
- Save an entire project to the **Online** tab using Supabase.
- Load saved projects back into the editor.
- Supabase is used for project persistence only. Compilation and execution happen locally in the browser.
- Project data is private to the signed-in account through Supabase Row Level Security.

Files ending in `.other` use the Other compiler. **Every `.other` source file must independently contain at least one syntax error**; this rule does not apply to `.ts`, `.js`, or `.html` files. HTML pages must remain valid to render correctly. TypeScript (`.ts`) files are compiled and type-checked in the browser with the official TypeScript 5.8.3 compiler; the generated JavaScript runs in a sandboxed iframe. JavaScript (`.js`) files can also run in that sandbox. HTML files can be edited and previewed in an isolated browser frame. The Pages tab lists local HTML files, with `index.html` treated as the home page. The Online tab separately lists publicly published HTML pages and private saved projects. Sign in, add an `index.html`, and use **Publish website** to publish the project's HTML pages. Published sites are stored separately from private projects in Supabase and are publicly readable; `.other`, `.ts`, and `.js` source files are not included. Share links use query parameters such as `?site=my-site-abc123&page=index.html`, so each page can be opened directly. Publishing is explicit; saving a project does not make it public.

## Security reminder

**Do not put personal details, passwords, private information, API keys, or sensitive files in a repository or saved project.** Treat online projects as content you may expose or share. Never commit secrets.

The browser uses the Supabase project URL and publishable key. It does not contain a database password or service-role key.

HTML previews execute in a sandboxed iframe. The browser's JavaScript engine is still the bootstrap runtime; the self-hosted interpreter is a prototype, not yet a standalone native compiler. Comments begin with `//`.

Part of the esolang trilogy: *Nothing*, *Unnecessary*, and *Other*. If it works, it probably doesn't belong here.
