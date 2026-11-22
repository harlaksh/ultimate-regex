# AGENTS.md — Regex Agent Instructions

Rules and safety checks for AI coding agents writing, reviewing, or executing **regular expressions**.

---

## 1. Pick the Right Engine & Flavor First

Never assume PCRE features (lookbehind, backreferences, atomic groups) work everywhere ([Regex Engines Compared](https://newatlantisstudios.com/blog/regex-engines-compared/)):
- **RE2 / Go `regexp` / Rust `regex` (`ripgrep` default):** Linear-time $O(n)$, **no** lookaround or backreferences. Use `rg --pcre2` only when lookaround/backrefs are strictly required ([ripgrep](https://github.com/burntsushi/ripgrep)).
- **JavaScript / TypeScript:** Always include `/u` or `/v` (`unicodeSets`) for proper Unicode and set-notation (`&&`, `--`) support ([MDN `unicodeSets`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicodeSets), [ESLint Rule](https://eslint.org/docs/latest/rules/require-unicode-regexp)).
- **Python:** Use raw strings (`r"..."`) always. For untrusted input or complex Unicode/atomic groups, prefer the third-party `regex` module over stdlib `re` ([Top 10 Engines](https://liu-111.medium.com/top-10-regex-engines-and-tools-7fc5eaf8aa2f)).

---

## 2. ReDoS Safety Rules (Mandatory for Validation)

On backtracking engines (JS, Python `re`, Java, PCRE2 without atomic/DFA):
1. **No nested quantifiers** over overlapping classes (e.g. `(a+)+`, `(\w+\s*)+`) ([Top 10 Engines](https://liu-111.medium.com/top-10-regex-engines-and-tools-7fc5eaf8aa2f), [Aikido Rule](https://www.aikido.dev/code-quality/rules/guard-against-slow-regular-expressions-preventing-redos-attacks)).
2. **No ambiguous alternations** sharing prefixes inside a loop.
3. **Anchor validation patterns** (`^...$` or `\A...\z`) and use narrow character classes instead of permissive `.*` ([OWASP ASVS Guidance](https://nhimg.org/faq/how-should-developers-write-regular-expressions-to-avoid-redos-in-user-controlle/)).
4. **Never compile user-supplied strings** directly into a regex without escaping or using a linear-time engine ([Top 10 Engines](https://liu-111.medium.com/top-10-regex-engines-and-tools-7fc5eaf8aa2f)).

---

## 3. Avoid Common Agent Pitfalls

- **Shell vs. Language Escaping:** Keep shell quoting (`rg '...'`) separate from language string escaping (`r"..."` in Python, `/.../` vs `new RegExp("\\\\d+")` in JS) ([AI Regex Testing Guide](https://www.aethovpn.com/en/blog/ai-tools/write-regular-expressions-with-ai)).
- **Use Standard Parsers Instead of Regex** for HTML, XML, JSON, SQL, and full URL parsing ([Aikido Rule](https://www.aikido.dev/code-quality/rules/guard-against-slow-regular-expressions-preventing-redos-attacks)).
- **Large Codebases:** Scope `rg` searches by path, glob (`-g '*.ts'`), or file type (`-t py`) rather than running un-scoped scans across huge monorepos ([Faster Regex Search](https://inteligenai.com/faster-search-for-ai-agents-in-large-codebases/)).

---

## 4. Mandatory Test Matrix Before Shipping Any Regex

Every non-trivial regex you write must be tested against ([AI Regex Testing Guide](https://www.aethovpn.com/en/blog/ai-tools/write-regular-expressions-with-ai)):
1. **Valid / accepted** inputs (typical + minimal).
2. **Invalid / rejected** inputs (near-misses).
3. **Boundary cases** (empty string, single char, max length).
4. **Unicode & newlines** (`\n`, `\r\n`, emoji, non-ASCII `\w` behavior).
5. **Adversarial ReDoS input** (long valid prefix + invalid trailing character) to confirm fast rejection.
