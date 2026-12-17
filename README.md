# proofbundle-crypto-2026-07-28

The from-scratch JavaScript cryptography of ProofBundle (`crypto/`) and the `src/` modules its tests import, with their git history: 32 commits, 2026-07-28 to 2026-12-09. Commit dates are the original ones.

## Measured test run

Run on 2026-12-17 with Node v24.19.0, each file as `cd crypto && node <file>`. Exit code and the last line of output, as printed:

| test file | exit | last line of output | raw output |
|---|---:|---|---|
| `crypto/t_aes.mjs` | 0 | 14 pass, 0 fail | `results/t_aes.txt` |
| `crypto/t_aes_gcm_siv.mjs` | 0 | 106 pass, 0 fail | `results/t_aes_gcm_siv.txt` |
| `crypto/t_aes_keywrap.mjs` | 0 | 13 pass, 0 fail | `results/t_aes_keywrap.txt` |
| `crypto/t_aibom.mjs` | 0 | ALL PASS | `results/t_aibom.txt` |
| `crypto/t_blake2.mjs` | 0 | 55 pass, 0 fail | `results/t_blake2.txt` |
| `crypto/t_blake3.mjs` | 0 | 133 pass, 0 fail | `results/t_blake3.txt` |
| `crypto/t_chacha20_poly1305.mjs` | 0 | 53 pass, 0 fail | `results/t_chacha20_poly1305.txt` |
| `crypto/t_confidential.mjs` | 0 | confidential provenance: 96 pass, 0 fail | `results/t_confidential.txt` |
| `crypto/t_ecdsa.mjs` | 0 | 148 pass, 0 fail | `results/t_ecdsa.txt` |
| `crypto/t_ecdsa_der_strict.mjs` | 0 | 74 pass, 0 fail | `results/t_ecdsa_der_strict.txt` |
| `crypto/t_ed25519.mjs` | 0 | ed25519: 177 pass, 0 fail | `results/t_ed25519.txt` |
| `crypto/t_ed448.mjs` | 0 | Ed448 vs OpenSSL + on-disk KAT: 148 pass, 0 fail | `results/t_ed448.txt` |
| `crypto/t_hybrids.mjs` | 0 | 53 pass, 0 fail | `results/t_hybrids.txt` |
| `crypto/t_keccak.mjs` | 0 | keccak: 146 pass, 0 fail | `results/t_keccak.txt` |
| `crypto/t_mldsa.mjs` | 0 | 51 pass, 0 fail | `results/t_mldsa.txt` |
| `crypto/t_mlkem.mjs` | 0 | mlkem: 40 pass, 0 fail | `results/t_mlkem.txt` |
| `crypto/t_native_profile.mjs` | 0 | } | `results/t_native_profile.txt` |
| `crypto/t_ref.mjs` | 0 | cross-implementation: 45 pass, 0 fail  (9 vectors x 5 checks) | `results/t_ref.txt` |
| `crypto/t_rsa_pkcs1v15.mjs` | 0 | 105 pass, 0 fail | `results/t_rsa_pkcs1v15.txt` |
| `crypto/t_sha256.mjs` | 0 | 6/6 vectors match node:crypto | `results/t_sha256.txt` |
| `crypto/t_sha512.mjs` | 0 | sha512/384: 56 pass, 0 fail | `results/t_sha512.txt` |
| `crypto/t_slh_dsa.mjs` | 0 | 19 pass, 0 fail, 2 skipped | `results/t_slh_dsa.txt` |
| `crypto/t_vault_stream.mjs` | 0 | PB-VAULT-1: 11 assertions passed | `results/t_vault_stream.txt` |
| `crypto/t_x448.mjs` | 0 | X448 vs OpenSSL: 46 pass, 0 fail | `results/t_x448.txt` |

Files that print a pass/fail count total 1578 pass, 0 fail. All 24 files exit 0.

`t_slh_dsa.mjs` reports 2 skipped. The first is a 2026-09-24 corpus case whose seed is 32 bytes where FIPS 205 takes 48, and which carries no expected outputs, so the test records it as unusable. The second is the byte-level differential against the noble post-quantum library, which is not shipped here; set `PB_NOBLE_BUNDLE` to a noble bundle to run it. On the build host, with that bundle present, the same file reported 26 pass, 0 fail, 1 skipped.

## NIST ACVP

The earlier replay of these modules against the NIST ACVP sample vectors (ACVP-Server repository) reported, per its log, 13,623 passed, 0 failed and 10,631 not run, with the reason recorded for every not-run group (parameter sets or modes not offered by the module, bit-oriented lengths, P-224 and binary curves, AES-GCM with 128-bit keys, and similar). That log is from the build host and is not re-run here.

## Changes from the original files

The history was rewritten with `git filter-repo`. Machine paths are replaced by `<host path>`, and every author and committer is `ProofBundle <proofbundle@users.noreply.github.com>`. An earlier project name is replaced by `proofbundle`; in `src/browser-native.js` this changes the signing domain string `…-CUSTODY-EVENT-1` to `PROOFBUNDLE-CUSTODY-EVENT-1`, so custody events signed under the old string do not verify under this copy. In the last commit, `crypto/t_ed448.mjs` and `crypto/t_slh_dsa.mjs` read their vector files from `crypto/vectors/` (copied from the 2026-09-24 known-answer files) in place of a path on the build host. `crypto/README.md` is the original module README.
