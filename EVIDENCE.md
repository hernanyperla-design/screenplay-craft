# Checking quotes before a tool applies notes

**When to use it.** Run this when notes will drive automatic edits, or when you want to call a
critique verified. For ordinary notes in conversation, quote the page and move on. In the
December 2026 test, every quotation current models used as evidence on short scripts matched
the page (see `evals/RESULTS.md`). Long scripts were not tested, so run it when working from
a full feature or from extracted text.

It needs Python 3.10 or later and nothing else. It checks that quotations are real. It says
nothing about whether a note is right.

## The two files

Keep both in a private project folder, never in this repository. For FDX, use the parsed
paragraph text, not the XML.

`sources.json` holds the exact passage the critic was given. Other allowed names are
`exemplar:1` to `exemplar:3`.

```json
{"draft": "Mara closes the door.\nMARA\nKeep the key."}
```

`report.json` has exactly these fields. Evidence holds 1 to 8 quotes, at least one from
`draft`, each a literal piece of its source and at most 1000 characters.

```json
{
  "diagnosis": "",
  "gap": "",
  "in_place_directives": ["Clarify the existing action."],
  "structural_note": "",
  "proposed_rewrite": "",
  "evidence": [{"source": "draft", "quote": "Keep the key."}]
}
```

## The two commands

After writing the notes:

```bash
python3 tools/critique_evidence.py validate --sources sources.json --report report.json --script current.fdx --output verified.json
```

Immediately before applying an approved batch of edits:

```bash
python3 tools/critique_evidence.py check --sources sources.json --report verified.json --script current.fdx
```

Exit code 0 means the quotes match and nothing has changed since. On any other result, do not
apply the notes: show the reason and write a fresh critique. Never edit the sources to make a
quote pass. Passing the check is not permission to edit; that comes from the writer.

The local `inbound-polish` critic loads `tools/critique_evidence.py` from this checkout, so
keep its path and its `validate_critique` and `EvidenceError` names stable.
