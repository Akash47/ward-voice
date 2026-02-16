# Deployment Guide — Hackathon Edition

Quick setup to get Ward Voice running locally with **Ollama + Qwen2.5** (no cloud API needed).  
Three components: **Backend Server**, **Raspberry Pi Client**, **Mobile App**.

---

## Prerequisites

| Tool | Version | Install | Purpose |
|------|---------|---------|---------|
| Python | 3.11+ | [python.org](https://python.org) | Backend + Pi client |
| Ollama | 0.5+ | [ollama.com](https://ollama.com) | Local LLM server |
| Node.js | 18+ | [nodejs.org](https://nodejs.org) | Mobile app |
| Expo CLI | latest | `npm install -g expo-cli` | React Native tooling |
| Expo Go app | latest | App Store / Play Store | Demo phone |
| Git | any | [git-scm.com](https://git-scm.com) | Version control |

### Hardware for Pi Demo

| Component | Recommendation | Where to Get |
|-----------|---------------|-------------|
| Raspberry Pi 4B or 5 | 4GB+ RAM | Any electronics shop |
| USB microphone | Any USB mic (or ReSpeaker HAT) | Amazon |
| Speaker | 3.5mm or USB speaker | Amazon |
| USB-C power supply | Official Pi PSU | Pi shop |
| microSD card | 32GB+ with Raspberry Pi OS (64-bit) | Any |

---

## Step 1: Ollama + Qwen2.5 Setup

This is the most important step — the LLM engine that powers all AI features.

### Install Ollama

**Windows:**
```powershell
# Download and install from https://ollama.com/download/windows
# After install, Ollama runs as a service on localhost:11434
```

**Mac:**
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

**Linux:**
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### Pull Qwen2.5 Model

```bash
ollama pull qwen2.5:7b
```

> This downloads ~4.7GB. Takes a few minutes on fast internet.

### Verify

```bash
ollama run qwen2.5:7b "Hello, I am Ward Voice. Classify this intent: Bed 5 needs cleaning"
```

Expected: A response classifying the intent as cleaning-related.

### Pre-Warm (before demo)

```bash
ollama run qwen2.5:7b "hello"
```

> First inference loads the model into memory (~5s). Subsequent calls are fast (200-600ms).

### Optional: Whisper for STT

If you want local speech-to-text (instead of sending audio as text):

```bash
pip install faster-whisper
# Or use Ollama's whisper if available:
# ollama pull whisper
```

---

## Step 2: Environment Variables

Create `backend/.env`:

```env
# LLM Configuration (Ollama — local, no API key needed)
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=qwen2.5:7b

# Database
DB_PATH=wardvoice.db

# Auth
JWT_SECRET=hackathon-secret-change-in-prod
JWT_EXPIRE_HOURS=12

# Server
PORT=8000
HOST=0.0.0.0
LOG_LEVEL=INFO

# Demo mode (set true for cached responses if LLM is slow)
DEMO_MODE=false

# STT/TTS (local engines)
STT_ENGINE=faster-whisper
STT_MODEL=base
TTS_ENGINE=piper
```

Create `mobile/.env`:

```env
API_URL=http://<your-local-ip>:8000
```

Create `pi_client/.env`:

```env
SERVER_URL=ws://<your-local-ip>:8000/ws/voice
STAFF_ID=N001
STAFF_PIN=1234
WAKE_WORD=hey_ward
SAMPLE_RATE=16000
```

> **Finding your IP:** Run `ipconfig` (Windows) or `ifconfig` (Mac/Linux). Use the IPv4 address on your WiFi network (e.g., `192.168.1.42`). All devices must be on the **same WiFi network**.

---

## Step 3: Backend Setup

```bash
cd backend
python -m venv .venv

# Windows
.venv\Scripts\activate
# Mac/Linux
source .venv/bin/activate

pip install -r requirements.txt
python seed.py

# Generate audio earcon files for hands-free feedback
cd ..
python tools/generate_earcons.py
cd backend

python main.py
```

Expected output:
```
✅ Database seeded at wardvoice.db with 11 staff (incl. 2 leadership), 10 tickets, 15 assets, 15 patient events, 5 notifications.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

Verify:
1. Open `http://localhost:8000/docs` — Swagger UI should load
2. Test Ollama connection: the backend will auto-check on startup

---

## Step 4: Raspberry Pi Client Setup

### Pi OS Setup (one-time)

1. Flash **Raspberry Pi OS (64-bit)** to microSD using [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
2. Enable SSH and WiFi during imaging (set same network as your laptop)
3. Boot Pi, SSH in: `ssh pi@raspberrypi.local`

### Install Pi Client

```bash
# On the Raspberry Pi:
sudo apt update
sudo apt install -y python3-pip python3-venv portaudio19-dev espeak-ng

cd ~
git clone <your-repo-url> WardVoice
cd WardVoice/pi_client

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Configure Audio

```bash
# List audio devices
arecord -l    # Find your USB mic
aplay -l      # Find your speaker

# Test mic
arecord -d 5 test.wav
aplay test.wav
```

### Run Pi Client

```bash
cd ~/WardVoice/pi_client
source .venv/bin/activate
python main.py
```

Expected output:
```
🔊 Ward Voice Pi ready. Say 'Hey Ward' to start.
🟢 Connected to server at ws://192.168.1.42:8000/ws/voice
🔐 Authenticated as N001 (Nurse Priya)
```

### Auto-Start on Boot (optional)

```bash
# Add to /etc/rc.local or create a systemd service:
sudo nano /etc/systemd/system/wardvoice.service
```

```ini
[Unit]
Description=Ward Voice Pi Client
After=network.target

[Service]
User=pi
WorkingDirectory=/home/pi/WardVoice/pi_client
ExecStart=/home/pi/WardVoice/pi_client/.venv/bin/python main.py
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable wardvoice
sudo systemctl start wardvoice
```

---

## Step 5: Mobile App Setup

```bash
cd mobile
npm install
npx expo start
```

- Scan the QR code with **Expo Go** on your phone
- Or press `w` to open in web browser

---

## Step 6: Verify End-to-End

### Pi → Server → Pi (Voice round-trip)

1. Say **"Hey Ward"** to Pi → should hear [WAKE chime], blue LED
2. Say **"Who is on duty?"** → should hear [THINKING ticks], then roster spoken back with [SUCCESS arpeggio]
3. Wait 120 seconds → should hear [SESSION_END tone], green LED returns
4. Check backend logs → should see transcription + agent call

### Mobile → Server (REST)

1. Login as **N001 / PIN 1234** → Dashboard loads
2. Say **"Hey Ward, I need a wheelchair"** → Asset list card appears

### Leadership (Mobile)

1. Login as **L001 / PIN 9999** → Leadership dashboard
2. Say "Show me ward KPIs" → KPI card with metrics

---

## Project Structure

```
WardVoice/
├── backend/
│   ├── main.py                # FastAPI app + WebSocket handlers
│   ├── seed.py                # Database seeder
│   ├── requirements.txt
│   ├── .env
│   ├── wardvoice.db           # SQLite (auto-created)
│   ├── auth/
│   │   ├── jwt_handler.py
│   │   └── rbac.py
│   ├── agents/
│   │   ├── base_agent.py
│   │   ├── orchestrator.py    # Conversation manager + agent router
│   │   ├── ticket_agent.py
│   │   ├── asset_agent.py
│   │   ├── shift_agent.py
│   │   ├── fatigue_agent.py
│   │   ├── summary_agent.py   # MCP-integrated
│   │   └── event_bus.py       # In-process pub/sub
│   ├── llm/
│   │   ├── ollama_client.py   # Ollama + Qwen2.5 wrapper
│   │   └── fallback.py        # Keyword-based fallback
│   ├── voice/
│   │   ├── stt.py             # Whisper.cpp / faster-whisper
│   │   ├── tts.py             # Piper TTS / espeak-ng
│   │   ├── session.py         # Conversation session manager
│   │   ├── earcons.py         # Audio earcon player
│   │   ├── confirmation.py    # Voice-only confirmation handler
│   │   ├── error_recovery.py  # Voice error recovery
│   │   └── earcons/           # Generated .wav earcon files (9 files)
│   ├── models/
│   │   ├── schemas.py
│   │   └── database.py
│   ├── routes/
│   │   ├── voice.py           # POST /api/voice
│   │   ├── ws_voice.py        # WebSocket /ws/voice (Pi streaming)
│   │   ├── auth_routes.py
│   │   ├── tickets.py
│   │   ├── assets.py
│   │   ├── resources.py
│   │   ├── events.py
│   │   └── notifications.py
│   └── services/
│       ├── audit.py
│       └── notification.py
├── pi_client/
│   ├── main.py                # Pi entry point
│   ├── wake_word.py           # Wake word detection
│   ├── audio_capture.py       # Mic input handler
│   ├── audio_playback.py      # Speaker output handler
│   ├── ws_client.py           # WebSocket client to server
│   ├── led_status.py          # LED/display feedback (optional)
│   ├── requirements.txt
│   └── .env
├── mobile/
│   ├── App.tsx
│   ├── package.json
│   ├── app.json
│   ├── .env
│   ├── src/
│   │   ├── screens/
│   │   │   ├── LoginScreen.tsx
│   │   │   ├── DashboardScreen.tsx
│   │   │   ├── VoiceScreen.tsx
│   │   │   └── LeadershipScreen.tsx
│   │   ├── components/
│   │   │   ├── VoiceButton.tsx
│   │   │   ├── ResultCard.tsx
│   │   │   ├── ConfirmationCard.tsx
│   │   │   ├── KPICard.tsx
│   │   │   ├── EventChainCard.tsx
│   │   │   └── NotificationBadge.tsx
│   │   ├── services/
│   │   │   ├── api.ts
│   │   │   └── auth.ts
│   │   └── types/
│   │       └── index.ts
│   └── assets/
├── tools/
│   └── generate_earcons.py    # Generates earcon .wav files
└── docs/
```

---

## Backend Dependencies (`requirements.txt`)

```
fastapi==0.109.0
uvicorn[standard]==0.27.0
websockets==12.0
python-dotenv==1.0.0
pyjwt==2.8.0
langchain==0.1.5
langchain-community==0.0.16
pydantic==2.5.3
python-multipart==0.0.6
httpx==0.26.0
mcp==1.0.0
faster-whisper==0.10.0
piper-tts==1.2.0
sounddevice==0.4.6
numpy==1.26.3
soundfile==0.12.1
pygame==2.5.2
```

## Pi Client Dependencies (`pi_client/requirements.txt`)

```
websockets==12.0
sounddevice==0.4.6
numpy==1.26.3
pvporcupine==3.0.0
pygame==2.5.2
python-dotenv==1.0.0
```

## Mobile Dependencies (key packages)

```
expo ~50.0.0
react-native
expo-av                  # Audio recording
expo-secure-store        # Token storage
axios                    # HTTP client
@react-navigation/native # Navigation
@react-navigation/stack
react-native-paper       # UI components
```

---

## Docker (Optional — Backend Only)

```yaml
# docker-compose.yml
version: '3.8'
services:
  backend:
    build: ./backend
    ports:
      - "8000:8000"
    env_file: ./backend/.env
    volumes:
      - ./backend/wardvoice.db:/app/wardvoice.db
    depends_on:
      - ollama
  
  ollama:
    image: ollama/ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama
    deploy:
      resources:
        reservations:
          devices:
            - capabilities: [gpu]  # Optional GPU acceleration

volumes:
  ollama_data:
```

```bash
docker compose up --build
# Then pull model inside container:
docker exec -it wardvoice-ollama-1 ollama pull qwen2.5:7b
```

> Pi client and mobile app still run locally — just point to the Docker host IP.

---

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| `Connection refused :11434` | Ollama not running | Start Ollama: `ollama serve` |
| Model not found | Qwen2.5 not pulled | `ollama pull qwen2.5:7b` |
| Slow first response | Model loading into memory | Pre-warm: `ollama run qwen2.5:7b "hello"` |
| Pi mic not working | Wrong audio device | `arecord -l` to find device, set in config |
| Pi can't connect | Wrong server IP | Check `ipconfig`, update `pi_client/.env` |
| `Connection refused` on mobile | Wrong API URL | Use LAN IP, not `localhost` |
| `Module not found` | Dependencies missing | `pip install -r requirements.txt` |
| `Port 8000 in use` | Another process | Kill it or change PORT in `.env` |
| Expo won't connect | Different WiFi | Ensure phone, laptop, Pi on same network |
| SQLite locked | Multiple processes | Stop all, delete `.db`, re-seed |
| Wake word not detecting | Background noise | Speak louder/closer, or lower threshold |
| TTS sounds robotic | Using espeak fallback | Install Piper TTS for natural voice |

---

## Demo Day Checklist

- [ ] Ollama running and Qwen2.5 pre-warmed (`ollama run qwen2.5:7b "hello"`)
- [ ] Backend running and verified (`/docs` loads)
- [ ] Database freshly seeded (clean data — 11 staff)
- [ ] Audio earcons generated (`backend/voice/earcons/` has 9 .wav files)
- [ ] Raspberry Pi powered on, green LED, [WAKE chime] on "Hey Ward"
- [ ] Pi voice round-trip tested (say something → hear earcons + spoken response)
- [ ] Pi volume adequate for demo room (test from 2 meters away)
- [ ] Mobile app connected (login works)
- [ ] Phone charged and on same WiFi as laptop and Pi
- [ ] `DEMO_MODE=false` — but `DEMO_MODE=true` fallback tested
- [ ] Presentation slides loaded
- [ ] Device 1: Raspberry Pi (Nurse N001 — primary demo device, fully hands-free)
- [ ] Device 2: Mobile — Doctor (D001 / PIN 5678)
- [ ] Device 3: Mobile — Manager (M001 / PIN 4321)
- [ ] Device 4: Mobile — Leadership (L001 / PIN 9999)
- [ ] Event chaining demo rehearsed (discharge cascade)
- [ ] Voice confirmation tested ("say yes" → action completes)
- [ ] Backup: mobile voice input tested in case Pi voice fails

---

## Demo Login Credentials

| User ID | Name | Role | PIN | Device | Use In Demo |
|---------|------|------|-----|--------|-------------|
| D001 | Dr. Vikram Patel | DOCTOR | 5678 | Mobile + Pi | Rounds, discharge, bed summaries, clinical notes |
| N001 | Priya Sharma | NURSE | 1234 | Raspberry Pi + Mobile | Voice commands, tickets, discharge cascade |
| M001 | Ravi Menon | MANAGER | 4321 | Mobile | Fatigue, redistribution |
| L001 | Dr. Anita Sharma | LEADERSHIP (CNO) | 9999 | Mobile | KPIs, cross-ward comparison |

---

*Last Updated: February 14, 2026 — v5.0 (5 personas incl. Doctor, Hands-free UX, Audio Earcons, Ollama + Qwen2.5, Raspberry Pi, local-first)*
