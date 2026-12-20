# Secure Document Sending System (Group 4)

Final project (UAS) for **Data Security and Integrity**, S1 Data Science, Universitas Negeri Surabaya, odd semester 2026/2027.

**Group 4 members**

| Name | NIM |
|---|---|
| Eka Berlia Herni Rahmadani | (25031554109) |
| Rizka Ulin Nuha | (25031554145) |
| Orchidea Savira Putri Arief D | (25031554174) |
| Veni Mayline Nababan | (25031554197) |

## Overview

Ordinary email can be read on the way, its attachments can be altered, and the sender's name can be forged. This project builds a small system in Python so that:

- only the intended recipient can open a document (**confidentiality**),
- any change to the document is detected (**integrity**),
- the recipient can confirm who really sent it (**authentication** and **non-repudiation**).

After building the system, the group attacks its own work with 5 simple attack scenarios and records what happens.

## Algorithms

| Primitive | Key type | Property protected | Role in the system |
|---|---|---|---|
| AES-GCM (256-bit) | Symmetric | Confidentiality and integrity | Encrypts the document content |
| SHA-256 | Keyless | Integrity | Document fingerprint |
| Ed25519 | Asymmetric | Authentication and non-repudiation | The group's signature on the document |
| OpenPGP (Kleopatra) | Asymmetric and symmetric | Confidentiality and authentication | Sends the final report to the lecturer's email |

## Repository contents

| Path | Purpose |
|---|---|
| `README.md` | This file |
| `UAS_KID_Notebook_EN_rev_1.ipynb` | Main notebook with Parts A to I, the verifier, and all of their outputs |
| `public_key_Group_4.pem` | The group's Ed25519 public key (the private key is **not** in this repository) |

## How to run

1. Open `UAS_KID_Notebook_EN_rev_1.ipynb` in Google Colab (Python 3.10 or newer).
2. Prepare three test files with exactly these names:
   - `ringkasan_ai.txt`
   - `archery_shot_dataset-selected-columns.csv`
   - `Laporan_Akhir_Proyek_Panahan.pdf`
3. Run all cells from top to bottom. When the upload button appears, select the three files. When asked, type a password for the group's private key.

Notes:

- Running the notebook again creates a **new** key pair, so the public key in this repository belongs to one specific run. The outputs saved in the notebook come from that same run.
- The first cell of the notebook installs the libraries it needs (`cryptography` and `dilithium-py`). `dilithium-py` is only used in Challenge 3.

## Document package

The package is built in the order **encrypt first, then sign**:

```
signature (64 bytes) + nonce (12 bytes) + AES-GCM ciphertext and tag
```

- Sending: the document is encrypted with AES-GCM, then the nonce and ciphertext are signed with the group's Ed25519 private key.
- Opening: the signature is checked first with the public key only. If it is invalid, the package is rejected and nothing is decrypted. If it is valid, the content is decrypted with the AES key.

The reason for this order is that the recipient can reject a fake or changed package before running any decryption on untrusted data. The full discussion, including the advantage of the opposite order, is in Part E of the notebook.

## Verify a signature

The verifier is Part D of the notebook. The function `verify(document_path, sig_path, public_key_path)` holds only the sender's public key and returns `valid` (`True` or `False`) together with the `reason`. It never needs the private key.

## Attack scenarios and results

| No. | Attack | Result in the notebook |
|---|---|---|
| 1 | Reading an encrypted file without the key | The encrypted content looks like random bytes and a wrong key is rejected (`InvalidTag`) |
| 2 | Changing one byte of an encrypted file | Decryption fails with `InvalidTag`, so the change is detected |
| 3 | Changing a signed document | Signature verification fails (`valid: False`) |
| 4 | Sending a document on behalf of another group | Verification with the real group's public key fails (`valid: False`) |
| 5 | Changing a document and recomputing its hash | The hash-only check is fooled (it returns `True`), but signature verification detects the change (`valid: False`) |

Scenario 5 is the answer to why a hash alone is not enough: SHA-256 needs no key, so an attacker can recompute it after editing the document. Only the holder of the private key can create a matching signature.

## Bonus challenges

**Challenge 1, document version blockchain.** Each report version is stored as a block with `version`, `document_hash`, `previous_hash`, and `block_hash`. The intact chain passes the check. After version 1 is changed, the check fails because the block hash no longer matches.

**Challenge 2, secret message exchange with a group member.** Done with a group member, assigned by the lecturer, using Kleopatra (OpenPGP) in the same way as the report in Part H. Each message is encrypted with the receiver's public key and signed with the sender's private key, so only the receiver can read it and the receiver can check who sent it. Both groups first exchanged their OpenPGP public keys. The exchange was done on 18 December 2026, and the screenshots are in the screenshots/ folder.

**Challenge 3, quantum-ready signature (ML-DSA-65 compared with Ed25519).**

| Algorithm | Public key (bytes) | Signature (bytes) | Keygen (ms) | Sign (ms) | Verify (ms) |
|---|---|---|---|---|---|
| Ed25519 | 32 | 64 | 0.391 | 0.226 | 0.413 |
| ML-DSA-65 | 1952 | 3309 | 28.008 | 62.595 | 31.552 |

The timings come from a single run in Google Colab. `dilithium-py` is a pure Python implementation made for learning, so it is much slower than official implementations. The size comparison is the reliable part: ML-DSA-65 keys and signatures are much larger than Ed25519.

## Sending the report to the lecturer

The final report is sent by email using **Kleopatra** (OpenPGP). It is encrypted with the lecturer's public key (from the LMS) and signed with the group's OpenPGP private key. The group's OpenPGP public key is shared with the lecturer for verifying the signature.

## Group public key (Ed25519)

File: `public_key_Group_4.pem`

```
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAZfheshrtWMTRrAJSSFy2dWQOLKA2Sxzl8rp2MK6Unuw=
-----END PUBLIC KEY-----
```

SHA-256 of the file: `7aca51e475824317a14204c55f681eaf6c5e498ecf4d14712f4bceab23ab12f2`

## Security notes

- The private key is saved encrypted with a password and is never uploaded to this repository.
- The password is typed when the notebook runs and is not written anywhere in the notebook.
- The AES key is generated fresh in every run and is not saved to a file.
- If the private key leaks, it should be revoked, a new key pair generated, the new public key published, and important documents signed again.
