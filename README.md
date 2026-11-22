# Ultimate Regex List 🔎

A curated, up-to-date reference for **Regular Expressions** — covering modern regex engines (RE2, Rust `regex`, PCRE2, ECMAScript `/v` `unicodeSets`, Python `re`/`regex`), ReDoS security, `ripgrep` code search, testing/debugging tools, and AI coding agent workflows.

> **For AI Coding Agents:** Read [`AGENTS.md`](./AGENTS.md) first for engine-selection rules, ReDoS prevention, string-escaping pitfalls, `ripgrep` tips, and mandatory test-case checklists.

## Table of Contents

- [Regex Engines Compared](#regex-engines-compared)
- [Modern Standards & Features (2025–2026)](#modern-standards--features-20252026)
- [Security: Preventing ReDoS](#security-preventing-redos)
- [Tools, Debuggers & MCP Servers](#tools-debuggers--mcp-servers)
- [When NOT to Use Regex](#when-not-to-use-regex)
- [Contributing](#contributing)
- [License](#license)

---

## Regex Engines Compared

Choosing the right engine determines whether your pattern runs in guaranteed linear time $O(n)$ or risks catastrophic backtracking ([Engine Comparison](https://en.wikipedia.org/wiki/Comparison_of_regular_expression_engines), [Regex Engines Compared](https://newatlantisstudios.com/blog/regex-engines-compared/)).

| Engine / Library | Algorithm | Worst-Case Time | Lookaround & Backrefs | Best Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **RE2** (Google C++) | Thompson NFA / DFA | Linear $O(n)$ | No lookaround, no backrefs | Untrusted user input, log filtering ([Top 10 Engines](https://liu-111.medium.com/top-10-regex-engines-and-tools-7fc5eaf8aa2f)) |
| **Rust `regex` crate** | Finite automata + literal prefilter | Linear $O(n)$ | No lookaround, no backrefs | High-throughput search, `ripgrep` default ([ripgrep](https://github.com/burntsushi/ripgrep)) |
| **Go `regexp`** | RE2-style NFA | Linear $O(n)$ | No lookaround, no backrefs | Safe backend validation in Go ([Regex Engines Compared](https://newatlantisstudios.com/blog/regex-engines-compared/)) |
| **Vectorscan / Hyperscan** | Hybrid automata (SIMD) | Multi-pattern stream | Limited | Matching thousands of patterns in one pass ([Top 10 Engines](https://liu-111.medium.com/top-10-regex-engines-and-tools-7fc5eaf8aa2f)) |
| **PCRE2 (10.49+)** | Backtracking + JIT / DFA option | Exponential (unless atomic/JIT) | Full lookaround, recursion, atomic groups | Rich syntax when patterns are trusted ([Top 10 Engines](https://liu-111.medium.com/top-10-regex-engines-and-tools-7fc5eaf8aa2f)) |
| **Python `re` / `regex`** | Backtracking (`regex` adds atomic groups) | Exponential in `re` | Full (`regex` adds possessive/Unicode props) | Scripts; prefer `regex` module for complex Unicode/safety ([Top 10 Engines](https://liu-111.medium.com/top-10-regex-engines-and-tools-7fc5eaf8aa2f)) |
| **ECMAScript (JS/TS)** | Backtracking | Exponential (watch nested quantifiers) | Lookahead + lookbehind (ES2018+) | Browser/Node.js; always use `/u` or `/v` flag ([MDN RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp)) |

---

## Modern Standards & Features (2025–2026)

- **JavaScript `/v` Flag (`unicodeSets`):** Upgrades `/u` with set operations (`&&` intersection, `--` difference), nested character classes, and properties of strings like `\p{RGI_Emoji}` ([MDN `unicodeSets`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicodeSets), [V8 Blog](https://v8.dev/features/regexp-v-flag), [TC39 Proposal](https://github.com/tc39/proposal-regexp-v-flag)).
  - Enforce `/u` or `/v` in JS/TS projects with ESLint's [`require-unicode-regexp`](https://eslint.org/docs/latest/rules/require-unicode-regexp) rule.
- **Python `regex` Module:** Near drop-in replacement for `re` supporting possessive quantifiers (`++`, `*+`), atomic groups (`(?>...)`), and full Unicode properties ([Top 10 Engines](https://liu-111.medium.com/top-10-regex-engines-and-tools-7fc5eaf8aa2f)).
- **Codebase Search with `ripgrep` (`rg`):** Uses Rust's linear-time `regex` engine by default with full Unicode support and `.gitignore` filtering, plus optional `--pcre2` when lookaround or backreferences are needed ([ripgrep](https://github.com/burntsushi/ripgrep)).

---

## Security: Preventing ReDoS

**Regular Expression Denial of Service (ReDoS)** occurs when a backtracking engine evaluates a pattern with ambiguous repetition (e.g., nested quantifiers like `(a+)+` or overlapping alternations) against a non-matching adversarial string ([HackTricks ReDoS](https://hacktricks.wiki/en/pentesting-web/regular-expression-denial-of-service-redos.html), [OWASP ASVS / CIS-16 Guidance](https://nhimg.org/faq/how-should-developers-write-regular-expressions-to-avoid-redos-in-user-controlle/)).

- **Prefer linear-time engines** (RE2, Rust `regex`, Go `regexp`) for any user-controlled input ([OWASP ASVS Guidance](https://nhimg.org/faq/how-should-developers-write-regular-expressions-to-avoid-redos-in-user-controlle/)).
- **Avoid nested quantifiers** over overlapping character classes and anchor validation patterns with `^` / `$` (or `\A` / `\z`) ([Aikido ReDoS Rule](https://www.aikido.dev/code-quality/rules/guard-against-slow-regular-expressions-preventing-redos-attacks)).
- **Static & Dynamic Scanners:** Audit patterns with `regexploit-py` / `regexploit-js` or interactive ReDoS checkers before shipping ([HackTricks ReDoS](https://hacktricks.wiki/en/pentesting-web/regular-expression-denial-of-service-redos.html)).

---

## Tools, Debuggers & MCP Servers

- **[regex101](https://regex101.com/):** Interactive debugger with flavor switching (PCRE2, JS, Python, Go, Java, Rust), AST pattern explainer, and code generator.
- **[CyberChef Regular Expression](https://gchq.github.io/CyberChef/?recipe=%5B%7B%22op%22%3A%22Regular%20expression%22%2C%22args%22%3A%5B%22User%20defined%22%2C%22%22%2Ctrue%2Ctrue%2Cfalse%2C%22Highlight%20matches%22%5D%7D%5D&input=Ig):** Browser-based regex extraction and transformation pipelines.
- **[Regex Tools MCP Server](https://mcpmarket.com/server/regex-tools):** MCP server giving AI agents structured pattern testing, capture-group replacement, and human-readable explanations.
- **Large-Repo Agent Search:** For 100k+ file monorepos, pair `ripgrep` with trigram/bloom-filter code indexes to avoid scanning every file repeatedly ([Faster Regex Search for AI Agents](https://inteligenai.com/faster-search-for-ai-agents-in-large-codebases/)).

---

## When NOT to Use Regex

Do not use regex as a substitute for proper parsers on nested or grammar-based formats ([Aikido ReDoS Rule](https://www.aikido.dev/code-quality/rules/guard-against-slow-regular-expressions-preventing-redos-attacks)):
- **HTML / XML:** Use an HTML/XML parser (e.g., `BeautifulSoup`, `lxml`, `cheerio`).
- **JSON / YAML / TOML:** Use `JSON.parse`, `json.loads`, or dedicated parsers.
- **URLs & Emails:** Use `URL()` / `urllib.parse` for URLs; use simple sanity checks + verification emails rather than RFC-5322 monster regexes.

---

## Contributing

Contributions are welcome! Fork the repo, add verified tools/patterns/benchmarks with canonical links, and open a Pull Request.

## License

See [`LICENSE`](./LICENSE) in the repository for license details.
