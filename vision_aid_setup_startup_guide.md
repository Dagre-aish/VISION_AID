# Vision Aid — Project Overview & Startup Guide

An AI-powered assistive vision system designed for blind and visually impaired users. It captures live camera scenes, understands objects, surroundings, and facial expressions, translates descriptions into **English, Hindi, or Marathi** completely offline, and speaks them aloud in natural neural Indian voices.

---

## 1. Tech Stack & Models Used

| Component | Technology / Model | License | Purpose |
| :--- | :--- | :--- | :--- |
| **Vision & Expression AI** | `microsoft/Florence-2-base` | MIT (Commercial OK) | Generates detailed scene and facial expression descriptions (`<MORE_DETAILED_CAPTION>`) |
| **Hindi Translator** | `Helsinki-NLP/opus-mt-en-hi` | CC-BY-4.0 | Offline English $\rightarrow$ Hindi neural translation (no API rate limits) |
| **Marathi Translator** | `Helsinki-NLP/opus-mt-en-mr` | CC-BY-4.0 | Offline English $\rightarrow$ Marathi neural translation (no API rate limits) |
| **Neural Voice (TTS)** | `edge-tts` (`Neerja`, `Swara`, `Aarohi`) | Open / Free | Natural-sounding Indian English, Hindi, and Marathi speech audio |
| **Backend Server** | `FastAPI` + `Uvicorn` + `PyTorch` | MIT / BSD | Hosts the web interface and `/describe` inference endpoint on `127.0.0.1:8000` |
| **Remote Access** | `Cloudflare Quick Tunnel` (`cloudflared`) | Free | Exposes `localhost:8000` over encrypted `https://` so your phone works anywhere on 4G/5G |

---

## 2. Project Files

* **`vision_ai.py`** — Loads `Florence-2-base` and runs `<MORE_DETAILED_CAPTION>` inference on uploaded or captured images.
* **`web_test.py`** — Runs the FastAPI server, offline Hindi/Marathi translators, neural TTS generator, and the mobile-friendly remote camera web app.

---

## 3. Quick Start Checklist (When You Come Back)

Every time you restart your laptop or close PyCharm, follow these **3 steps** to bring the remote system back online:

### Step 1: Start the AI Server in PyCharm
1. Open the **`VISION AID`** project in PyCharm.
2. Right-click **`web_test.py`** and click **Run 'web_test'**.
3. Wait until the **Run** console displays:
   ```text
   All models ready!
   INFO:     Uvicorn running on http://127.0.0.1:8000
   ```

### Step 2: Start the Remote Tunnel
1. Open the **Terminal** tab (`>_`) at the bottom of PyCharm (make sure `(.venv)` is active).
2. Run:
   ```bash
   cloudflared tunnel --url http://127.0.0.1:8000
   ```
3. Look inside the ASCII box printed in the terminal for your live public link:
   ```text
   https://<random-words>.trycloudflare.com
   ```

### Step 3: Open on Your Phone
1. Send that `https://....trycloudflare.com` link to your phone (or open it directly in **Chrome** or **Safari**—avoid in-app browsers like WhatsApp's built-in viewer so camera permissions work).
2. Allow camera access when prompted.
3. Choose **English**, **हिंदी**, or **मराठी** at the top, and tap **TAP TO CAPTURE**.

---

## 4. About Your Remote Link

* **Previous Session Link:** `https://fabrics-lending-conditional-refused.trycloudflare.com`
* **Important Note on Quick Tunnels:** Account-less `trycloudflare.com` links are **temporary**. Whenever you stop `cloudflared` (with `Ctrl + C`) or restart your computer, Cloudflare generates a **new random `https://....trycloudflare.com` URL** in Step 2.
* **Keep Laptop Awake:** If you leave your laptop at home while testing remotely on mobile data, set Windows Power & Sleep settings to **Never sleep when plugged in**.

---

## 5. Installed Packages Reference (`.venv`)

If you ever need to recreate the virtual environment from scratch:

```bash
pip install torch torchvision transformers pillow fastapi uvicorn python-multipart edge-tts sentencepiece sacremoses
```