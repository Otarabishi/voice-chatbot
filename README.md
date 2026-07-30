# Voice-to-Voice AI Chatbot Pipeline

A complete end-to-end voice application that transcribes user speech, processes it through Cohere's Large Language Model (LLM), and converts the response back into natural speech.

## Features

- **Speech-to-Text (STT):** Converts input audio (`.wav`) into text using OpenAI Whisper.
- **LLM Processing:** Generates context-aware responses using Cohere's `command-r-08-2024` model.
- **Text-to-Speech (TTS):** Synthesizes the generated text response into an audio file using Google Text-to-Speech (`gTTS`).

## Tech Stack

- **Language:** Python 3.x
- **Libraries:** `openai-whisper`, `cohere`, `gtts`
- **External Dependency:** `FFmpeg`

## Prerequisites

1. Install `FFmpeg` on your operating system (if running locally).
2. Install required dependencies:

```bash
pip install openai-whisper cohere gtts
