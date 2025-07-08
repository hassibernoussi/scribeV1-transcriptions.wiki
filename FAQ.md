# ❓ Frequently Asked Questions

### Q: Why do subtitles sometimes overlap?
**A:** Tweak the split logic:
- Lower `--gap`  
- Decrease `--ext-duration`

---

### Q: Can I diarize speakers?
**A:** Yes.  
- Pass `--diarize true`  
- Use `json_to_srt()` to include speaker tags

---

### Q: How do I generate VTT instead of SRT?
**A:** Add to your API payload:
```jsonc
"additional_formats": [{"format":"vtt"}]
