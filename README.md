# TINY - Hausa Voice Tutor (V2)

TINY is a voice-to-voice conversational AI designed to help users practice and learn the Hausa language. 

## 📺 Demo
https://github.com/user-attachments/assets/6f88f6a2-57b9-4f13-8f08-8a7415d227f8
https://youtu.be/J18V6dE3tcU

## 🚀 What's New in V2?
*   **Dynamic Modes:** Switch between "Strict Tutor", "Chatty Friend", and "Market Roleplay" directly in the UI.
*   **Topic Injection:** Tell TINY what to talk about (e.g., "Food", "Football") and it adapts the vocabulary.
*   **Session Memory:** TINY remembers the conversation history and context.
*   **Auto-Loop (Push-to-Talk):** The moment you stop recording, TINY automatically processes the audio, replies, and generates speech. No "Send" button required.
*   **Resilience:** Implemented exponential backoff to handle Gemini API `503 UNAVAILABLE` errors seamlessly.

## 🏗️ Architecture
1. **Ears (ASR):** `NCAIR1/Hausa-ASR` (Whisper Small fine-tuned for Hausa).
2. **Brain (LLM):** `Google Gemini API` (Forces JSON output for structured responses).
3. **Mouth (TTS):** `facebook/mms-tts-hau`.

## ⚙️ Tech Stack
*   **UI:** Gradio
*   **Environment:** Kaggle (GPU T4 x2) 
*   **Tunneling:** Cloudflare Tunnel

## 🛠️ How to Run
1. Clone this repository or upload the `.ipynb` file to Kaggle.
2. **Hugging Face Token:** The ASR model is gated. You need an HF token.
3. **Gemini API Key:** Add your Gemini API key to Kaggle Secrets as `GEMINI_API_KEY`.
4. Run the cells. Use Cloudflare to tunnel the Gradio app to a public URL.

## ⚠️ Known Limitations
*   **TTS Quality:** The Meta TTS model is robotic and struggles with Hausa's tonal intonation.
*   **Push-to-Talk Only:** True continuous listening (VAD) was parked for V3 to improve latency and give learners thinking time.
*   **Temporary Memory:** Chat history is stored in memory and resets when the Kaggle session ends.

## 🔮 Future Work (V3)
*   Fine-tune a TTS model (e.g., XTTS-v2) on native Hausa audio.
*   Implement UI redesign to look like a mobile messaging app.
*   Add scenario-based learning (e.g., context setting before the AI speaks).
