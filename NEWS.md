# libipldr (development version)

# libipldr 0.2.0

* The Rust backend now uses `ipld-core` and `serde_ipld_dagcbor` instead of
  the deprecated `libipld` crate. The R functions are unchanged. This also
  solved some decoding issues with edge cases.
* Fixed installation with recent Rust versions (>= 1.100), where the
  previously vendored `iroh-car` crate no longer compiled.
* The minimum supported Rust version is now 1.81.
* Fixed the build on Windows ARM64 (@jeroen, #2).

# libipldr 0.1.1

* First CRAN release.
* `decode_car()` now has a runnable example, using a small sample CAR file
  that ships with the package (`inst/extdata/sample.car`).
* Revised Title and Description following CRAN review.

# libipldr 0.1.0

* Initial CRAN submission (not published on CRAN), providing:
  - `decode_dag_cbor()` to decode DAG-CBOR encoded data into R objects.
  - `decode_dag_cbor_multi()` to decode multiple consecutive DAG-CBOR
    objects from a single raw vector. The `bytes_consumed` attribute of the
    result tells you where to continue reading, which is useful for streaming
    data such as the Bluesky firehose.
  - `decode_cid()` to decode a CID (Content Identifier) string into its
    version, codec and hash.
  - `decode_car()` to decode a CAR (Content Addressable aRchive) file into
    its header and blocks.
