# How hixed is built

Covers inline table for TOML files. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Inline tables cannot span multiple lines in TOML 1.0, so this case is handled explicitly.
