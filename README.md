# 🇳🇬 Hausa Voice Tutor (Prototype)

A voice-to-voice conversational AI designed to help users practice and learn the Hausa language. 

## 📺 Demo
https://youtu.be/m0M-_EUoP0Y

## 🏗️ Architecture
This project uses a three-part pipeline:
1. **Ears (ASR):** `NCAIR1/Hausa-ASR` (Fine-tuned Whisper) converts spoken Hausa to text.
2. **Brain (LLM):** `Google Gemini API` processes the text and generates a conversational, beginner-friendly response.
3. **Mouth (TTS):** `facebook/mms-tts-hau` converts the AI's text response back into audio.

## ⚙️ Tech Stack
*   **UI:** Gradio
*   **Environment:** Kaggle (GPU T4 x2) 
*   **Tunneling:** Cloudflare Tunnel
*   **Libraries:** `transformers`, `torch`, `google-genai`, `librosa`

## 🚀 How to Run Locally / on Kaggle

1. Clone this repository or upload the `.ipynb` file to Kaggle.
2. **Hugging Face Token:** The ASR model is a gated model. You need a Hugging Face account, must accept the terms on the `NCAIR1/Hausa-ASR` model page, and get a Read token.
3. **Gemini API Key:** Get a free API key from Google AI Studio.
4. Add your keys to the notebook (replace the placeholders).
5. Run the cells. The Gradio app will launch on a local port. Use Cloudflare to tunnel it to a public URL.

## ⚠️ Known Limitations (V1)
*   **TTS Quality:** The Meta TTS model is robotic and does not handle Hausa's tonal intonation perfectly.
*   **Push-to-Talk:** The app requires the user to click "Record" and "Send". It does not have continuous listening (VAD) yet.
*   **ASR Errors:** The speech recognition sometimes mishears words. The UI includes an editable text box to fix this before the LLM processes it.

## 🔮 Future Work (V2)
*   Fine-tune a TTS model (e.g., XTTS-v2) on native Hausa audio for natural pronunciation.
*   Implement continuous audio streaming and VAD for real-time conversation.
*   Add a memory system so the tutor remembers previous lessons.
