# artius-binaries

Mirror of prebuilt Windows x64 native runtimes used by [Artius Diffusion](https://github.com/AlexYez/artius-diffusion).

Each release tag is the upstream commit short SHA of the binary set it wraps. Today contains:

- `acestep-<sha>` — [acestep.cpp](https://github.com/ServeurpersoCom/acestep.cpp) (music generation, GGML)

Upstream code is MIT-licensed; this repo redistributes the unchanged binaries so the Artius Backends installer has a stable GitHub Releases endpoint to consume.
