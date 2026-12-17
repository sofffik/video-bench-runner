# video-bench-runner

A measurement harness, not a library. It exists so that the lossless codecs of
[sofffik](https://github.com/sofffik) can be timed on hardware nobody has to own: each push runs the video benchmarks for the dcxv lossless video codec on three
GitHub-hosted machines at once — **Windows x64, Linux x64 and Linux ARM64** — so that every speed and size figure in
the codec repositories comes from a named CPU rather than from a laptop under load.

There is nothing to install or import here.

## Why the payload is encrypted

`payload.enc` holds the benchmark scripts and the codec build under test. It is encrypted with AES-256 and unpacked
inside the job from a repository secret, because the code it measures is not published yet while the method is still
being written up. The workflow in `.github/workflows/` is plain text: it unpacks the payload, runs it under a time
limit, and uploads the output as a build artifact. Nothing is sent anywhere else.

## Where the results go

Into the repository of the codec they belong to, next to the scripts that produced them:

- **[ffmpeg-dcx](https://github.com/sofffik/ffmpeg-dcx)** — lossless video (dcxv), audio (dcxa) and 32-bit float depth (dcx), with every benchmark under `research/`
- **[mlcodec](https://github.com/sofffik/mlcodec)** — lossless compression for model weights, checkpoints, fine-tunes and GGUF repositories

Author: Sofia Budman ([sofffik](https://github.com/sofffik)).
