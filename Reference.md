# 📚 API & Code Reference

Core functions and data structures in `scripts/transcribe.py`.

---

## Functions

| Function                | Description                                     | Key Parameters                                                 |
|-------------------------|-------------------------------------------------|----------------------------------------------------------------|
| `create_transcript()`   | Uploads audio to ElevenLabs STT and returns JSON| `file_path: str`, `model_id: str = "scribe_v1"`               |
| `format_as_srt()`       | Batches words into SRT subtitle blocks          | `transcript_data: dict`, `max_words_per_subtitle: int`         |
| `download_transcript()` | Writes SRT string to an output `.srt` file      | `response: dict`, `output_file: str`                           |
| `json_to_srt()`         | Alternate converter handling diarization JSON   | `json_data: dict`                                              |
| `save_srt_from_json()`  | Reads JSON file, generates & saves SRT          | `json_path: str`, `output_path: str`                           |

---

## Data Model

```jsonc
{
  "words": [
    {
      "text": "Hello",      // spoken word
      "start": 0.0,         // seconds
      "end": 0.5            // seconds
    },
    // …
  ]
}
