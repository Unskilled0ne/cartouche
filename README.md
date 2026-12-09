> **Moved.** This guard is now `cartouche` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# cartouche

**Safe XML parsing that proves — in CI — the XXE attack is real and that the hardened parser refuses it.**

XML External Entity (XXE) injection turns an innocent-looking `<data>` into a
file-read or SSRF primitive. `cartouche` does something most "we fixed XXE"
claims skip: it first shows the attack **actually working** against a naive
parser, then shows the safe parser stopping it — both on every push.

```
naive lxml parser + XXE payload ─► reads file:///…/flag.txt   → SECRET LEAKED (the risk)
defusedxml + same payload        ─► EntitiesForbidden          → REFUSED
defusedxml + billion-laughs bomb ─► EntitiesForbidden          → REFUSED
defusedxml + benign XML          ─► parses normally            → OK
```

## How it works

[`cartouche.py`](cartouche.py):

- **`parse`** — the safe entry point, built on
  [defusedxml](https://pypi.org/project/defusedxml/). It forbids DTDs with
  entity declarations, external entities and network access, so both XXE
  (`<!ENTITY xxe SYSTEM "file://…">`) and entity-expansion bombs are rejected.
- **`UNSAFE_parse`** — included **only** to demonstrate the vulnerability. It
  resolves external entities with lxml and must never touch untrusted input; the
  test uses it to prove the leak is real before showing `parse` blocking it.

Proving the exploit as well as the fix is the point: a test that only checks
"safe parser didn't crash" never shows whether the threat was real or whether
the mitigation does anything.

## Run it

Requires Docker.

```bash
bash tests/run_xxe.sh
```

Expected tail:

```
 cartouche xxe defense: 4 passed, 0 failed
```

## Layout

```
cartouche.py            parse (safe, defusedxml) + UNSAFE_parse (the demo of the bug)
tests/test_cartouche.py the two-way proof (leak demonstrated, then refused; benign OK)
tests/run_xxe.sh        runs it in a pinned Python image
.github/workflows/      CI: the XXE proof + shellcheck
```

## Limits (what this does and does not prove)

- **It secures the parser, not every XML sink.** XXE also hides in SVG, DOCX/
  OOXML, SOAP, SAML and SVG-upload paths; each XML entry point must use a safe
  parser. cartouche shows the correct primitive to apply at each.
- **`UNSAFE_parse` is a teaching device.** It exists to make the attack visible
  in CI and is named to be impossible to use by accident; do not call it in real
  code.
- **Defence is library configuration, not input filtering.** Trying to regex out
  `<!DOCTYPE>` is fragile; the robust fix is a parser that refuses entities and
  external resources, which is exactly what `parse` does.
- **Parser behaviour is version-dependent.** Python's stdlib `ElementTree`
  changed its XXE posture across versions; `cartouche` pins `defusedxml` and
  `lxml` so the proof is stable and does not rely on a given interpreter's
  defaults.

## License

MIT — see [LICENSE](LICENSE).
