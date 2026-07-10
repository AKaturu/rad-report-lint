# Demo Media

The repository demo assets use a synthetic report scenario and deterministic lint output. They do not contain patient, institutional, or live clinical data.

## Files

- `docs/assets/demo.gif` - README animation
- `docs/assets/demo.mp4` - downloadable demo clip
- `docs/assets/demo-poster.png` - static preview frame

## Regenerate

```bash
python -m pip install -e ".[media]"
python scripts/generate_demo_media.py
```

The generator creates a three-step guided walkthrough of the input report, surfaced deterministic findings, and review before JSON export. The GIF is the inline GitHub preview; the MP4 is the full browser-playable clip.
