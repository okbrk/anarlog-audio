# anarlog-audio

A trimmed mirror of fourteen MIT-licensed crates from [fastrepl/anarlog](https://github.com/fastrepl/anarlog) at commit `2911cec0964f7562998b12251c905854e0eb0101`: `aec`, `audio`, `audio-actual`, `audio-chunking`, `audio-device`, `audio-interface`, `audio-mime`, `audio-sync`, `audio-utils`, `onnx`, `resampler`, `vad`, `whisper` and `whisper-local`.

It exists so a Cargo git dependency on these crates clones about 68 MB instead of the 921 MB upstream history.

Changes from upstream, and nothing else:

- The workspace `Cargo.toml` lists only these fourteen crates and the workspace dependencies they use.
- `dev-dependencies`, benches and examples are removed, because they point at upstream crates not mirrored here.
- `whisper-local` takes `whisper-rs = "=0.16.0"` from crates.io instead of the codeberg git revision `129b982`.

The upstream `LICENSE` (MIT) applies to everything in this repository. Nothing from upstream `enterprise/` is included.
