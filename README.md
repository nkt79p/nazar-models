# Nazar Subtitles — models

Models that **Nazar Transcriber** downloads on request, besides Whisper and the timing packs it takes from
Hugging Face. Each pack is a release of this repository: the files are attached to the release (they are larger
than a repository file may be), and the Transcriber checks every one against its size and sha256 before using it.

In the Transcriber: **Models…**, or the offer on the first transcription that needs a pack. The translation
matching model downloads by itself the first time a translation is pasted.

## Packs

| Release | What it is | Size | Licence |
| --- | --- | --- | --- |
| `words-ru-2026.11.10` | **Russian words pack**: GigaAM v3 RNN-T (ONNX int8) and Silero VAD. After Whisper, it hears the recording again and the words only it hears (repeats, short replies Whisper leaves out) are added, marked, and timed with the rest. | 228 MB | MIT |
| `meaning-minilm-2026.12.16` | **Translation matching**: paraphrase-multilingual-MiniLM-L12-v2 (ONNX, 8-bit). When a translation is pasted as free text, it finds which translated sentence says what each spoken sentence says, so a cut part, an extra sentence or a missing one does not shift the subtitles after it. | 128 MB | Apache 2.0 |
| `timing-parakeet-2026.12.09` | **Word timing in 25 languages**: Parakeet TDT 0.6B v3 (ggml, 8-bit). After Whisper writes the words, it measures when each one is spoken, for languages that have no timing pack installed (bg hr cs da nl en et fi fr de el hu it lv lt mt pl pt ro sk sl es sv ru uk). | 669 MB | CC BY 4.0 (NVIDIA) |

The folder of each pack here holds its licence text and checksums; the release holds the files.

## Where the Russian words pack comes from

- **GigaAM v3** (`v3_rnnt`) by the GigaChat Team, MIT: <https://github.com/salute-developers/GigaAM>. The weights
  are the official ones from <https://huggingface.co/ai-sage/GigaAM-v3> (revision `rnnt`,
  `c7f128b8accdd9624df905e5c2d7b7a48c27c0d8`), exported to ONNX with the official `gigaam` package and quantised
  to int8 with ONNX Runtime by Nazar Subtitles. The decoder's state inputs are named `h.1` / `c.1` for
  [onnx-asr](https://github.com/istupakov/onnx-asr).
- **Silero VAD** v6.2 by the Silero Team, MIT: <https://github.com/snakers4/silero-vad>
  (`src/silero_vad/data/silero_vad.onnx` at tag `v6.2`, unchanged).

Both licence texts are in `words-ru/LICENSE.txt`, which is also one of the pack's files.

## Where the translation matching model comes from

- **paraphrase-multilingual-MiniLM-L12-v2** by sentence-transformers (Nils Reimers, Iryna Gurevych, UKP Lab),
  Apache 2.0: <https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2> (revision
  `e8f8c211226b894fcb81acc59f3b34ba3efd5f42`). `model_quint8_avx2.onnx` (its `onnx/` folder) and `tokenizer.json`
  are that revision's files, unchanged; their sha256 are in `meaning/SHA256SUMS.txt`.
- The Transcriber runs it with ONNX Runtime on the processor, on the Mac and on Windows.

The licence text and the notice are in `meaning/LICENSE.txt` and `meaning/NOTICE.txt`, which are also files of the
release.

## Where the word timing model comes from

- **Parakeet TDT 0.6B v3** by NVIDIA (<https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3>), licensed under
  CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>).
- Modified: converted to ggml and quantized to q8_0 by ggml-org (<https://huggingface.co/ggml-org/parakeet-GGUF>,
  revision `35156454d1a3`). The file here is that conversion, unchanged by us; its sha256 is in
  `timing-parakeet/SHA256SUMS`.
- Provided as is, without warranties of any kind, as stated in section 5 of the licence. NVIDIA does not endorse
  Nazar Subtitles. No terms of Nazar apply to this file: it may be used under CC BY 4.0 on its own.
- An NVIDIA graphics card is not needed: the Transcriber runs it with whisper.cpp's `parakeet-cli` on the Mac
  (Metal); Windows is being tested.

The notice is in `timing-parakeet/NOTICE.txt`, which is also one of the release's files.
