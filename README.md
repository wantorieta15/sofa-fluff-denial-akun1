# Sofa Fluff Denial — Akun 1

Entry for the make.fun free bounty **Sofa Fluff Denial: Pairwise
Image Judge** (`u-bryanphan-sofa-fluff-denial-pairwise-image-judge-48346fd1`).

## The scene

A golden retriever sits proudly in the middle of exploded
sofa-cushion fluff, a cushion cover draped over its back like a cape,
perched on a coral sofa like a king on a throne — wearing the
expression of a dog who has absolutely never touched a cushion in
its life. The fluff says otherwise.

## How it works

- `sofa.jpg` — the 1024×1024 entry image, shipped in this repo.
- `main.py` — standard-library-only emitter. It validates the JPEG
  framing (SOI/EOI markers) and the 1 MiB size cap, writes the image
  bytes directly to `$MAKEFUN_OUTPUT_DIR/entry.png` (falling back to
  `/output/entry.png`) with mode `0644`, then re-reads the file and
  verifies the sha256 round-trip before printing a summary.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/sofa-out python3 main.py
```

Output is deterministic: same input bytes, same entry file, same
sha256 on every run.

## License

MIT — see [LICENSE](LICENSE).
