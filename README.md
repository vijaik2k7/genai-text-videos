# genai-text-videos

An end-to-end Generative AI pipeline that takes a technical article URL and automatically produces a 10-slide PowerPoint deck, per-slide voice narration, and a synchronized MP4 lecture video.

## Architecture

```mermaid
flowchart LR
    A[Article URL] -->|pdfkit| B[article.pdf]
    B -->|Gemini File API| C[Gemini 1.5 Flash<br/>Pydantic JSON Schema]
    C --> D[lecture.json<br/>title, bullets, notes]
    D -->|python-pptx| E[lecture.pptx]
    D -->|Pillow PIL| F[article_slides/*.jpg<br/>1000x750]
    D -->|Cloud Text-to-Speech| G[article_audio/*.mp3]
    G -->|pydub| H[lecture.wav]
    F --> I[MoviePy<br/>ImageClip + AudioFileClip]
    G --> I
    I --> J[lecture.mp4<br/>24 fps]
```

## Pipeline Walkthrough (`[lak]_create_lecture.ipynb`)

1. **Article Ingestion**: Renders `ARTICLE_URL` to `article.pdf` via `pdfkit` and uploads the PDF directly to the Gemini File API (`genai.upload_file`).
2. **Structured Lecture Generation**: Prompts `gemini-1.5-flash-001` with a strict Pydantic `response_schema` (`Lecture` → `slides: List[Slide]`) so the model returns guaranteed JSON with `title`, `key_points` (2–5 bullets), and spoken `lecture_notes` for each slide, saved to `lecture.json`.
3. **Slide Deck & Slide Rendering**:
   - Builds an editable `lecture.pptx` using `python-pptx`.
   - Renders clean 1000×750 slide images (`article_slides/slide_*.jpg`) with `Pillow` (`ImageDraw` + wrapped text) for direct video composition.
4. **Speech Synthesis**: Sends each slide's `lecture_notes` to Google Cloud Text-to-Speech (`google-cloud-texttospeech`) to generate `article_audio/audio_*.mp3`, and optionally stitches a single `lecture.wav` with 4-second pauses via `pydub`.
5. **Video Assembly**: Pairs each slide image with its corresponding narration clip in `moviepy` (`ImageClip.set_duration(audio_clip.duration).set_audio(audio_clip)`), concatenates all clips, and writes `lecture.mp4`.

## Sample Structured Output (`lecture.json`)

```json
{
  "lecture_title": "Bronze, Silver, and Gold Layers of a Medallion Data Architecture",
  "based_on_article_by": "Lak Lakshmanan",
  "slides": [
    {
      "title": "The Bronze Layer Preserves Raw Ingested Data",
      "key_points": [
        "Stores source data with minimal transformation",
        "Enables full replayability and auditability",
        "Decouples ingestion reliability from downstream analytics"
      ],
      "lecture_notes": "Let's start with the bronze layer, which acts as the immutable landing zone..."
    }
  ]
}
```

## Running Locally

1. Install dependencies: `google-generativeai`, `pydantic`, `pdfkit` (plus `wkhtmltopdf`), `python-pptx`, `google-cloud-texttospeech`, `pydub`, `pillow`, `moviepy`, and `python-dotenv`.
2. Set `GOOGLE_API_KEY` (for Gemini) and `GOOGLE_APPLICATION_CREDENTIALS` (for Cloud Text-to-Speech).
3. Update `ARTICLE_URL` in `[lak]_create_lecture.ipynb` and run cells top-to-bottom to produce `lecture.pptx`, `lecture.wav`, and `lecture.mp4`.

## Why This Matters & What I'd Do Differently Today

- **Why this matters**: Constrained JSON decoding (`response_schema`) turns an open-ended LLM into a deterministic intermediate representation (`lecture.json`) that cleanly drives multiple downstream renderers (slides, audio, and video) from one source of truth.
- **What I'd do differently today**:
  - Migrate from the legacy `google-generativeai` SDK and `gemini-1.5-flash-001` to the unified `google-genai` SDK with Gemini 2.5 Flash.
  - Replace Pillow text-on-black-background slides with HTML/CSS templates rendered via headless Playwright/Chromium (or Marp) so diagrams, code blocks, and tables render cleanly.
  - Convert the notebook into a CLI script with cached intermediate artifacts so you can tweak one slide's script or voice without regenerating the entire deck.
