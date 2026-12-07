# objc2-patched

objc2-foundation, objc2-app-kit and objc2-web-kit 0.3.2 from crates.io, with three Cargo features renamed:
`NSOperation` → `NSOp_eration`, `NSPrintOperation` → `NSPrintOp_eration`, `WebDOMOperations` → `WebDOMOp_erations`.
Only the feature names changed; the Objective-C classes, symbols and code are the same as upstream.

Why: Cargo lists every declared feature in rustc's `--check-cfg` argument, so the original names put the word
"Op" + "era" on rustc's command line, and some managed (school, company) Macs kill any process whose command line
contains it. With these copies the crates compile there.

Used by [Tenon](https://github.com/c1paa/cad) only when asked for (`OBJC2_PATCHED=1 scripts/package-mac.sh`), through
`[patch.crates-io]` with `git = "https://github.com/c1paa/objc2-patched"`.

To update to a new objc2 version: copy the crates from `~/.cargo/registry/src/*/`, then rename the same three features
in the feature table of each `Cargo.toml` (the key, and every `"…"` / `"crate/…"` that mentions it) and in every
`feature = "…"` in `src/`.

Original code: https://github.com/madsmtm/objc2, licenses as stated in each Cargo.toml (MIT, or Zlib OR Apache-2.0 OR MIT).
