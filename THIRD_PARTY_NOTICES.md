# Third-party notices

The app links these; each keeps its own license. Every release comes with `THIRD_PARTY_LICENSES.txt`: all works inside it and the full texts of their licenses.

- GPUI: Apache-2.0, https://github.com/zed-industries/gpui
- gpui-component: Apache-2.0, https://github.com/longbridge/gpui-kit
- p2l-runtime: MIT, https://github.com/tsunehimatoi/psd2live (only its `runtime` folder)
- Four skills in `server/skills` by Matt Pocock: MIT, https://github.com/mattpocock/skills; `frontend-design` by Anthropic: Apache-2.0, https://github.com/anthropics/skills. Their licenses lie beside them and are copied with them.
- Fonts and icons come with `sync8-ui` and carry their licenses there; those in `app/assets/icons` are from Lucide (ISC), the marks of GitHub and YouTube from Simple Icons (CC0-1.0).

omp is not part of this repository: it is installed separately and started as its own program.

The recordings in `app/voice` were made on 8 Sync's machine with OmniVoice (k2-fsa). They are CC BY-NC 4.0: noncommercial use only, also where [`COMMERCIAL.md`](COMMERCIAL.md) permits more for the code. The releases for download do not contain them.

`kilop-nghe`, a program beside `kilop`, holds sherpa-onnx (k2-fsa, Apache-2.0) and ONNX Runtime (Microsoft, MIT). It fetches its model from Hugging Face: Zipformer for Vietnamese, `zzasdf/viet_iter3_pseudo_label`, Apache-2.0.
