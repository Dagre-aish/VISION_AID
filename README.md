# Vision Aid — Multilingual AI Scene & Expression Assistant

**Vision Aid** is a portable, wireless vision-to-audio assistive system designed for blind and visually impaired users. It captures live camera frames from a mobile device (or future ESP32-S3 hardware), analyzes scenes, objects, and facial expressions locally using **Microsoft Florence-2**, translates descriptions offline into **Hindi** and **Marathi**, and delivers natural neural speech audio over any network.

## Key Features

* **Rich Scene & Facial Expression Understanding:** Uses Microsoft's `Florence-2-base` (`<MORE_DETAILED_CAPTION>`) to describe surroundings, spatial layout, actions, and human facial expressions.
* **100% Offline Multilingual Translation:** Runs local `Helsinki-NLP` MarianMT neural translation models for **Hindi (`hi`)** and **Marathi (`mr`)** with zero external API rate limits.
* **Natural Neural Indian Voices:** Synthesizes clear, human-like audio via Microsoft Edge neural TTS (`en-IN-NeerjaNeural`, `hi-IN-SwaraNeural`, `mr-IN-AarohiNeural`).
* **Remote Mobile Access Anywhere:** Exposes the local FastAPI server over an encrypted HTTPS tunnel (`Cloudflare Quick Tunnel`) so a smartphone works over 4G/5G mobile data or external Wi-Fi.
* **Accessible Blind-First UI:** Features high-contrast language toggles, audio status cues, and a full-width capture trigger with automatic client-side image compression.

## Tech Stack & Models

| Component | Model / Library | License | Role |
| :--- | :--- | :--- | :--- |
| **Vision-Language Model** | `microsoft/Florence-2-base` | MIT | Generates detailed scene & facial expression captions |
| **English to Hindi NMT** | `Helsinki-NLP/opus-mt-en-hi` | CC-BY-4.0 | Offline neural translation to Hindi |
| **English to Marathi NMT** | `Helsinki-NLP/opus-mt-en-mr` | CC-BY-4.0 | Offline neural translation to Marathi |
| **Neural Text-to-Speech** | `edge-tts` | Free / Open | Streams MP3 neural voice audio to the client |
| **Backend API** | `FastAPI` + `Uvicorn` | MIT / BSD | Serves the mobile UI and `/describe` inference endpoint |
| **Remote HTTPS Tunnel** | `cloudflared` | Apache-2.0 | Provides global HTTPS access to `127.0.0.1:8000` |

## Project Structure

```text
VISION-AID/
├── vision_ai.py       # Florence-2 model initialization and <MORE_DETAILED_CAPTION> inference
├── web_test.py        # FastAPI server, offline translators, edge-tts, and mobile web UI
└── README.md          # Project documentation and startup guide
```

## Installation & Setup

1. **Clone the repository and create a virtual environment:**

   ```bash
   git clone https://github.com/<your-username>/vision-aid.git
   cd vision-aid
   python -m venv .venv
   ```

2. **Activate the virtual environment:**

   * **Windows (PowerShell):**

     ```powershell
     .venv\Scripts\Activate.ps1
     ```

   * **Linux / macOS:**

     ```bash
     source .venv/bin/activate
     ```

3. **Install Python dependencies:**

   ```bash
   pip install torch torchvision transformers pillow fastapi uvicorn python-multipart edge-tts sentencepiece sacremoses
   ```

4. **Install Cloudflare Tunnel (for remote mobile access):**

   * **Windows (`winget`):**

     ```powershell
     winget install --id Cloudflare.cloudflared
     ```

   * **macOS (`brew`):**

     ```bash
     brew install cloudflared
     ```

## Quick Start Guide

Every time you start a session, run the local AI server and the remote tunnel in two separate terminals:

### 1. Start the Local AI Backend

```bash
python web_test.py
```

Wait until all models finish loading and the console outputs:

```text
All models ready!
INFO:     Uvicorn running on http://127.0.0.1:8000
```

### 2. Start the Remote HTTPS Tunnel

Open a second terminal and run:

```bash
cloudflared tunnel --url http://127.0.0.1:8000
```

Copy the generated `https://<random-subdomain>.trycloudflare.com` URL printed in the terminal box.

### 3. Connect Your Phone

1. Open the `https://....trycloudflare.com` link directly in **Chrome** (Android) or **Safari** (iOS). *(Avoid in-app browsers such as WhatsApp's built-in viewer, which restrict camera permissions.)*
2. Grant **Camera** permission when prompted.
3. Select **English**, **हिंदी**, or **मराठी** at the top and tap **TAP TO CAPTURE**.

## Notes on Remote Tunneling & Deployment

* **Temporary Quick Tunnel URLs:** Account-less `trycloudflare.com` URLs expire whenever `cloudflared` is stopped (`Ctrl + C`) or the host machine restarts. Re-running Step 2 generates a fresh HTTPS link automatically.
* **Example Tunnel URL Format:** `https://fabrics-lending-conditional-refused.trycloudflare.com`
* **Host Power Settings:** When operating remotely over mobile data while the host laptop remains at home, set the host OS power plan to **Never sleep when plugged in**.
* **Future Hardware Roadmap:** The `/describe` (`POST`, `multipart/form-data`) endpoint is ready to accept JPEG frames directly from an **ESP32-S3** camera module with I2S audio output.
