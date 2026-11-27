# english_learning_exe
# Remember_English

Vocabulary Memorizer is a PyQt6 desktop app for English vocabulary and sentence study.
It uses Excel files as learning projects and includes spelling practice, flashcards,
preview/browse modes, TTS playback, TTS cache management, subtitle audio extraction,
and MP3 export tools.

## Main Modules

- `main.py`: application entry point and main study workflow.
- `settings_dialog.py`: Preferences dialog and persistent app settings.
- `excel_viewer.py`: Excel project viewer and batch editing tools.
- `file_list_dialog.py`: project list, categories, favorites, and file metadata.
- `tts_engine.py`: text-to-speech generation, playback, preloading, and cache helpers.
- `cache_manager_dialog.py`: TTS cache review, cleanup, import, and export.
- `audio_exporter.py`: export study content and cached/generated audio to MP3.
- `subtitle_audio_extractor.py`: extract and split audio from subtitle/video material.
- `utils.py` and `config.py`: shared persistence, paths, workbook, and database helpers.

## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

FFmpeg is required for subtitle audio extraction and MP3 export. Install it separately
and make sure `ffmpeg` is available in `PATH`.

Packaged build: `python build.py` produces two files in `dist/`: `VocabularyMemorizer.exe`
and the add-on `ffmpeg.exe`. For Tools > Export to MP3, put `ffmpeg.exe` in the same folder
as `VocabularyMemorizer.exe` (no PATH setup needed).

## Run

```powershell
python main.py
```

## Build

```powershell
python build.py
```

## Repository Contents

This repository intentionally tracks source code and build metadata only. Runtime data
and generated artifacts are ignored, including:

- `data_files/`
- `app_data/`
- `priority_sentences.db`
- `build/`
- `dist/`
- generated `.exe`, `.mp3`, and `.wav` files
