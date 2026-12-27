<div align="center">

# ✦ Vela

### Chat. Imagine. Create. Enhance. Talk.

A fluid, no-login AI workspace that runs in your browser, built as a single HTML file.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![No Build](https://img.shields.io/badge/Build-Not%20Required-brightgreen)
![No Login](https://img.shields.io/badge/Login-Not%20Required-5cd3e0)

</div>

---

## 📖 Overview

**Vela** brings AI chat, image generation, video creation, media enhancement and voice conversation into one "Liquid Glass" interface. It needs no account, backend or installation.

## ✨ Features

### 💬 AI Chat
- Live token streaming (on supported providers) with automatic provider failover
- Five personas: Balanced, Friendly Hinglish, Creative Writer, Senior Engineer and Concise
- Custom instructions, chat history and chat export
- Bring your own OpenAI-compatible API

### 🎨 HD Image Studio
- FLUX.1 Schnell, Z-Image Turbo, Pollinations and AI Horde engines
- Style presets including Photorealistic, Cinematic, Anime, Watercolor and Film Noir
- Aspect ratios: 1:1, 16:9, 9:16, 4:3 and 3:2
- Prompt enhancer, seed control and a creations gallery

### 🎬 Video Studio
- **Text-to-Video:** MP4 clips generated with LTX-Video
- **Photo-to-Motion:** zoom, pan and drift effects with optional overlays, up to 1080p

### 🔍 Ultra HD Enhancer
- Photo upscaling at 2×, 3× and 4×, with PNG, WebP or JPEG export
- Video enhancement presets with export up to 1440p

### 🎙️ Voice Mode
- Speech-to-text input and spoken replies
- Hands-free conversation loop
- Multiple languages, including English and Hindi

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Chat | Kilo Gateway, Pollinations, LLM7 |
| Image | Hugging Face Spaces, Pollinations, AI Horde |
| Video | LTX-Video, Canvas API, MediaRecorder |
| Voice | Web Speech API |
| Storage | localStorage |

## 🚀 Getting Started

```bash
git clone https://github.com/YOUR_USERNAME/vela-ai.git
cd vela-ai
python -m http.server 8000
```

Open `http://localhost:8000/updated-vela-ai.html` in your browser.

> A recent version of Chrome or Edge is recommended for voice features.

### Deploy on GitHub Pages
1. Rename `updated-vela-ai.html` to `index.html`.
2. Go to **Settings → Pages**.
3. Select **Deploy from a branch**, choose `main` and save.

## ⚙️ Configuration

Open **Preferences** inside the app to choose a chat provider or persona. For a custom provider, enter:

| Field | Example |
|---|---|
| Base URL | `https://api.groq.com/openai/v1` |
| API Key | Your own key |
| Model ID | A model supported by your provider |

## 🔒 Privacy

- Chats and settings are saved in your browser's `localStorage`.
- Prompts are sent to third-party AI providers, so avoid sharing sensitive information.
- A custom API key is also stored locally in your browser. Do not use it on a shared device.

## ⚠️ Limitations

- AI features require an internet connection.
- Free services may have rate limits, queues or downtime.
- Voice and video export support varies between browsers.

## 🤝 Contributing

Contributions are welcome. Fork the repository, create a feature branch and open a pull request.

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<div align="center">

Made with ❤️ by **YOUR_NAME**

⭐ Star this repo if you find it useful!

</div>
