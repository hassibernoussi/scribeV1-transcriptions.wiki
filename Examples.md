# 🖥️ Usage Examples

Below are common scenarios and commands to help you get the most out of **scribeV1-transcriptions**.

---

| Scenario                   | Command                                                                                     |
|----------------------------|---------------------------------------------------------------------------------------------|
| **Basic transcription**    | `python scripts/transcribe.py --input ./mp3s --output ./srts`                               |
| **Custom split gap**       | `python scripts/transcribe.py --input ./mp3s --output ./srts --gap 1.5`                    |
| **Specify model**          | `python scripts/transcribe.py --input ./mp3s --output ./srts --model scribe_v1`            |
| **Enable diarization**     | `python scripts/transcribe.py --input ./mp3s --output ./srts --diarize true`               |
| **Adjust padding**         | `python scripts/transcribe.py --input ./mp3s --output ./srts --ext-duration 2.0`           |

---

## Sample SRT Output

```srt
1
00:00:00,000 --> 00:00:04,500
Hello and welcome to our weekly podcast.

2
00:00:04,500 --> 00:00:10,000
In this episode we will talk about Eleven Labs Scribe V1 new features.
