# YouTube Video Summarizer (Jupyter Notebook)

Summarize YouTube videos using an LLM so you can **read** the key points instead of watching the whole thing. This repo contains a single Jupyter Notebook that:
- fetches the transcript for a YouTube video
- chunks long transcripts
- uses an OpenAI model to generate a concise summary
- renders the final summary as Markdown

> **Note:** Long videos can consume many tokens and increase costs. Start with short clips to test.

---

## 🧰 Requirements
- **Python** 3.9+ (or Conda with Python 3.10)
- An **OpenAI API key** with access to `gpt-4o-mini` (or update the notebook to your preferred model)
- macOS/Linux/Windows

---

## 🚀 Quickstart

### 1) Clone the repository
```bash
git clone https://github.com/Sameeh07/Youtube-video-summarization.git
cd Youtube-video-summarization
```

### 2) Create and activate environment

#### Option A: Using `pip` + `venv`
```bash
python -m venv .venv
# On macOS/Linux
source .venv/bin/activate
# On Windows (PowerShell)
.venv\Scripts\Activate.ps1

pip install --upgrade pip
pip install -r requirements.txt
```

#### Option B: Using Conda (recommended for reproducibility)
```bash
# 1. Create the environment from environment.yml
conda env create -f environment.yml

# 2. Activate the environment
conda activate youtube-summarizer

# 3. Launch Jupyter Lab
jupyter lab
```

---

### 3) Add your API key in `.env`
Create a file named `.env` in the repo root with:
```ini
OPENAI_API_KEY=sk-YOUR_KEY_HERE
```

---

### 4) Run the notebook
```bash
jupyter lab   # or jupyter notebook
```

Open **`youtube-video-summarization.ipynb`** and run cells top-to-bottom.

---

## 🧪 How to use

1. In the notebook, set the `video_url` variable to the YouTube link you want to summarize, for example:
   ```python
   video_url = "https://www.youtube.com/watch?v=kqaMIFEz15s"
   ```
2. Run the cells to:
   - extract the YouTube video ID
   - download the transcript with `youtube-transcript-api` (English by default)
   - split the transcript into chunks
   - summarize each chunk with `gpt-4o-mini`
   - display a combined markdown summary

> If a transcript isn’t available in English, the notebook will print an error. You can try other languages by changing `get_transcript(video_id, language='en')`.

---

## 🧵 Notes & limitations
- Transcript fetching relies on **`youtube-transcript-api`**. If the video has no available transcript (or auto captions are disabled), summarization can’t run.
- The default model is **`gpt-4o-mini`**. You can change this in the `openai.chat.completions.create` call if needed.
- For long videos, the transcript is chunked. You can tune `chunk_size` in `split_text` for different model/context sizes.
- Be mindful of **API costs** for longer transcripts.
- If you want to run locally without OpenAI costs, you’d need to adapt the notebook to a local model provider (not included here).

---

## 🐛 Troubleshooting

- **“No API key was found”**: Make sure `.env` exists in the repo root and contains `OPENAI_API_KEY=...`. Restart the kernel after creating `.env`.
- **“Invalid YouTube URL”**: Verify the link and ensure it’s a watch URL or `youtu.be` short link.
- **Transcript errors**: Some videos simply don’t provide transcripts or restrict access.
- **Rate limits / quota**: If you hit OpenAI rate limits, wait and retry or reduce chunk size.

---

Add the following to **`.gitignore`** (recommended):
```
.env
.ipynb_checkpoints/
__pycache__/
*.pyc
.DS_Store
```

---

