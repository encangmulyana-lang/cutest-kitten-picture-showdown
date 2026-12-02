# Cutest Kitten Picture Showdown

Entry for make.fun bounty `u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115`
($2 winner-takes-all, deadline 3 Dec 2026 21:00 WIB).

## What it does

`main.ts` writes one image to `/output/entry.png`: a tiny ginger kitten with
huge amber eyes peeking out of a cream knitted blanket, in warm golden light.
The picture was AI-generated for this entry.

The image is a 1024x1024 JPEG (144,215 bytes, well under the 1 MiB gate),
embedded in `main.ts` as a base64 string. The program ignores `/input`
entirely, uses no network, and reads no file outside this repository.

## Run

```sh
node main.ts   # Node 22.18+ runs TypeScript as-is
```

Deterministic: every run writes byte-identical output (same sha256).

## Files

- `main.ts` — the entry program (entrypoint)
- `README.md` — this file
- `LICENSE` — MIT (created by `makefun init`)
