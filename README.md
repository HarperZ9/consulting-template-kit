<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HarperZ9/consulting-template-kit/main/docs/art/hero-dark.svg">
  <img src="https://raw.githubusercontent.com/HarperZ9/consulting-template-kit/main/docs/art/hero-light.svg" alt="consulting-template-kit: Reusable consulting templates with a validator for private data. A fan of ruled sheets drawn in fine lines, the top sheet lit by a bright core." width="100%">
</picture>

# consulting-template-kit

Conflict-disclosed engineering, evaluation, and technical-writing engagement templates paired with an automated fail-closed validator for private data.

[![CI](https://github.com/HarperZ9/consulting-template-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/HarperZ9/consulting-template-kit/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-MIT-e6e1d6?style=flat-square&labelColor=1a1712)](https://github.com/HarperZ9/consulting-template-kit/blob/main/LICENSE)
![python 3.9+](https://img.shields.io/badge/python-3.9%2B-e6e1d6?style=flat-square&labelColor=1a1712)

## Tools Are Philosophy

Independent technical work requires clear scope boundaries, explicit conflict disclosure, and zero accidental leakage of client or personal data. `consulting-template-kit` pairs clean, plain-English engagement scaffolds with an executable Python validator (`ctk-validate`) so outbound statements of work, briefs, and deliverables pass deterministic hygiene checks before they leave your machine.

Part of Zain Dana Harper's Sovereign Epistemics Stack ([harperz9.github.io](https://harperz9.github.io/)), alongside [BuildLang v2.1.0](https://github.com/HarperZ9/buildlang), [The Playground (Superframe v2.1.0)](https://github.com/HarperZ9/superframe), [The Flywheel v2.2.0](https://github.com/HarperZ9/flywheel), and [The Commons (CMMNS v3.12.0)](https://github.com/HarperZ9/cmmns).

## Included Templates and Validator

- `templates/statement-of-work.md`: milestone-bounded statement of work with explicit acceptance criteria.
- `templates/engagement-letter.md`: independent consulting engagement terms and conflict-transparency structure.
- `templates/project-brief.md` and `examples/example-project-brief.md`: problem framing, baseline, verification checks, and deliverables.
- `templates/invoice.md`: clean billing ledger with zero embedded payment credentials in versioned source.
- `templates/proposal-email.md` and `templates/technical-writing-cover-letter.md`: concise, non-slop outbound correspondence templates.
- `src/consulting_template_kit/validator.py` and `scripts/validate_templates.py`: zero-dependency Python package and `ctk-validate` CLI scanner.

## Getting Started (User Walkthrough)

Install the package and verify the included templates in three commands:

```powershell
git clone https://github.com/HarperZ9/consulting-template-kit.git
cd consulting-template-kit
python -m pip install -e .
ctk-validate templates examples
```

A clean scan prints nothing and exits `0`. Any detected violation prints its exact file and finding code, exiting `1`.

What `ctk-validate` enforces:

1. **Secret-shaped token detection:** blocks accidental API keys, bearer tokens, or private credentials.
2. **Payment and banking hygiene:** flags raw routing, account, or live payment-rail identifiers in source templates.
3. **Personal and client PII guards:** catches unredacted personal contact or client-specific patterns.
4. **Placeholder integrity:** verifies reusable templates retain explicit bracketed placeholders until private local fulfillment.

See [USAGE.md](USAGE.md) for finding codes, CLI flags, and Python API integration.

## Developer Walkthrough and Testing

Run the complete test suite and artwork receipt verification locally before submitting changes:

```powershell
python -m pip install -e .
python -m pip install pytest
python -m pytest -q
python scripts/check_art_receipts.py
```

## Sovereign Stack and BuildLang v2.1.0 Migration Bridge

`consulting-template-kit` connects directly into the publication, prose, and privacy assurance toolchain across the Sovereign Epistemics Stack:

- **Native BuildLang v2.1.0 Privacy and Prose Gates:** Production outbound documents pair `ctk-validate` with native `BuildLang v2.1.0` (`HarperZ9/buildlang`, `GAPS=0`) deterministic verifiers: `Data Forge` (`SIG-058`, `283.7k` rows/s Merkle-sealed PII/HIPAA/secret firewall) and `Articulate` (`SIG-057` register-adaptive prose checker). Developers can port custom Python validation rules directly to `.bld` native binaries via `buildc port` and `BuildSDK` (`N109`).
- **Flywheel v2.2.0 Release Assurance:** Complements `public-surface-sweeper`, `publish_metadata_gate.py`, and `engine-receipt/1` cryptographic verification inside [HarperZ9/flywheel](https://github.com/HarperZ9/flywheel) (`31` consolidated packages).

## Scope Notice

These templates provide operational and engineering document structure; they do not constitute legal, tax, accounting, or regulatory advice. Keep completed client-specific documents outside public version control.

## License

MIT License. Copyright (c) 2026 Zain Dana Harper. See [LICENSE](LICENSE).

Built by **[Zain Dana Harper](https://harperz9.github.io/)** in Seattle. Explore the full Sovereign Epistemics Stack at [harperz9.github.io](https://harperz9.github.io/).
