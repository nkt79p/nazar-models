# Nazar Subtitles — models

Models that **Nazar Transcriber** downloads on request, besides Whisper and the timing packs it takes from
Hugging Face. Each pack is a release of this repository: the files are attached to the release (they are larger
than a repository file may be), and the Transcriber checks every one against its size and sha256 before using it.

In the Transcriber: **Models…**, or the offer on the first transcription that needs a pack.

## Packs

| Release | What it is | Size | Licence |
| --- | --- | --- | --- |
| `words-ru-2026.11.10` | **Russian words pack**: GigaAM v3 RNN-T (ONNX int8) and Silero VAD. After Whisper, it hears the recording again and the words only it hears (repeats, short replies Whisper leaves out) are added, marked, and timed with the rest. | 228 MB | MIT |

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
