# 🛠️ Troubleshooting

Use this guide to diagnose and resolve common issues when running the transcription script.

---

## Common Errors

| Error Message               | Possible Cause                    | Solution                                                                           |
|-----------------------------|-----------------------------------|------------------------------------------------------------------------------------|
| **HTTP 401 Unauthorized**   | Invalid or missing API key        | 1. Check your `.env` file for `ELEVENLABS_API_KEY`  
|                             |                                   | 2. Run `export ELEVENLABS_API_KEY=sk_your_real_api_key` and retry                   |
| **FileNotFoundError**       | Input folder path is incorrect    | 1. Verify the path passed to `--input` exists  
|                             |                                   | 2. Ensure your user has permission to read that directory                         |
| **Empty `.srt` files**      | Audio contained no detectable speech | 1. Inspect the MP3 for silence or noise  
|                             |                                   | 2. Lower the `--gap` value (e.g. `--gap 0.5`)                                      |
| **Slow transcription**      | Large file size or network latency| 1. Split your MP3 into smaller chunks  
|                             |                                   | 2. Retry with a faster connection or from a different location                     |
| **JSON decode error**       | Malformed API response            | 1. Confirm the API returned valid JSON (inspect raw response)  
|                             |                                   | 2. Upgrade `requests` library: `pip install --upgrade requests`                    |

---

## Debugging Tips

1. **Run in verbose mode**  
   ```bash
   python scripts/transcribe.py --input ./mp3s --output ./srts --verbose
