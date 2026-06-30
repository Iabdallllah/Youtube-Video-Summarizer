# YouTube Summarizer

Summarize YouTube video transcripts using a Transformer model (`facebook/bart-large-cnn`).

## What This Project Does
- Extracts a YouTube video ID from a URL.
- Fetches the English transcript with `youtube-transcript-api`.
- Splits transcript text into chunks.
- Generates chunk-level summaries with BART.
- Joins all chunk summaries into one final summary.

## Project Structure
- `youtube-summarization.ipynb`: Main notebook.
- `requirements.txt`: Python dependencies.

## Requirements
- Python 3.10+
- Optional GPU for faster inference (CUDA)

## Setup
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Run
Open and run the notebook:
1. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
2. Open `youtube-summarization.ipynb`.
3. Run cells in order.

## Notes
- The current notebook uses `device = "cuda"`. If you do not have a CUDA GPU, change it to `"cpu"`.
- Transcript availability depends on the target video and language.

## Suggested Next Improvements
- Add URL input as a notebook widget.
- Add automatic CPU/GPU fallback.
- Add a script version (`main.py`) for CLI use.

## License
Add a license file if you plan to make this repository public.
