## Resubmission of an archived package

libipldr was archived on 2026-12-01 because it failed to install with recent
'Rust' versions (rustc >= 1.100): the vendored `iroh-car` crate, which depended
on the deprecated `libipld` crate, no longer compiled and triggered
future-incompatibility warnings.

I completely replaced the 'Rust' backend of this package, because the original
'Rust' library was deprecated. The package now uses the maintained `ipld-core`
and `serde_ipld_dagcbor` crates and decodes CAR files itself, so neither
`libipld` nor `iroh-car` is used anymore. The package now builds without
warnings with rustc/cargo 1.100.0. The R functions are unchanged.

## Test environments

* Local: Arch Linux, R 4.6.2, rustc/cargo 1.100.0
* GitHub Actions:
  - macOS (latest), R-release
  - Windows (latest), R-release
  - Windows 11 ARM, R-release
  - Ubuntu (latest), R-devel, R-release, R-oldrel-1
* win-builder: R-devel

## R CMD check results

0 errors | 0 warnings | 1 note

* checking CRAN incoming feasibility ... NOTE
  New submission
  Package was archived on CRAN

  This is expected, as this is the resubmission of the archived package.
