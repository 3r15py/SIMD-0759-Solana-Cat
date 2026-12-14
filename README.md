# scat — an encrypted image, signed with Falcon-512

![encrypted scat](scat.encrypted.png)

The picture above is not just a noisy sketch. Hidden in its pixels is a
complete, encrypted copy of another image. The fuzzy sketch is a deliberate hint;
everything else only comes back with the key — which is included here, so you can
try it yourself.

It is signed with Falcon-512, the post-quantum signature scheme Solana favours for
its transactions.

## Decrypt it

You need Python 3.9 or newer.

1. Download this repository (green **Code** button → **Download ZIP**, then unzip),
   or clone it with git.
2. Open a terminal in that folder and install the four libraries the script uses:

   ```
   pip install cryptography pillow numpy "pqcrypto<1"
   ```

   `pqcrypto` must be below version 1.0, because 1.0 removed Falcon.

3. Run:

   ```
   python scat_crypt.py decrypt scat.encrypted.png scat.share-keys.json out.png
   ```

You should see `Falcon-512 signature valid`, and the hidden image appears as `out.png`.

## Files

| File | What it is |
| --- | --- |
| `scat.encrypted.png` | The encrypted image. Must stay a lossless PNG — see below. |
| `scat.encrypted.png.sig` | Falcon-512 signature over `scat.encrypted.png` (656 bytes). |
| `scat.share-keys.json` | The AES-256 key and the Falcon-512 public key. |
| `scat.manifest.json` | Hashes of the files, for checking your download. |
| `scat_crypt.py` | The script that encrypts, signs, verifies and decrypts. |

**Do not re-save, resize, screenshot or convert `scat.encrypted.png`.** The data lives
in the exact pixel values. Any change breaks the signature and the decryption — which
is also a quick way to see the signature doing its job.

## How it works

- **Encryption: AES-256-GCM.** The whole original file is encrypted. The ciphertext is
  stored in the low 7 bits of every colour value, which is what makes the static.
- **Outline:** the top bit of every colour value is random static that is only
  slightly denser along the edges of the hidden picture, so a faint ghost of it shows.
  This part is not encrypted and is visible to everyone on purpose. The original is
  only 199 pixels wide, so it is enlarged to 796 for the sketch to be visible.
- **Signature: Falcon-512.** A post-quantum signature over the encrypted PNG proves it
  has not been altered since it was signed. Falcon is a signature scheme; it does not
  encrypt anything, which is why AES does that part.

## Why Falcon-512

Solana's post-quantum proposals (SIMD-0759, SIMD-0742 and SIMD-0714) are about
signatures, and Falcon-512 is the front-runner because its signatures are small.

| Scheme | Public key | Signature |
| --- | --- | --- |
| Ed25519 (Solana today, not quantum-safe) | 32 bytes | 64 bytes |
| Falcon-512 (this image) | 897 bytes | 656 bytes here; varies slightly per signature |
| SLH-DSA-SHAKE-256f (the inu image below) | 64 bytes | 49,856 bytes |

## Encrypt your own image

```
python scat_crypt.py encrypt yourimage.png --outline
```

Leave off `--outline` for pure noise with no hint. This writes
`yourimage.encrypted.png`, its `.sig`, `yourimage.share-keys.json`,
`yourimage.manifest.json` and `yourimage.keys.json`.

Keep `yourimage.keys.json` private: it contains the secret signing key.

## inu — the earlier version, signed with SLH-DSA

![encrypted inu](inu.encrypted.png)

The first image made this way uses SLH-DSA-SHAKE-256f (FIPS 205) instead of Falcon.
It needs only `cryptography`, `pillow` and `numpy`, and checking the signature takes
a few seconds.

```
python inu_crypt.py decrypt inu.encrypted.png inu.share-keys.json out.png
```

Its files follow the same pattern as the table above, with `inu` in place of `scat`
and `inu_crypt.py` as the script.

## Caveats

- This is a demonstration. The keys are published right next to the ciphertext, so
  nothing here is actually secret.
- Falcon comes from the PQClean C implementation, through the `pqcrypto` package. It
  is the round-3 Falcon submission, so its signatures may not be compatible with
  NIST's standardised version (FN-DSA, FIPS 206) or with what Solana finally ships.
- The SLH-DSA code in `inu_crypt.py` was written from the FIPS 205 specification and
  has not been checked against NIST's official test vectors. Do not rely on it for
  real security, and do not expect other SLH-DSA software to accept its signatures.
