# Ward Voice Orchestrator — System Architecture

> **One-liner:** A conversational AI assistant for hospital ward staff — speak to the ward, and it acts. Runs locally on Ollama + Qwen2.5 with Raspberry Pi kiosk and mobile clients.

---

## Table of Contents

1. [Problem & Goals](#1-problem--goals)
2. [What Makes This Different](#2-what-makes-this-different)
3. [Personas & Permissions](#3-personas--permissions)
4. [System Architecture](#4-system-architecture)
5. [Hardware — Raspberry Pi Kiosk](#5-hardware--raspberry-pi-kiosk)
6. [Conversational Voice Pipeline](#6-conversational-voice-pipeline)
7. [LLM Engine — Ollama + Qwen2.5](#7-llm-engine--ollama--qwen25)
8. [Orchestrator Deep Dive](#8-orchestrator-deep-dive)
9. [Agent-to-Agent Design](#9-agent-to-agent-design)
10. [Specialist Agents (Detailed)](#10-specialist-agents-detailed)
11. [Use Case Chaining & Event Flows](#11-use-case-chaining--event-flows)
12. [RBAC & Policy Engine](#12-rbac--policy-engine)
13. [Sequence Diagrams (Key Flows)](#13-sequence-diagrams-key-flows)
14. [Hands-Free UX Design & Safety Flows](#14-hands-free-ux-design--safety-flows)
15. [Notification System](#15-notification-system)
16. [Audit & Observability](#16-audit--observability)
17. [Error Handling & Edge Cases](#17-error-handling--edge-cases)
18. [Message Contracts (Summary)](#18-message-contracts-summary)
19. [Data Model](#19-data-model)
20. [API Reference](#20-api-reference)
21. [Tech Stack & Project Structure](#21-tech-stack--project-structure)
22. [Client Interfaces (Pi + Mobile)](#22-client-interfaces-pi--mobile)
23. [Demo Strategy — Value-Ordered](#23-demo-strategy--value-ordered)
24. [Build Plan](#24-build-plan)
25. [Future Roadmap](#25-future-roadmap)

---

## 1. Problem & Goals

### The Problem

Hospital ward staff spend **2-3 hours per shift** on coordination overhead — phone calls, WhatsApp messages, walking to find equipment, filling forms, reading handoff charts. Their hands are busy with patient care. Their eyes are on patients. The only interface they have free is **their voice**.

### Goals

| # | Goal | Metric |
|---|------|--------|
| G1 | **Zero-form operations** — any task via voice | Demo: 5+ use cases voice-only |
| G2 | **Local-first AI** — no cloud dependency for inference | Ollama + Qwen2.5 on local hardware |
| G3 | **Conversational, not transactional** — multi-turn dialogue, follow-ups, context | Demo: natural conversation flow |
| G4 | **Ward-mounted + mobile** — Raspberry Pi kiosk AND phone app | Demo: Pi device + phone side-by-side |
| G5 | **Agent cascade** — one command triggers coordinated multi-agent workflows | Demo: discharge → 7 automated actions |
| G6 | **Role-aware intelligence** — same question, different depth per persona | Demo: nurse vs manager vs CNO |
| G7 | **Safety by design** — confirmation, RBAC, audit, disclaimers | Demo: denial + audit trail |

### Why This Matters at the Hackathon

Most hackathon healthcare demos show a chatbot answering medical questions. **We're not doing that.** We're showing operational workflow automation — the boring, expensive, error-prone coordination that hospitals actually need to fix. The AI doesn't practice medicine. It runs the ward.

---

## 2. What Makes This Different

### Conversational-First, Not Form-First

This isn't a mobile app with a voice button. **Voice is THE interface.** The Raspberry Pi sits on the ward — always listening (after wake-word). Staff walk up and talk to it like a colleague:

```
Nurse:  "Hey Ward, bed 5 patient just discharged"
Ward:   "Got it. I'll create a cleaning ticket for bed 5 and assign Lakshmi — 
         she's in Zone 1 with the lowest load. Should I also release the 
         O2 cylinder and monitor from bed 5?"
Nurse:  "Yes, release everything"
Ward:   "Done. Cleaning ticket TK-011 created, O2 cylinder and monitor released. 
         Lakshmi has been notified. Anything else?"
Nurse:  "No, thanks"
Ward:   "You're welcome. Bed 5 is on track."
```

Or a doctor doing morning rounds:

```
Doctor: "Hey Ward, summarize bed 12"
Ward:   "Bed 12. BP trending high — 160/95 this morning. Creatinine 1.4, 
         eGFR 52. Scheduled for CT angiogram today — NPO from 10 AM. 
         Alert flagged: BP trend needs review. Anything you'd like to order?"
Doctor: "Order a repeat creatinine before the CT. Hold furosemide until 
         post-contrast hydration is done."
Ward:   "Repeat creatinine ordered. Note added: hold furosemide until 
         post-contrast hydration complete. Lab and pharmacy notified. 
         Next bed?"
Doctor: "Yes, bed 5"
Ward:   "Bed 5, post-angioplasty day 1. Vitals improving — BP 130/78. 
         Troponin normal. Fit for discharge when you're ready."
```

That's **3 exchanges, 7 automated actions, 10 seconds.** Today this takes 4 phone calls, 3 WhatsApp messages, and 15 minutes.

### Local AI — No Cloud, No Cost, No Latency

| Aspect | Cloud (GPT-4) | Local (Ollama + Qwen2.5) |
|--------|---------------|--------------------------|
| Latency | 1-3s (network + inference) | 200-800ms (local inference) |
| Cost per call | $0.01-0.05 | $0.00 |
| Offline capable | ❌ | ✅ |
| Patient data privacy | Data leaves hospital | Data stays on-premise |
| API rate limits | Yes | No |
| Model control | None | Full (fine-tune, quantize) |

> **Hackathon advantage:** No API key management, no cost worries during demo, faster response times, compelling privacy story for judges.

### Raspberry Pi — Tangible Hardware

Judges can see it. Touch it. Talk to it. A physical device in a ward is more compelling than another phone app. It shows:
- **Deployment thinking** — we didn't just build software, we built a ward device
- **Edge computing** — AI runs where the data is
- **Accessibility** — not everyone carries a phone on the ward floor

---

## 3. Personas & Permissions

### Persona Map

```mermaid
graph LR
    subgraph "Clinical Staff"
        D["🩺 Doctor<br/>Rounds, Orders,<br/>Discharge, Summaries"]
        N["👩‍⚕️ Nurse<br/>Tickets, Equipment,<br/>Summaries, Discharge"]
    end
    
    subgraph "Support Staff"
        HK["🧹 Housekeeping<br/>Cleaning Tasks,<br/>My Assignments"]
    end
    
    subgraph "Management"
        MG["👨‍💼 Manager<br/>Fatigue, KPIs,<br/>Redistribution"]
    end
    
    subgraph "Leadership"
        CNO["🏥 CNO<br/>Cross-Ward KPIs,<br/>Strategic Reports"]
    end
    
    D & N & HK --> |voice| PI[🔊 Raspberry Pi Kiosk]
    D & N & HK & MG --> |voice / mobile| APP[📱 Mobile App]
    MG & CNO --> |voice / mobile| APP
```

### Persona Details

| Persona | Example User | Role | Speaks To Ward About | Example Voice Commands | Access |
|---------|-------------|------|---------------------|----------------------|--------|
| **Doctor** | Dr. Vikram Patel (D001) | DOCTOR | Rounds, discharge orders, bed summaries, patient status, clinical notes | "Summarize bed 5", "Initiate discharge for bed 12", "What are bed 5's latest labs?", "Add a note to bed 3 — start oxygen 2 litres", "Who is the nurse for zone 1?" | Own ward, clinical + operational |
| **Nurse** | Priya Sharma (N001) | NURSE | Tickets, equipment, bed summaries, roster, discharge, transport | "Bed 5 needs cleaning", "I need a wheelchair", "Summarize bed 5", "Bed 12 needs transport to radiology" | Own ward, full operational |
| **Housekeeping** | Lakshmi Devi (H001) | HOUSEKEEPING | My tasks, task status, cleaning completion | "What's my next task?", "Bed 8 cleaned", "How many tasks do I have?" | Own ward, own tasks only |
| **Manager** | Ravi Menon (M001) | MANAGER | Fatigue, KPIs, redistribution, all tickets, roster | "Show fatigue levels", "Redistribute zone 1", "Ward KPIs this week", "Who's overloaded?" | Own ward, all operations |
| **Leadership (CNO)** | Dr. Anita Sharma (L001) | LEADERSHIP | Cross-ward KPIs, strategic reports, patient flow | "Compare all wards", "Resource utilization", "Patient flow this month", "Which ward needs help?" | All wards, read-only |

> **Why 5 personas?** Doctor = clinical authority (orders, discharge, summaries), Nurse = primary operational voice user, Housekeeping = task receiver (shows cross-role coordination), Manager = operational intelligence, CNO = strategic view. Each persona has a distinct voice interaction pattern.

### Permission Matrix

| Permission | DOCTOR | NURSE | HOUSEKEEPING | MANAGER | LEADERSHIP |
|-----------|:------:|:-----:|:------------:|:-------:|:----------:|
| Create ticket | ✅ | ✅ | ❌ | ✅ | ❌ |
| View tickets (own ward) | ✅ | ✅ | Own | ✅ | ✅ |
| Update ticket status | ✅ | ✅ | Own | ✅ | ❌ |
| Find / reserve equipment | ✅ | ✅ | ❌ | ✅ | ❌ |
| View roster | ✅ | ✅ | ✅ | ✅ | ✅ |
| View fatigue scores | 👁️ | 👁️ | ❌ | ✅ | ✅ |
| Redistribute tasks | ❌ | ❌ | ❌ | ✅ | ❌ |
| Patient bed summary | ✅ | ✅ | ❌ | ✅ | ❌ |
| Initiate discharge | ✅ | ✅ | ❌ | ✅ | ❌ |
| Add clinical notes | ✅ | ❌ | ❌ | ❌ | ❌ |
| Order investigations | ✅ | ❌ | ❌ | ❌ | ❌ |
| Resource utilization | ❌ | ❌ | ❌ | ✅ | ✅ |
| Ward KPIs | ❌ | ❌ | ❌ | ✅ | ✅ |
| Cross-ward comparison | ❌ | ❌ | ❌ | ❌ | ✅ |
| Patient flow analytics | ❌ | ❌ | ❌ | ✅ | ✅ |

> 👁️ = View only (cannot act on it)

---

## 4. System Architecture

### Architecture Diagram

```mermaid
graph TB
    subgraph "Ward Floor — Edge Devices"
        PI["🔊 Raspberry Pi Kiosk<br/>Wake-word + Mic + Speaker<br/>Always-on in ward"]
        MOB["📱 Mobile App<br/>React Native / Expo<br/>Push-to-talk"]
        LEAD["💻 Leadership<br/>Web/Mobile<br/>KPI Dashboard"]
    end
    
    subgraph "Server — Local Network (Laptop/Server)"
        subgraph "FastAPI Application"
            WS["🔌 WebSocket<br/>Streaming Voice"]
            REST["📡 REST API<br/>Auth, Tickets, Assets"]
            AUTH["🔐 Auth + RBAC<br/>JWT + Role Policy"]
        end
        
        subgraph "AI Core"
            STT["🎤 Whisper<br/>Speech-to-Text<br/>(local via whisper.cpp<br/>or Ollama)"]
            ORC["🧠 Orchestrator<br/>Intent → Agent Router<br/>Conversation Manager"]
            TTS["🔊 TTS Engine<br/>Text-to-Speech<br/>(Piper / espeak)"]
        end
        
        subgraph "Agent Layer"
            TA["🎫 Ticket Agent"]
            AA["🔧 Asset Agent"]
            SA["👥 Shift Agent"]
            FA["⚠️ Fatigue Agent"]
            SU["📋 Summary Agent<br/>(MCP-integrated)"]
        end
        
        subgraph "Event System"
            EB["📨 Event Bus<br/>In-process pub/sub"]
        end
        
        subgraph "LLM Engine"
            OL["🦙 Ollama Server<br/>localhost:11434"]
            QW["🤖 Qwen2.5:7b<br/>Tool-calling model"]
        end
        
        subgraph "Data Layer"
            DB["💾 SQLite<br/>wardvoice.db"]
            MCP["🔗 MCP Server<br/>External tool access"]
        end
    end
    
    PI -->|WebSocket<br/>audio stream| WS
    MOB -->|REST + WebSocket| REST
    LEAD -->|REST| REST
    
    REST --> AUTH
    WS --> STT
    STT --> ORC
    ORC -->|tool calls| TA & AA & SA & FA & SU
    ORC <-->|inference| OL
    OL --> QW
    TA & AA & SA & FA & SU --> DB
    SU --> MCP
    TA & AA & FA -->|emit events| EB
    EB -->|trigger chains| ORC
    ORC --> TTS
    TTS -->|audio stream| PI
```

### Architecture Principles

| # | Principle | Implementation |
|---|-----------|---------------|
| 1 | **Conversation-first** | WebSocket streaming, multi-turn context, follow-up handling |
| 2 | **Local-first AI** | Ollama + Qwen2.5 on same machine — no internet required for inference |
| 3 | **Edge device native** | Raspberry Pi as first-class client with wake-word, mic, speaker |
| 4 | **Agent isolation** | Each agent owns its domain, never calls another directly |
| 5 | **Event chaining** | Agents emit events → Event Bus → other agents react → cascade |
| 6 | **MCP-integrated** | Summary Agent uses existing MCP server for external tool access |
| 7 | **Role-scoped** | Every request filtered by RBAC — same question, different answer per role |
| 8 | **Audit everything** | Every voice command, agent action, and event logged with correlation ID |
| 9 | **Hackathon-practical** | Single process, SQLite, no Docker required, runs on a laptop |

### Component Summary

| Component | Technology | Why This Choice |
|-----------|-----------|----------------|
| **LLM** | Ollama + Qwen2.5:7b | Local inference, tool-calling support, no API cost, offline-capable |
| **Speech-to-Text** | Whisper.cpp (or Ollama whisper) | Local STT, no cloud, fast on CPU |
| **Text-to-Speech** | Piper TTS / espeak-ng | Local TTS, natural voice, no cloud |
| **Backend** | Python 3.11 + FastAPI | Async, WebSocket support, fast prototyping |
| **Orchestrator** | LangChain + Ollama provider | Tool-calling agent pattern with local model |
| **Database** | SQLite | Single file, zero setup, embedded |
| **Auth** | PyJWT | Lightweight JWT tokens with role claims |
| **Mobile** | React Native + Expo | Cross-platform, Expo Go for instant demo |
| **Pi Client** | Python script | Direct mic/speaker access, WebSocket to server |
| **MCP Server** | MCP SDK (already built) | External tool integration for Summary Agent |
| **Event Bus** | In-process Python (asyncio) | Agent-to-agent chaining, no external queue needed |

---

## 5. Hardware — Raspberry Pi Kiosk

### Why Raspberry Pi

The Pi makes Ward Voice **tangible**. Judges and users can see a physical device sitting on a table representing a ward station. It turns an abstract AI system into something real.

### Hardware Setup

| Component | Specification | Purpose |
|-----------|--------------|---------|
| **Raspberry Pi** | Pi 4B (4GB+) or Pi 5 | Main compute for client |
| **Microphone** | USB mic or ReSpeaker 2-Mic HAT | Voice input — far-field if possible |
| **Speaker** | 3.5mm speaker or USB speaker | Voice output — TTS responses |
| **Power** | USB-C power supply | Always-on operation |
| **Network** | WiFi (same network as server) | Connects to FastAPI backend |
| **Optional** | Small OLED/LCD display | Show status, transcription, visual feedback |

> **Note:** The LLM (Ollama + Qwen2.5) does NOT run on the Pi. The Pi is a thin client — it captures audio, streams to the server, and plays back TTS. All inference happens on the laptop/server.

### Pi Client Architecture

```mermaid
graph LR
    subgraph "Raspberry Pi"
        WW["🎤 Wake Word<br/>'Hey Ward'<br/>(Porcupine / Snowboy)"]
        MIC["🎙️ Mic Capture<br/>PyAudio / sounddevice<br/>16kHz mono WAV"]
        SPK["🔊 Speaker<br/>Play TTS audio<br/>pygame / aplay"]
        LED["💡 LED/Display<br/>Status indicator<br/>(optional)"]
        WS_C["🔌 WebSocket Client<br/>Streams audio to server"]
    end
    
    WW -->|wake detected| MIC
    MIC -->|audio chunks| WS_C
    WS_C -->|TTS audio back| SPK
    WS_C -->|status| LED
```

### Pi Client Code (Simplified)

```python
# pi_client/main.py
import asyncio, websockets, sounddevice, numpy
from wake_word import WakeWordDetector

SERVER_URL = "ws://192.168.1.100:8000/ws/voice"
SAMPLE_RATE = 16000
WAKE_WORD = "hey ward"

class PiClient:
    def __init__(self, user_id: str, pin: str):
        self.user_id = user_id
        self.pin = pin
        self.wake_detector = WakeWordDetector(WAKE_WORD)
        self.is_listening = False
    
    async def run(self):
        # 1. Authenticate
        token = await self._authenticate()
        
        # 2. Connect WebSocket
        async with websockets.connect(
            f"{SERVER_URL}?token={token}"
        ) as ws:
            print("🔊 Ward Voice Pi ready. Say 'Hey Ward' to start.")
            
            while True:
                # 3. Wait for wake word
                await self._wait_for_wake()
                self._play_chime()  # Audio feedback: "I'm listening"
                
                # 4. Record speech (VAD-based end detection)
                audio = await self._record_speech()
                
                # 5. Send to server
                await ws.send(audio)
                
                # 6. Receive TTS response
                response_audio = await ws.recv()
                self._play_audio(response_audio)
    
    async def _wait_for_wake(self):
        """Continuously listen for wake word."""
        with sounddevice.InputStream(samplerate=SAMPLE_RATE, channels=1) as stream:
            while True:
                audio_chunk, _ = stream.read(SAMPLE_RATE)  # 1 second
                if self.wake_detector.detect(audio_chunk):
                    return
    
    async def _record_speech(self):
        """Record until silence detected (Voice Activity Detection)."""
        frames = []
        silence_count = 0
        with sounddevice.InputStream(samplerate=SAMPLE_RATE, channels=1) as stream:
            while silence_count < 15:  # ~1.5 seconds of silence = end
                chunk, _ = stream.read(1600)  # 100ms chunks
                energy = numpy.abs(chunk).mean()
                if energy < 0.01:
                    silence_count += 1
                else:
                    silence_count = 0
                frames.append(chunk)
        return numpy.concatenate(frames).tobytes()
```

### Wake Word Options

| Engine | License | Offline | Accuracy | Setup Complexity |
|--------|---------|---------|----------|-----------------|
| **Porcupine** (Picovoice) | Free tier available | ✅ | High | Low — pip install |
| **Snowboy** (open source) | Apache 2.0 | ✅ | Medium | Medium — needs model training |
| **Vosk** keyword spotting | Apache 2.0 | ✅ | Medium | Medium |
| **Custom VAD** | N/A | ✅ | Low | Low — energy threshold only |

> **Hackathon recommendation:** Use Porcupine with custom wake word "Hey Ward" or fall back to simple VAD (energy-threshold) for zero-dependency setup.

---

## 6. Conversational Voice Pipeline

### Why Conversational Matters

Most voice assistants are **transactional** — one command, one response, done. Ward Voice is **conversational**:

```
Nurse:  "Bed 5 needs cleaning"
Ward:   "Creating a cleaning ticket for bed 5. Should I set it to HIGH 
         priority since it's a post-discharge?"
Nurse:  "Yes"
Ward:   "Done. Assigned to Lakshmi. She'll be there in about 20 minutes. 
         Want me to also release the equipment from bed 5?"
Nurse:  "What equipment is there?"
Ward:   "Bed 5 has an O2 cylinder and a vitals monitor checked out."
Nurse:  "Release both"
Ward:   "Both released. Bed 5 is clear for the next admission."
```

This requires **session context**, **entity tracking**, and **proactive follow-ups** — not just intent classification.

### End-to-End Pipeline

```mermaid
sequenceDiagram
    participant Pi as 🔊 Raspberry Pi
    participant WS as WebSocket
    participant STT as Whisper (local)
    participant ORC as Orchestrator
    participant LLM as Qwen2.5 (Ollama)
    participant AGT as Agent(s)
    participant TTS as Piper TTS
    
    Note over Pi: Wake word "Hey Ward" detected
    Pi->>WS: Audio stream (16kHz WAV chunks)
    WS->>STT: Forward audio
    STT->>ORC: "Bed 5 needs cleaning"
    
    Note over ORC: Check session context
    ORC->>LLM: Classify intent + extract entities<br/>Context: [session history]
    LLM-->>ORC: intent=CREATE_TICKET<br/>entities={bed:5, category:CLEANING}
    
    Note over ORC: Missing: priority → infer from context
    ORC->>LLM: "Post-discharge cleaning — suggest priority?"
    LLM-->>ORC: "HIGH — post-discharge typically needs deep clean"
    
    ORC->>AGT: create_ticket(bed5, CLEANING, HIGH)
    AGT-->>ORC: Ticket TK-011 created, assigned Lakshmi
    
    Note over ORC: Generate conversational response + proactive follow-up
    ORC->>LLM: Generate response with follow-up suggestion
    LLM-->>ORC: Response text + suggestion to release equipment
    
    ORC->>TTS: "Done. Assigned to Lakshmi. Want me to release equipment from bed 5?"
    TTS->>Pi: Audio response stream
    Pi->>Pi: Play through speaker
    
    Note over ORC: Session stays open for follow-up
```

### Session Management

```python
class ConversationSession:
    session_id: str
    user_id: str
    role: str
    ward: str
    started_at: datetime
    last_activity: datetime
    
    # Conversation context
    turns: list[ConversationTurn]    # Full history
    active_entities: dict            # {bed: "Bed5", patient: "P123"}
    pending_confirmation: dict       # Awaiting user confirm/deny
    last_intent: str                 # For follow-up resolution
    
    # Session timeout
    timeout_seconds: int = 120       # 2 min inactivity → close
    max_turns: int = 20              # Safety limit

class ConversationTurn:
    role: str           # "user" or "assistant"
    text: str           # Transcribed or generated text
    intent: str         # Classified intent (if user turn)
    entities: dict      # Extracted entities
    agent_used: str     # Which agent handled it
    timestamp: datetime
```

### Multi-Turn Resolution

The orchestrator uses conversation context to resolve ambiguous follow-ups:

| User Says | Without Context | With Session Context |
|-----------|----------------|---------------------|
| "Yes" | ❓ Unclear | ✅ Confirms pending ticket creation |
| "Release both" | ❓ Release what? | ✅ Release O2 cylinder + monitor from Bed 5 |
| "What about zone 2?" | ❓ What about it? | ✅ Show fatigue for Zone-2 (was viewing Zone-1) |
| "Make it urgent" | ❓ Make what urgent? | ✅ Update ticket TK-011 priority to URGENT |
| "No, assign it to Fatima" | ❓ Assign what? | ✅ Reassign TK-011 from Lakshmi to Fatima |

### Voice Activity Detection (VAD)

The Pi needs to know when the user has stopped speaking:

```python
class VoiceActivityDetector:
    """Simple energy-based VAD for hackathon."""
    
    def __init__(self, threshold=0.01, silence_frames=15):
        self.threshold = threshold
        self.silence_frames = silence_frames  # ~1.5s at 100ms chunks
    
    def detect_end_of_speech(self, audio_stream):
        silence_count = 0
        frames = []
        for chunk in audio_stream:
            energy = numpy.abs(chunk).mean()
            if energy < self.threshold:
                silence_count += 1
            else:
                silence_count = 0
            frames.append(chunk)
            if silence_count >= self.silence_frames:
                return frames
        return frames
```

---

## 7. LLM Engine — Ollama + Qwen2.5

### Why Qwen2.5

| Feature | Qwen2.5:7b | GPT-4 | Llama3:8b |
|---------|-----------|-------|-----------|
| **Tool calling** | ✅ Native support | ✅ | ⚠️ Partial |
| **Instruction following** | Excellent | Excellent | Good |
| **Size** | 4.7GB (Q4) | Cloud only | 4.7GB (Q4) |
| **Speed (M1/RTX)** | 30-50 tok/s | N/A (cloud) | 30-50 tok/s |
| **Languages** | 29 (incl. Hindi, Tamil) | Many | English-focused |
| **License** | Apache 2.0 | Proprietary | Llama license |
| **Cost** | Free | $0.01-0.05/call | Free |

> **Key:** Qwen2.5 has native **tool/function calling** support — critical for our agent architecture. It also supports Indian languages, relevant for a hospital setting in India.

### Ollama Integration

```python
# backend/llm/ollama_client.py
from langchain_community.llms import Ollama
from langchain.agents import create_tool_calling_agent

OLLAMA_BASE_URL = "http://localhost:11434"
MODEL_NAME = "qwen2.5:7b"

class LLMEngine:
    def __init__(self):
        self.llm = Ollama(
            base_url=OLLAMA_BASE_URL,
            model=MODEL_NAME,
            temperature=0.1,       # Low temp for consistent tool calls
            num_ctx=4096,          # Context window
            num_predict=512,       # Max response tokens
        )
    
    async def classify_intent(self, text: str, session: ConversationSession) -> dict:
        """Classify user intent with conversation context."""
        system_prompt = f"""You are Ward Voice, a hospital ward assistant.
User role: {session.role} | Ward: {session.ward}
Recent context: {self._format_recent_turns(session)}

Classify the intent and extract entities from the user's message.
Return JSON: {{"intent": "...", "entities": {{...}}, "confidence": 0.0-1.0}}
"""
        response = await self.llm.ainvoke(
            f"{system_prompt}\n\nUser: {text}"
        )
        return self._parse_json(response)
    
    async def generate_response(self, action_result: dict, session: ConversationSession) -> str:
        """Generate natural conversational response with optional follow-up."""
        system_prompt = """Generate a brief, friendly response for a ward staff member.
Include: what was done, key details, and optionally suggest a natural follow-up.
Keep it under 3 sentences. Be warm but professional."""
        
        response = await self.llm.ainvoke(
            f"{system_prompt}\n\nAction result: {action_result}\nContext: {session.turns[-3:]}"
        )
        return response
```

### Tool Calling with Qwen2.5

Qwen2.5 supports the OpenAI-compatible tool calling format through Ollama:

```python
# Tool definition for Qwen2.5 via Ollama
tools = [
    {
        "type": "function",
        "function": {
            "name": "create_ticket",
            "description": "Create an operational ticket for cleaning, transport, maintenance, or supplies",
            "parameters": {
                "type": "object",
                "properties": {
                    "category": {
                        "type": "string",
                        "enum": ["CLEANING", "TRANSPORT", "MAINTENANCE", "SUPPLIES"]
                    },
                    "location": {"type": "string", "description": "Bed number or room"},
                    "priority": {
                        "type": "string",
                        "enum": ["LOW", "NORMAL", "HIGH", "URGENT"]
                    },
                    "notes": {"type": "string"}
                },
                "required": ["category", "location"]
            }
        }
    },
    {
        "type": "function",
        "function": {
            "name": "find_equipment",
            "description": "Search for available equipment in the ward",
            "parameters": {
                "type": "object",
                "properties": {
                    "type": {
                        "type": "string",
                        "enum": ["WHEELCHAIR", "INFUSION_PUMP", "MONITOR", "OXYGEN_CYLINDER"]
                    },
                    "ward": {"type": "string"}
                },
                "required": ["type"]
            }
        }
    },
    # ... more tools defined in orchestrator
]
```

### Model Performance Expectations

| Operation | Expected Latency | Notes |
|-----------|-----------------|-------|
| Intent classification | 200-400ms | Short prompt, structured output |
| Tool call generation | 300-600ms | Depends on tool complexity |
| Natural response generation | 400-800ms | Conversational text |
| Full pipeline (STT → LLM → TTS) | 1.5-3s | End-to-end from speech to speech |

> **Hackathon tip:** Pre-warm the model before demo: `ollama run qwen2.5:7b "hello"`. First inference is slower due to model loading.

### Fallback Strategy

If Ollama is slow or unavailable:

```python
class LLMEngine:
    async def invoke_with_fallback(self, prompt: str) -> str:
        try:
            return await asyncio.wait_for(
                self.llm.ainvoke(prompt), 
                timeout=5.0
            )
        except asyncio.TimeoutError:
            # Fallback to rule-based intent matching
            return self._rule_based_classify(prompt)
    
    def _rule_based_classify(self, text: str) -> dict:
        """Keyword-based fallback when LLM is slow."""
        text_lower = text.lower()
        if any(w in text_lower for w in ["clean", "mop", "spill", "discharge"]):
            return {"intent": "CREATE_TICKET", "entities": {"category": "CLEANING"}}
        if any(w in text_lower for w in ["wheelchair", "pump", "monitor", "equipment"]):
            return {"intent": "FIND_EQUIPMENT", "entities": {}}
        if any(w in text_lower for w in ["who is on", "roster", "duty", "shift"]):
            return {"intent": "GET_ROSTER", "entities": {}}
        # ... more rules
        return {"intent": "UNKNOWN", "entities": {}}
```

---

## 8. Orchestrator Deep Dive

### Orchestrator Role

The orchestrator is the **brain** of Ward Voice. It:
1. Manages conversation sessions (multi-turn context)
2. Classifies intent using Qwen2.5
3. Checks RBAC permissions
4. Routes to the right specialist agent
5. Handles confirmations and follow-ups
6. Generates natural responses
7. Triggers proactive suggestions

### Orchestrator Tools (Agent Routing Table)

| Agent | Tool | Description | Required Role |
|-------|------|-------------|--------------|
| **Ticket** | `create_ticket` | Create operational ticket | DOCTOR, NURSE, MANAGER |
| **Ticket** | `get_ticket_status` | Get ticket details | Any (own ward) |
| **Ticket** | `update_ticket` | Change ticket status | Assignee, DOCTOR, MANAGER |
| **Ticket** | `list_tickets` | List tickets with filters | Any (own ward) |
| **Asset** | `find_equipment` | Search available equipment | DOCTOR, NURSE, MANAGER |
| **Asset** | `reserve_equipment` | Soft-lock an asset | DOCTOR, NURSE, MANAGER |
| **Asset** | `release_equipment` | Release reservation | Assignee, DOCTOR, MANAGER |
| **Shift** | `get_roster` | Current shift roster | Any |
| **Shift** | `suggest_assignment` | Recommend least-loaded staff | DOCTOR, NURSE, MANAGER |
| **Fatigue** | `check_fatigue` | Compute fatigue scores | MANAGER, LEADERSHIP |
| **Fatigue** | `suggest_redistribution` | Recommend task moves | MANAGER |
| **Summary** | `get_bed_summary` | Summarize one bed | DOCTOR, NURSE, MANAGER |
| **Summary** | `get_handover_brief` | Multi-bed ward summary | DOCTOR, NURSE, MANAGER |
| **Summary** | `get_resource_utilization` | Equipment + bed + ticket metrics | MANAGER, LEADERSHIP |
| **Summary** | `get_ward_kpis` | Ward-level KPI dashboard | MANAGER, LEADERSHIP |
| **Summary** | `get_cross_ward_comparison` | Compare all wards | LEADERSHIP only |
| **Summary** | `get_patient_flow` | Admissions/discharges/transfers | MANAGER, LEADERSHIP |
| **Summary** | `add_clinical_note` | Add doctor note to patient record | DOCTOR only |
| **Summary** | `order_investigation` | Order lab/imaging investigation | DOCTOR only |

### Intent Classification Table

| User Says (examples) | Intent | Agent | Entities |
|----------------------|--------|-------|----------|
| "Bed 5 needs cleaning" | CREATE_TICKET | Ticket | bed=5, category=CLEANING |
| "Emergency spill in room 3" | CREATE_TICKET | Ticket | location=Room-3, category=CLEANING, priority=URGENT |
| "What's happening with ticket 7?" | GET_TICKET | Ticket | ticketId=TK-007 |
| "I need a wheelchair" | FIND_EQUIPMENT | Asset | type=WHEELCHAIR |
| "Reserve pump B for an hour" | RESERVE_EQUIPMENT | Asset | assetId=IP-02, duration=60 |
| "Who is on duty?" | GET_ROSTER | Shift | — |
| "Show fatigue levels" | CHECK_FATIGUE | Fatigue | — |
| "Redistribute zone 1 to zone 2" | REDISTRIBUTE | Fatigue | from=Zone-1, to=Zone-2 |
| "Summarize bed 5" | GET_SUMMARY | Summary | bed=5 |
| "Initiate discharge for bed 5" | DISCHARGE | Summary+Events | bed=5 |
| "Ward KPIs this week" | GET_KPIs | Summary | timeRange=7d |
| "Compare all wards" | CROSS_WARD | Summary | — |
| "Resource utilization today" | RESOURCE_UTIL | Summary | timeRange=24h |
| "Patient flow this week" | PATIENT_FLOW | Summary | timeRange=7d |
| "Yes" / "Confirm" | CONFIRM | (pending action) | — |
| "No" / "Cancel" | CANCEL | — | — |
| "What equipment is at bed 5?" | FIND_EQUIPMENT | Asset | location=Bed5 |
| "Add note: patient responding well to antibiotics" | ADD_CLINICAL_NOTE | Summary | note=text, bed=context |
| "Order CBC and electrolytes for bed 3" | ORDER_INVESTIGATION | Summary | tests=[CBC,ELECTROLYTES], bed=3 |
| "Order stat chest X-ray for bed 8" | ORDER_INVESTIGATION | Summary | tests=[CHEST_XRAY], bed=8, priority=STAT |

### Orchestrator Flow

```python
class Orchestrator:
    def __init__(self, llm: LLMEngine, agents: dict, event_bus: EventBus):
        self.llm = llm
        self.agents = agents
        self.event_bus = event_bus
        self.sessions: dict[str, ConversationSession] = {}
    
    async def handle_message(self, user_id: str, text: str, role: str, ward: str) -> str:
        # 1. Get or create conversation session
        session = self._get_session(user_id)
        session.add_turn("user", text)
        
        # 2. Check for pending confirmation
        if session.pending_confirmation:
            return await self._handle_confirmation(text, session)
        
        # 3. Classify intent (LLM with session context)
        classification = await self.llm.classify_intent(text, session)
        intent = classification["intent"]
        entities = classification["entities"]
        
        # 4. Check RBAC
        if not self._check_permission(role, intent):
            denial = f"🚫 {intent} requires {self._required_role(intent)} role."
            session.add_turn("assistant", denial)
            return denial
        
        # 5. Route to agent
        agent = self._resolve_agent(intent)
        result = await agent.execute(AgentRequest(
            intent=intent, entities=entities, actor={"userId": user_id, "role": role, "ward": ward}
        ))
        
        # 6. Check if confirmation needed
        if self._needs_confirmation(intent):
            session.pending_confirmation = {"intent": intent, "result": result}
            preview = await self.llm.generate_confirmation(result, session)
            session.add_turn("assistant", preview)
            return preview
        
        # 7. Generate conversational response
        response = await self.llm.generate_response(result, session)
        session.add_turn("assistant", response, agent_used=agent.name)
        
        return response
```

---

## 9. Agent-to-Agent Design

### Core Rules

1. **Agents never call each other** — they communicate through the Event Bus
2. **Each agent owns one domain** — Ticket Agent doesn't touch assets
3. **Orchestrator is the only entry point** — agents are tools, not endpoints
4. **Events are fire-and-forget** — emitter doesn't wait for subscriber
5. **Every agent emits events** after successful state changes

### Communication Pattern

```mermaid
graph TD
    USER["👤 User Voice Command"]
    ORC["🧠 Orchestrator"]
    
    TA["🎫 Ticket Agent"]
    AA["🔧 Asset Agent"]
    SA["👥 Shift Agent"]
    FA["⚠️ Fatigue Agent"]
    SU["📋 Summary Agent"]
    
    EB["📨 Event Bus"]
    
    USER -->|"Discharge bed 5"| ORC
    ORC -->|tool call| SU
    SU -->|DISCHARGE_INITIATED| EB
    
    EB -->|subscribes| TA
    EB -->|subscribes| AA
    EB -->|subscribes| FA
    
    TA -->|auto-create cleaning ticket| EB
    AA -->|auto-release equipment| EB
    FA -->|recalculate fatigue| EB
    
    EB -->|TICKET_CREATED| SU
    EB -->|ASSET_RELEASED| SU
    
    style EB fill:#ff9,stroke:#333
    style ORC fill:#9cf,stroke:#333
```

### Event Bus Implementation

```python
# backend/agents/event_bus.py
import asyncio
from dataclasses import dataclass, field
from datetime import datetime
from typing import Callable
from uuid import uuid4

@dataclass
class AgentEvent:
    event_id: str = field(default_factory=lambda: str(uuid4()))
    event_type: str = ""
    source_agent: str = ""
    ward: str = ""
    data: dict = field(default_factory=dict)
    correlation_id: str = ""
    timestamp: str = field(default_factory=lambda: datetime.utcnow().isoformat())

class EventBus:
    def __init__(self):
        self._subscribers: dict[str, list[Callable]] = {}
        self._event_log: list[AgentEvent] = []
        self._chains: dict[str, list[AgentEvent]] = {}  # correlation_id → events
    
    def subscribe(self, event_type: str, handler: Callable):
        self._subscribers.setdefault(event_type, []).append(handler)
    
    async def emit(self, event: AgentEvent):
        self._event_log.append(event)
        
        # Track chains
        if event.correlation_id:
            self._chains.setdefault(event.correlation_id, []).append(event)
        
        # Notify subscribers
        handlers = self._subscribers.get(event.event_type, [])
        for handler in handlers:
            asyncio.create_task(handler(event))
    
    def get_chain(self, correlation_id: str) -> list[AgentEvent]:
        return self._chains.get(correlation_id, [])
```

### Event Types

| Event | Emitted By | Subscribers | Triggers |
|-------|-----------|-------------|----------|
| `TICKET_CREATED` | Ticket Agent | Summary (KPI), Notification | Update metrics |
| `TICKET_COMPLETED` | Ticket Agent | Asset (release related), Fatigue (recalc), Summary | Release + recalc |
| `DISCHARGE_INITIATED` | Summary Agent | Ticket (auto-clean), Asset (release all), Fatigue | Full cascade |
| `ASSET_RESERVED` | Asset Agent | Summary (utilization), Notification | Update metrics |
| `ASSET_RELEASED` | Asset Agent | Summary (utilization) | Update metrics |
| `SLA_WARNING` | Ticket Agent | Notification (alert manager) | Escalation |
| `SLA_BREACHED` | Ticket Agent | Notification (alert manager + leadership) | Escalation |
| `FATIGUE_CRITICAL` | Fatigue Agent | Notification (alert), Shift Agent | Redistribution suggestion |
| `SHIFT_HANDOVER` | Shift Agent | Summary (auto-brief), Notification | Handover brief |
| `RESOURCE_THRESHOLD` | Asset/Summary | Notification (alert) | Low inventory alert |

---

## 10. Specialist Agents (Detailed)

### 🎫 Ticket Agent

**Domain:** Operational tickets — cleaning, transport, maintenance, supplies.

#### SLA Rules

| Category | Default SLA | Priority Multiplier |
|----------|------------|--------------------:|
| CLEANING | 30 min | LOW: ×2, HIGH: ×0.5, URGENT: ×0.25 |
| TRANSPORT | 15 min | LOW: ×2, HIGH: ×0.5, URGENT: ×0.25 |
| MAINTENANCE | 60 min | LOW: ×2, HIGH: ×0.5, URGENT: ×0.25 |
| SUPPLIES | 120 min | LOW: ×2, HIGH: ×0.5, URGENT: ×0.25 |

#### Auto-Assignment
- CLEANING → next available HOUSEKEEPING staff (least loaded in zone)
- TRANSPORT → next available HOUSEKEEPING staff (least loaded in zone)
- MAINTENANCE → "Maintenance_Team" (static)
- SUPPLIES → "Unassigned" (manual pickup)

### 🔧 Asset Agent

**Domain:** Equipment search, availability, reservation, release.

#### Reservation Rules
- Default: 30 min, Max: 120 min
- Auto-release on expiry
- If nothing in ward → suggest nearest ward with availability
- Conflict: suggest alternative asset

### 👥 Shift Agent

**Domain:** Roster queries, task assignment suggestions, coverage gaps.

#### Assignment Algorithm
1. Filter: active shift in target ward/zone
2. Count open tickets per staff
3. Sort by load ascending
4. Return least-loaded with explanation

### ⚠️ Fatigue Agent

**Domain:** Workload analysis, fatigue scoring, redistribution.

#### Fatigue Formula

$$\text{Score} = 0.35 \cdot \frac{\text{tasks}_{4h}}{10} + 0.25 \cdot \frac{\text{overtime}}{8} + 0.20 \cdot (1 - \text{break\_ratio}) + 0.20 \cdot \frac{\text{pt\_ratio}}{8}$$

Levels: LOW (< 0.3), MODERATE (0.3-0.6), HIGH (0.6-0.8), CRITICAL (≥ 0.8).

#### Redistribution: Move non-clinical tasks (cleaning/transport) from HIGH zones to LOW zones.

### 📋 Summary Agent (MCP-Integrated)

**Domain:** Bed summaries, handover briefs, resource utilization, KPIs, cross-ward comparison, patient flow.

> Uses the **existing MCP server** (already built) for external tool access and data enrichment.

#### Tools (6 total)

| Tool | Audience | Returns |
|------|----------|---------|
| `get_bed_summary` | Nurse, Manager | Structured patient summary with vitals, notes, labs, meds, alerts |
| `get_handover_brief` | Nurse, Manager | Multi-bed shift handover summary |
| `get_resource_utilization` | Manager, Leadership | Equipment %, ticket throughput, bed turnover |
| `get_ward_kpis` | Manager, Leadership | SLA compliance, fatigue avg, resolution time, trends |
| `get_cross_ward_comparison` | Leadership only | Side-by-side ward rankings with insights |
| `get_patient_flow` | Manager, Leadership | Admissions, discharges, transfers, pending blockers |

#### MCP Integration

```python
class SummaryAgent(BaseAgent):
    def __init__(self, mcp_session):
        self.mcp = mcp_session  # Already connected MCP client
    
    async def resource_utilization(self, ward, time_range):
        # Local DB queries
        equipment = self._compute_equipment_utilization(ward)
        tickets = self._compute_ticket_throughput(ward, time_range)
        beds = self._compute_bed_turnover(ward, time_range)
        
        # Enrich via MCP server (already built)
        mcp_context = await self.mcp.call_tool(
            "get_ward_metrics", {"ward": ward, "range": time_range}
        )
        
        return {"equipment": equipment, "tickets": tickets, "beds": beds, "enriched": mcp_context}
```

---

## 11. Use Case Chaining & Event Flows

### The Killer Demo: Discharge Cascade

**One voice command → 7 coordinated actions → 3 seconds**

```
Nurse: "Initiate discharge for bed 5"
```

What happens:

```mermaid
sequenceDiagram
    participant N as 👩‍⚕️ Nurse
    participant O as 🧠 Orchestrator
    participant SU as 📋 Summary
    participant EB as 📨 Event Bus
    participant TA as 🎫 Ticket
    participant AA as 🔧 Asset
    participant FA as ⚠️ Fatigue
    participant NF as 🔔 Notify
    
    N->>O: "Initiate discharge for bed 5"
    O->>O: Confirm with user
    N->>O: "Yes"
    
    O->>SU: discharge(bed5)
    SU->>EB: DISCHARGE_INITIATED {bed:5, equipment:[OX-01,MON-01]}
    
    par Parallel Agent Reactions
        EB->>TA: → auto-create CLEANING ticket for Bed5
        TA->>EB: TICKET_CREATED {TK-011, assigned:Lakshmi}
        
        EB->>AA: → release O2 Cylinder + Monitor
        AA->>EB: ASSET_RELEASED {OX-01}
        AA->>EB: ASSET_RELEASED {MON-01}
        
        EB->>FA: → recalculate fatigue (new task added)
        
        EB->>NF: → notify Lakshmi (new cleaning task)
    end
    
    EB->>SU: → update ward KPIs (discharge +1)
    
    O->>N: "Done. Bed 5 discharged. Cleaning ticket created for Lakshmi,<br/>O2 cylinder and monitor released. KPIs updated."
```

### Chain 2: SLA Breach Escalation

```
Timer detects TK-007 exceeded SLA
→ Ticket Agent emits SLA_BREACHED
→ Notification Service alerts manager + leadership
→ Fatigue Agent checks if assignee is overloaded
→ If overloaded → suggests redistribution
```

### Chain 3: Fatigue-Driven Redistribution

```
Manager: "Redistribute zone 1 tasks"
→ Fatigue Agent identifies tasks to move
→ Ticket Agent reassigns 2 tasks to Zone-2 staff
→ TICKET_REASSIGNED events emitted
→ Notification to old + new assignees
→ Fatigue Agent recalculates both zones
→ Summary Agent updates KPIs
```

### Chain 4: Shift Handover Auto-Brief

```
System detects shift change (14:00)
→ Shift Agent emits SHIFT_HANDOVER
→ Summary Agent auto-generates handover brief for incoming staff
→ Notification sent to incoming shift with brief link
→ Brief includes: pending tickets, fatigue status, equipment state
```

### Event Chain Audit Trail

Every chain is traceable:

```json
{
  "chainId": "chain-001",
  "trigger": "DISCHARGE_INITIATED",
  "triggerBy": "N001 (Nurse Priya)",
  "events": [
    {"seq": 1, "type": "DISCHARGE_INITIATED", "agent": "SummaryAgent", "t": "0ms"},
    {"seq": 2, "type": "TICKET_CREATED",      "agent": "TicketAgent",  "t": "120ms"},
    {"seq": 3, "type": "ASSET_RELEASED",       "agent": "AssetAgent",   "t": "150ms"},
    {"seq": 4, "type": "ASSET_RELEASED",       "agent": "AssetAgent",   "t": "180ms"},
    {"seq": 5, "type": "FATIGUE_RECOMPUTED",   "agent": "FatigueAgent", "t": "250ms"},
    {"seq": 6, "type": "KPI_UPDATED",          "agent": "SummaryAgent", "t": "300ms"},
    {"seq": 7, "type": "NOTIFICATION_SENT",    "agent": "NotifyService","t": "350ms"}
  ],
  "totalDuration": "350ms"
}
```

---

## 12. RBAC & Policy Engine

```python
PERMISSIONS = {
    "DOCTOR":       {"CREATE_TICKET", "VIEW_TICKETS", "FIND_EQUIPMENT", "RESERVE_EQUIPMENT",
                     "GET_ROSTER", "VIEW_FATIGUE", "GET_SUMMARY", "DISCHARGE",
                     "ADD_CLINICAL_NOTE", "ORDER_INVESTIGATION", "CONFIRM"},
    "NURSE":        {"CREATE_TICKET", "VIEW_TICKETS", "FIND_EQUIPMENT", "RESERVE_EQUIPMENT",
                     "GET_ROSTER", "VIEW_FATIGUE", "GET_SUMMARY", "DISCHARGE", "CONFIRM"},
    "HOUSEKEEPING": {"VIEW_OWN_TICKETS", "UPDATE_OWN_TICKET", "GET_ROSTER", "CONFIRM"},
    "MANAGER":      {"CREATE_TICKET", "VIEW_TICKETS", "FIND_EQUIPMENT", "RESERVE_EQUIPMENT",
                     "GET_ROSTER", "CHECK_FATIGUE", "REDISTRIBUTE", "GET_SUMMARY", "DISCHARGE",
                     "GET_RESOURCE_UTIL", "GET_KPIs", "GET_PATIENT_FLOW", "CONFIRM"},
    "LEADERSHIP":   {"VIEW_TICKETS", "GET_ROSTER", "VIEW_FATIGUE", "CHECK_FATIGUE",
                     "GET_RESOURCE_UTIL", "GET_KPIs", "GET_CROSS_WARD", "GET_PATIENT_FLOW"},
}

def check_permission(role: str, intent: str) -> bool:
    return intent in PERMISSIONS.get(role, set())

# Ward scoping
def get_ward_scope(role: str, user_ward: str) -> list[str]:
    if role == "LEADERSHIP":
        return ["*"]  # All wards
    return [user_ward]
```

---

## 13. Sequence Diagrams (Key Flows)

### Flow 1: Ticket Creation via Pi

```mermaid
sequenceDiagram
    participant Pi as 🔊 Raspberry Pi
    participant SRV as FastAPI Server
    participant STT as Whisper (local)
    participant LLM as Qwen2.5
    participant TA as Ticket Agent
    participant DB as SQLite
    participant TTS as Piper TTS
    
    Pi->>SRV: WebSocket: audio stream
    SRV->>STT: Transcribe
    STT-->>SRV: "Bed 5 needs cleaning"
    SRV->>LLM: Classify intent
    LLM-->>SRV: CREATE_TICKET {bed:5, CLEANING, HIGH}
    SRV->>SRV: RBAC check (NURSE ✅)
    SRV->>TA: create_ticket(...)
    TA->>DB: INSERT ticket
    TA-->>SRV: TK-011 created
    SRV->>LLM: Generate response
    LLM-->>SRV: "Cleaning ticket created for bed 5, assigned to Lakshmi"
    SRV->>TTS: Generate audio
    TTS-->>Pi: Audio stream
    Pi->>Pi: Play "Cleaning ticket created..."
```

### Flow 2: Equipment Search via Mobile

```mermaid
sequenceDiagram
    participant App as 📱 Mobile App
    participant SRV as FastAPI Server
    participant LLM as Qwen2.5
    participant AA as Asset Agent
    participant DB as SQLite
    
    App->>SRV: POST /api/voice {text: "I need a wheelchair"}
    SRV->>LLM: Classify intent
    LLM-->>SRV: FIND_EQUIPMENT {type:WHEELCHAIR}
    SRV->>SRV: RBAC check (NURSE ✅)
    SRV->>AA: find_equipment(WHEELCHAIR, ward)
    AA->>DB: SELECT * FROM assets WHERE type=WHEELCHAIR
    AA-->>SRV: 4 wheelchairs found
    SRV->>LLM: Generate response
    LLM-->>SRV: "Found 2 available wheelchairs..."
    SRV-->>App: {type:ASSET_LIST, data:[...], ttsText:"..."}
```

### Flow 3: RBAC Denial

```mermaid
sequenceDiagram
    participant Pi as 🔊 Raspberry Pi
    participant SRV as FastAPI Server
    participant LLM as Qwen2.5
    participant TTS as Piper TTS
    
    Pi->>SRV: "Redistribute tasks between zones"
    SRV->>LLM: Classify: REDISTRIBUTE
    SRV->>SRV: RBAC check (NURSE ❌)
    SRV->>TTS: "Task redistribution requires Manager role"
    TTS-->>Pi: Audio denial
```

---

## 14. Hands-Free UX Design & Safety Flows

> **Design Principle:** Every interaction must work with zero touches. The user's hands are on patients, equipment, or occupied. Voice is the only free channel. If a workflow requires a tap, it's a bug.

### 14.1 Audio Earcon System

Audio earcons (short distinctive sounds) replace visual indicators for hands-free awareness. The Pi plays these through its speaker so staff know the system state without looking at it.

| Earcon | Sound | Duration | When Played | Purpose |
|--------|-------|----------|-------------|---------|
| `WAKE` | Rising two-tone chime (C5→G5) | 300ms | Wake word detected | "I'm listening now" |
| `LISTENING` | Soft sustained hum | Looping | While recording speech | "I'm still capturing" |
| `THINKING` | Three gentle ticks | 600ms | Processing request | "Working on it" |
| `SUCCESS` | Bright ascending arpeggio (C5-E5-G5) | 400ms | Action completed | "Done" |
| `ERROR` | Low descending tone (G4→C4) | 400ms | Action failed or unclear | "Something went wrong" |
| `CONFIRM_NEEDED` | Two quick pips (D5-D5) | 250ms | Awaiting voice confirmation | "I need your answer" |
| `NOTIFICATION` | Single bell tone (A5) | 200ms | Ambient alert incoming | "Heads up" |
| `SESSION_END` | Soft fade-out tone | 300ms | Session timeout / user said bye | "Talk to you later" |
| `DENIED` | Low buzz (E3) | 300ms | RBAC denial | "Not allowed" |

#### Implementation

```python
# backend/voice/earcons.py
import pygame
import os

EARCON_DIR = os.path.join(os.path.dirname(__file__), "earcons")

EARCON_MAP = {
    "WAKE":           "wake_chime.wav",      # 300ms rising chime
    "LISTENING":      "listening_hum.wav",    # loopable soft hum
    "THINKING":       "thinking_ticks.wav",   # 600ms tick-tick-tick
    "SUCCESS":        "success_arpeggio.wav", # 400ms bright arpeggio
    "ERROR":          "error_tone.wav",       # 400ms descending
    "CONFIRM_NEEDED": "confirm_pips.wav",     # 250ms double pip
    "NOTIFICATION":   "notification_bell.wav",# 200ms bell
    "SESSION_END":    "session_end.wav",      # 300ms fade
    "DENIED":         "denied_buzz.wav",      # 300ms low buzz
}

class EarconPlayer:
    """Plays audio earcons for hands-free state feedback."""
    
    def __init__(self):
        pygame.mixer.init(frequency=44100, size=-16, channels=1)
        self._cache = {}
        for name, filename in EARCON_MAP.items():
            path = os.path.join(EARCON_DIR, filename)
            if os.path.exists(path):
                self._cache[name] = pygame.mixer.Sound(path)
    
    def play(self, earcon: str, block: bool = False):
        sound = self._cache.get(earcon)
        if sound:
            channel = sound.play()
            if block and channel:
                while channel.get_busy():
                    pygame.time.wait(10)
    
    def play_before_tts(self, earcon: str):
        """Play earcon, then immediately hand off to TTS playback."""
        self.play(earcon, block=True)
```

#### Earcon File Generation (for hackathon)

Earcons can be generated programmatically — no need to source audio files:

```python
# tools/generate_earcons.py
import numpy as np
import soundfile as sf
import os

SAMPLE_RATE = 44100

def tone(freq, duration, volume=0.5):
    t = np.linspace(0, duration, int(SAMPLE_RATE * duration), False)
    wave = volume * np.sin(2 * np.pi * freq * t)
    # Apply fade in/out to avoid clicks
    fade = int(SAMPLE_RATE * 0.02)
    wave[:fade] *= np.linspace(0, 1, fade)
    wave[-fade:] *= np.linspace(1, 0, fade)
    return wave

def generate_earcons(output_dir):
    os.makedirs(output_dir, exist_ok=True)
    
    # WAKE: C5→G5 rising chime
    wake = np.concatenate([tone(523, 0.15), tone(784, 0.15)])
    sf.write(f"{output_dir}/wake_chime.wav", wake, SAMPLE_RATE)
    
    # SUCCESS: C5-E5-G5 arpeggio
    success = np.concatenate([tone(523, 0.13), tone(659, 0.13), tone(784, 0.14)])
    sf.write(f"{output_dir}/success_arpeggio.wav", success, SAMPLE_RATE)
    
    # ERROR: G4→C4 descending
    error = np.concatenate([tone(392, 0.2), tone(262, 0.2)])
    sf.write(f"{output_dir}/error_tone.wav", error, SAMPLE_RATE)
    
    # CONFIRM_NEEDED: D5-D5 double pip
    confirm = np.concatenate([tone(587, 0.1), np.zeros(int(SAMPLE_RATE*0.05)), tone(587, 0.1)])
    sf.write(f"{output_dir}/confirm_pips.wav", confirm, SAMPLE_RATE)
    
    # NOTIFICATION: A5 bell
    bell = tone(880, 0.2, volume=0.4)
    sf.write(f"{output_dir}/notification_bell.wav", bell, SAMPLE_RATE)
    
    # THINKING: three ticks
    tick = tone(1000, 0.05, volume=0.3)
    gap = np.zeros(int(SAMPLE_RATE * 0.15))
    thinking = np.concatenate([tick, gap, tick, gap, tick])
    sf.write(f"{output_dir}/thinking_ticks.wav", thinking, SAMPLE_RATE)
    
    # SESSION_END: fade out tone
    end = tone(440, 0.3, volume=0.3)
    end *= np.linspace(1, 0, len(end))
    sf.write(f"{output_dir}/session_end.wav", end, SAMPLE_RATE)
    
    # DENIED: low buzz
    denied = tone(165, 0.3, volume=0.4)
    sf.write(f"{output_dir}/denied_buzz.wav", denied, SAMPLE_RATE)
    
    # LISTENING: soft loopable hum
    hum = tone(330, 1.0, volume=0.1)
    sf.write(f"{output_dir}/listening_hum.wav", hum, SAMPLE_RATE)

if __name__ == "__main__":
    generate_earcons("backend/voice/earcons")
    print("✅ Earcons generated")
```

### 14.2 Voice-Only Confirmation Protocol

**No taps. No buttons. Ever.** Confirmations are always voice-driven.

#### Design Rules

1. **Always announce options verbally** — "Say *yes*, *no*, or *change*"
2. **Accept natural variants** — "yeah", "sure", "go ahead", "do it" all count as YES
3. **Timeout with re-prompt** — 8 seconds silence → repeat the question once, then cancel
4. **Earcon before prompt** — play `CONFIRM_NEEDED` earcon so user knows input is expected
5. **On Pi, never show buttons** — the user isn't looking at a screen

#### Accepted Confirmation Words

| Intent | Accepted Phrases |
|--------|-----------------|
| **YES** | "yes", "yeah", "yep", "sure", "confirm", "go ahead", "do it", "okay", "correct", "that's right" |
| **NO** | "no", "nope", "cancel", "stop", "don't", "never mind", "abort" |
| **CHANGE** | "change", "edit", "modify", "actually", "wait", "instead", "but" |

#### Confirmation Flow (Voice-Only)

```
Nurse:  "Redistribute tasks from Zone 1"
Ward:   [CONFIRM_NEEDED earcon - two pips]
        "I'll move 2 cleaning tasks from Zone 1 to Zone 2, reassigning 
         from Anil to Sunil. Say YES to confirm, NO to cancel, or tell 
         me what to change."
Nurse:  "Yes"
Ward:   [SUCCESS earcon - arpeggio]
        "Done. 2 tasks redistributed. Zone 1 fatigue down to MODERATE."
```

Or, with a change:

```
Nurse:  "Create a cleaning ticket for bed 5"
Ward:   [CONFIRM_NEEDED earcon]
        "HIGH priority cleaning for bed 5, assign to Lakshmi — she has 
         the lowest load. Confirm, or tell me what to change."
Nurse:  "Assign to Fatima instead"
Ward:   [CONFIRM_NEEDED earcon]
        "Okay — assigning to Fatima Begum instead. Confirm?"
Nurse:  "Yes"
Ward:   [SUCCESS earcon]
        "Done. Ticket created, Fatima notified."
```

Or, with timeout:

```
Nurse:  "Reserve a wheelchair"
Ward:   [CONFIRM_NEEDED earcon]
        "Wheelchair 1 in Store 1 — reserve for 30 minutes? Say yes or no."
        [8 seconds silence...]
Ward:   "Still there? Reserve Wheelchair 1 for 30 minutes?"
        [8 more seconds silence...]
Ward:   [SESSION_END earcon]
        "No response — I'll cancel that reservation. Say Hey Ward when you're ready."
```

#### Implementation

```python
class VoiceConfirmationHandler:
    """Handles voice-only confirmations — never requires touch."""
    
    YES_WORDS = {"yes", "yeah", "yep", "sure", "confirm", "go ahead", 
                 "do it", "okay", "correct", "that's right", "affirmative"}
    NO_WORDS = {"no", "nope", "cancel", "stop", "don't", "never mind", 
                "abort", "forget it", "skip"}
    CHANGE_WORDS = {"change", "edit", "modify", "actually", "wait", 
                    "instead", "but", "rather"}
    
    TIMEOUT_FIRST = 8   # seconds before re-prompt
    TIMEOUT_FINAL = 8   # seconds before auto-cancel
    
    def classify_response(self, text: str) -> str:
        """Classify a voice response as YES, NO, CHANGE, or UNCLEAR."""
        words = set(text.lower().split())
        if words & self.YES_WORDS:
            return "YES"
        if words & self.NO_WORDS:
            return "NO"
        if words & self.CHANGE_WORDS:
            return "CHANGE"
        # Fall through: treat as a CHANGE with new instructions
        return "CHANGE"  # Bias toward interpreting as a modification
    
    async def await_confirmation(self, session, earcon_player, tts_engine):
        """Wait for voice confirmation with timeout and re-prompt."""
        earcon_player.play("CONFIRM_NEEDED")
        
        # First wait
        response = await session.wait_for_speech(timeout=self.TIMEOUT_FIRST)
        if response is None:
            # Re-prompt once
            await tts_engine.speak("Still there? " + session.pending_confirmation["preview"])
            response = await session.wait_for_speech(timeout=self.TIMEOUT_FINAL)
        
        if response is None:
            earcon_player.play("SESSION_END")
            await tts_engine.speak("No response. I've cancelled that. Say Hey Ward when ready.")
            return "TIMEOUT"
        
        return self.classify_response(response)
```

### 14.3 Proactive Follow-Ups (Zero-Prompt Assistance)

After completing an action, the system proactively suggests the next likely action — the user just says "yes" instead of forming a new request.

| Completed Action | Proactive Follow-Up |
|-----------------|-------------------|
| Discharge initiated | "Should I also release the equipment from that bed?" |
| Cleaning ticket created | "Want me to notify housekeeping for bed transport too?" |
| Equipment reserved | "I reserved it for 30 minutes — need more time?" |
| Fatigue report shown | "Zone 1 is high — want me to suggest redistribution?" |
| Bed summary read | "Want me to summarize the next bed?" |
| Ticket completed | "Anil's load is now 4 — want me to check if more tasks should move?" |
| SLA warning received | "Ticket TK-005 is at 80% SLA — want me to escalate?" |

#### How It Works

```python
FOLLOW_UP_MAP = {
    "DISCHARGE_INITIATED": "Should I also release the equipment from that bed?",
    "TICKET_CREATED": lambda ctx: f"Want me to notify housekeeping for transport from {ctx['location']}?" 
                                   if ctx.get("category") == "CLEANING" else None,
    "ASSET_RESERVED": lambda ctx: f"Reserved for 30 minutes — say 'extend' if you need more time.",
    "FATIGUE_REPORT": lambda ctx: f"{ctx['high_zone']} is {ctx['level']} — want me to suggest redistribution?" 
                                   if ctx.get("level") in ("HIGH", "CRITICAL") else None,
    "BED_SUMMARY": lambda ctx: f"Want me to summarize {ctx.get('next_bed', 'the next bed')}?",
}

def get_follow_up(action: str, context: dict) -> str | None:
    """Generate a proactive follow-up suggestion based on completed action."""
    template = FOLLOW_UP_MAP.get(action)
    if callable(template):
        return template(context)
    return template
```

The follow-up is spoken as part of the TTS response — no extra prompt needed. The user can:
- **Accept:** "Yes" → executes the suggestion
- **Decline:** "No" / "That's all" → session continues or closes
- **Ignore:** Silence → session times out gracefully

### 14.4 Ambient Notifications via Pi Speaker

The Pi doesn't just respond to questions — it proactively announces ward events through the speaker, so staff are aware without checking their phones.

| Event | Announcement Style | Example |
|-------|-------------------|---------|
| SLA Warning | Urgent tone + message | [NOTIFICATION bell] "Attention: Cleaning ticket for bed 3 is approaching SLA — 6 minutes remaining." |
| SLA Breached | Double bell + escalation | [NOTIFICATION bell × 2] "Alert: Bed 3 cleaning SLA breached. Manager has been notified." |
| Task Assignment | Single bell + info | [NOTIFICATION bell] "Lakshmi — new cleaning task at bed 5. Check your phone for details." |
| Fatigue Critical | Warning tone + advisory | [NOTIFICATION bell] "Manager advisory: Zone 1 fatigue is now CRITICAL. Redistribution recommended." |
| Equipment Low | Info tone | [NOTIFICATION bell] "Heads up: Only 1 wheelchair remaining in Cardiology-A." |
| Discharge Cascade Complete | Success earcon + summary | [SUCCESS arpeggio] "Bed 5 discharge cascade complete — cleaned, equipment released, ready for admission." |

#### Implementation

```python
async def ambient_announce(pi_ws, earcon_player, tts_engine, event):
    """Announce a ward event through the Pi speaker — hands-free awareness."""
    
    # Don't interrupt active conversations
    if pi_ws.active_session and pi_ws.active_session.is_recording:
        # Queue it — announce after current interaction finishes
        pi_ws.notification_queue.append(event)
        return
    
    # Play appropriate earcon
    if event["priority"] in ("URGENT", "HIGH"):
        earcon_player.play("NOTIFICATION")
        await asyncio.sleep(0.3)  # Brief pause between earcon and speech
    
    # Speak the announcement
    announcement = build_announcement_text(event)
    audio = await tts_engine.synthesize(announcement)
    await pi_ws.send(audio)
    
    # Log it
    logger.info(f"Pi announced: {event['type']} - {announcement}")

def build_announcement_text(event: dict) -> str:
    """Generate natural spoken text for a ward event."""
    templates = {
        "SLA_WARNING": "Attention: {category} ticket for {location} is approaching SLA — {remaining} minutes remaining.",
        "SLA_BREACHED": "Alert: {location} {category} SLA breached. Manager has been notified.",
        "TICKET_ASSIGNED": "{assignee_name} — new {category} task at {location}.",
        "FATIGUE_CRITICAL": "Manager advisory: {zone} fatigue is now CRITICAL. Redistribution recommended.",
        "RESOURCE_THRESHOLD": "Heads up: Only {available} {resource} remaining in {ward}.",
        "DISCHARGE_COMPLETE": "{location} discharge cascade complete. Cleaned, equipment released, ready for admission.",
    }
    template = templates.get(event["type"], "Ward notification: {summary}")
    return template.format(**event.get("data", {}), summary=event.get("summary", ""))
```

#### Interruption Rules

| Scenario | Behavior |
|----------|----------|
| Pi is idle | Announce immediately |
| User is speaking | Queue — announce after response is played |
| TTS is playing a response | Queue — announce after current TTS finishes |
| Multiple queued | Play in priority order (URGENT first), 2-second gap between |
| Night shift / quiet hours | Reduce volume, skip LOW priority announcements |

### 14.5 Error Recovery via Voice

When something goes wrong, the system recovers gracefully through voice — no manual intervention.

| Error Scenario | Voice Recovery |
|----------------|---------------|
| Didn't catch speech | "Sorry, I didn't catch that. Could you say that again?" |
| Low confidence (< 0.5) | "I'm not sure I understood. Did you mean [best guess]?" |
| Ambiguous intent | "I can help with a few things there. Did you want to [option A] or [option B]?" |
| Wrong wake word trigger | "Did you call me? Say something or I'll go back to sleep." [3s timeout] |
| Agent error | "I ran into a problem with that request. Want me to try again?" |
| Ollama timeout | [THINKING earcon loops] "Still working on it..." [if >8s] "The AI is taking longer than usual. Want me to try a simpler version?" |
| Network lost (Pi) | [ERROR earcon] "I've lost connection to the server. Trying to reconnect..." [auto-retry] |
| Session expired | [SESSION_END earcon] "Your session timed out. Just say Hey Ward to start fresh." |

#### Implementation

```python
class VoiceErrorRecovery:
    """Voice-first error recovery — never requires user to touch anything."""
    
    RETRY_PHRASES = {
        "STT_FAILED": "Sorry, I didn't catch that. Could you say that again?",
        "LOW_CONFIDENCE": "I'm not sure I understood. Did you mean {best_guess}?",
        "AMBIGUOUS": "Did you want to {option_a}, or {option_b}?",
        "FALSE_WAKE": "Did you call me?",
        "AGENT_ERROR": "I ran into a problem. Want me to try again?",
        "LLM_TIMEOUT": "The AI is taking longer than usual. Want me to try a simpler version?",
        "NETWORK_LOST": "I've lost connection to the server. Trying to reconnect.",
        "SESSION_EXPIRED": "Your session timed out. Just say Hey Ward to start fresh.",
    }
    
    async def handle_error(self, error_type: str, context: dict, 
                           tts_engine, earcon_player, session):
        earcon_player.play("ERROR")
        
        phrase = self.RETRY_PHRASES.get(error_type, "Something went wrong.")
        if "{" in phrase:
            phrase = phrase.format(**context)
        
        await tts_engine.speak(phrase)
        
        # For recoverable errors, wait for retry
        if error_type in ("STT_FAILED", "LOW_CONFIDENCE", "AMBIGUOUS", "AGENT_ERROR"):
            response = await session.wait_for_speech(timeout=8)
            if response:
                return {"action": "RETRY", "text": response}
        
        return {"action": "CANCEL"}
```

### 14.6 LED + Audio Feedback Matrix (Pi)

The Pi combines LED colors with earcons for redundant feedback — visual backup for audio, audio backup for visual. Either channel alone gives full status awareness.

| State | LED Color | LED Pattern | Earcon | Spoken Words |
|-------|-----------|-------------|--------|-------------|
| Idle / Ready | 🟢 Green | Solid | — | — |
| Wake word detected | 🔵 Blue | Solid | `WAKE` chime | — |
| Listening | 🔵 Blue | Pulsing | `LISTENING` hum (soft) | — |
| Processing | 🟡 Yellow | Solid | `THINKING` ticks | — |
| Speaking response | ⚪ White | Solid | — | TTS response |
| Awaiting confirmation | 🟣 Purple | Pulsing | `CONFIRM_NEEDED` pips | "Say yes or no" |
| Success | 🟢 Green | Flash 2× | `SUCCESS` arpeggio | "Done." |
| Error | 🔴 Red | Flash 2× | `ERROR` tone | Error message |
| Permission denied | 🔴 Red | Solid 2s | `DENIED` buzz | "Sorry, that requires..." |
| Ambient notification | 🔵 Blue | Flash 1× | `NOTIFICATION` bell | Announcement |
| Reconnecting | 🟡 Yellow | Slow pulse | — | "Reconnecting..." |
| Offline | 🔴 Red | Slow pulse | — | — |
| Session timeout | 🟢 Green (return to idle) | Fade | `SESSION_END` | — |

### 14.7 Destructive Action Confirmation Rules

| Action | Requires Voice Confirmation | Why |
|--------|:--------------------------:|-----|
| Create ticket | ✅ | Prevents accidental assignments |
| Reserve equipment | ✅ | Blocks asset for others |
| Release equipment | ❌ | Low risk, easily reversible |
| View data (any) | ❌ | Read-only, no side effects |
| Redistribute tasks | ✅ | Affects multiple staff members |
| Initiate discharge | ✅ | Triggers cascade of actions |

### 14.8 Safety Disclaimers (Spoken + Displayed)

All patient-related summaries include spoken disclaimers:

```
Ward:   "...BP down from 142/88 to 130/78. Next: repeat ECG at 4 PM.
         [brief pause]
         Quick reminder — this is operational data only. Always verify in 
         the patient chart."
```

Standard disclaimers appended to TTS:
- Patient summaries: *"Operational data — verify in the patient chart."*
- Resource metrics: *"Based on current data — may not reflect real-time changes."*
- Fatigue scores: *"Algorithmic estimate — use clinical judgment."*

### 14.9 Complete Hands-Free Interaction Lifecycle

```
[Pi idle — green LED, silent]

  Staff walks up →
    Says "Hey Ward"
      → [WAKE chime, blue LED]
    
    Speaks request →
      → [LISTENING hum, blue pulse]
    
    Stops speaking (VAD detects 1.5s silence) →
      → [THINKING ticks, yellow LED]
    
    System processes →
      If read-only (roster, summary, KPIs):
        → [SUCCESS arpeggio, white LED]
        → Speaks answer
        → Speaks follow-up suggestion (if any)
        → Waits for follow-up or timeout
      
      If action (ticket, reserve, redistribute):
        → [CONFIRM_NEEDED pips, purple LED]
        → Speaks preview: "I'll do X. Say yes, or tell me what to change."
        → Waits for voice response (8s timeout, re-prompt once)
        → On "yes": [SUCCESS arpeggio] → Speaks "Done. [details]"
        → On "no": "Cancelled." [SESSION_END]
        → On change: Adjusts → re-confirms
        → On timeout: "Cancelled." [SESSION_END]
      
      If denied (RBAC):
        → [DENIED buzz, red LED]
        → Speaks "Sorry, that requires [role] permissions."
      
      If error:
        → [ERROR tone, red LED]
        → Speaks recovery phrase
        → Waits for retry or timeout
    
    After response, if follow-up available:
      → Speaks suggestion
      → Waits 5s for "yes" / new request / silence
    
    Session timeout (120s inactivity):
      → [SESSION_END tone, green LED]
      → Returns to idle

[Pi idle again — green LED, silent]
```

> **Zero touches throughout.** The nurse walks up, talks, gets answers, walks away. Hands never leave the patient.

---

## 15. Notification System

### Types

| Type | Target | Channel | Trigger |
|------|--------|---------|---------|
| TICKET_ASSIGNED | Specific staff | Mobile push | New task assignment |
| SLA_WARNING | Ward managers | Mobile push | 80% SLA elapsed |
| SLA_BREACHED | Manager + Leadership | Mobile push + Pi announcement | SLA exceeded |
| FATIGUE_ALERT | Manager | Mobile push | Zone fatigue ≥ HIGH |
| EQUIPMENT_RESERVED | Specific staff | Mobile push | Asset reserved for them |
| DISCHARGE_INITIATED | Cleaning + housekeeping staff | Mobile push + Pi | Bed needs prep |

### Pi Announcements

The Raspberry Pi can broadcast ward-level notifications:

```python
async def announce_on_pi(message: str, priority: str):
    """Broadcast a notification through the ward Pi speaker."""
    if priority in ("URGENT", "HIGH"):
        audio = await tts_engine.synthesize(f"Attention ward staff: {message}")
        await pi_ws.send(audio)
```

---

## 16. Audit & Observability

Every voice interaction is logged:

```python
@dataclass
class AuditEntry:
    id: str
    correlation_id: str
    timestamp: str
    user_id: str
    role: str
    ward: str
    intent: str
    request_text: str          # What the user said
    response_summary: str      # What the system did
    status: str                # SUCCESS | DENIED | FAILED
    duration_ms: int
    agent_used: str
    confidence: float
    device_type: str           # "RASPBERRY_PI" | "MOBILE" | "WEB"
    event_chain_id: str        # If this triggered a chain
```

---

## 17. Error Handling & Edge Cases

| Scenario | Handling |
|----------|---------|
| Wake word false positive | Pi asks "Did you say something?" — 3 second timeout |
| LLM timeout (>5s) | Fall back to keyword-based intent matching |
| Intent confidence < 0.5 | "I'm not sure what you mean. Could you rephrase?" |
| RBAC denial | "Sorry, [action] requires [role] permissions." |
| No equipment available | "No [type] available in your ward. Nearest: [ward] has [count]." |
| Database locked | Retry 3× with 100ms backoff, then report error |
| Pi disconnects | Auto-reconnect with exponential backoff |
| Ollama not running | "AI engine is starting up, please try again in a moment." |
| Session timeout | "Your session timed out. Say 'Hey Ward' to start a new one." |

---

## 18. Message Contracts (Summary)

> Full schemas in `docs/api/message-contracts.md`

### Core Types

| Type | Description |
|------|-------------|
| VoiceRequest | Client → Server (audio or text) |
| VoiceResponse | Server → Client (data + TTS text) |
| AgentRequest | Orchestrator → Agent |
| AgentResponse | Agent → Orchestrator |
| AgentEvent | Agent → Event Bus → Subscribers |
| ConversationTurn | One exchange in a session |

### Response Types

| Type | Content | Card |
|------|---------|------|
| TICKET | Ticket details with SLA | Green card with countdown |
| ASSET_LIST | Equipment availability | Grid with status badges |
| RESERVATION | Reserved asset details | Blue confirmation card |
| ROSTER | Staff on shift | Table with load indicators |
| FATIGUE | Zone fatigue scores | Heatmap with red/green zones |
| SUMMARY | Patient bed summary | Structured sections card |
| RESOURCE_UTIL | Equipment + ticket metrics | Dashboard with charts |
| WARD_KPIS | KPI dashboard with trends | Metrics + trend arrows |
| CROSS_WARD | Ward comparison table | Side-by-side rankings |
| PATIENT_FLOW | Admission/discharge flow | Flow diagram card |
| EVENT_CHAIN | Chain audit timeline | Event sequence card |
| CONFIRMATION | Voice confirmation prompt with preview | Voice prompt (Pi) / Action card (Mobile) |
| DENIED | RBAC denial message | Red warning card |

---

## 19. Data Model

> Full schema + seed data in `docs/demo/mock-data-examples.md`

### Tables

| Table | Purpose | Key Fields |
|-------|---------|-----------|
| `staff` | All ward personnel | staff_id, name, role, ward, zone |
| `shifts` | Current shift assignments | staff_id, shift_type, start/end, current_load |
| `tickets` | Operational tickets | ticket_id, category, priority, status, sla_minutes |
| `assets` | Medical equipment | asset_id, type, status, reserved_by |
| `patient_events` | Simulated EHR events | bed_id, event_type, source, text |
| `notifications` | Push notifications | target_user/role, type, read |
| `audit_log` | All voice interactions | user_id, intent, status, duration_ms |
| `event_log` | Event chain tracking | event_type, source_agent, chain_depth |
| `conversation_sessions` | Multi-turn sessions | session_id, user_id, turns_json, active_entities |

### New: Conversation Sessions Table

```sql
CREATE TABLE IF NOT EXISTS conversation_sessions (
    session_id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL REFERENCES staff(staff_id),
    started_at TEXT NOT NULL,
    last_activity TEXT NOT NULL,
    turns_json TEXT NOT NULL DEFAULT '[]',
    active_entities TEXT DEFAULT '{}',
    pending_confirmation TEXT,
    device_type TEXT CHECK(device_type IN ('RASPBERRY_PI','MOBILE','WEB')),
    closed INTEGER DEFAULT 0
);
```

---

## 20. API Reference

### REST Endpoints

| Method | Path | Description | Auth |
|--------|------|-------------|------|
| POST | `/api/auth/login` | Login with staff_id + PIN | Public |
| POST | `/api/voice` | Send text/audio, get response | JWT |
| GET | `/api/tickets?ward=X&status=Y` | List tickets | JWT |
| PATCH | `/api/tickets/{id}` | Update ticket | JWT + owner/manager |
| GET | `/api/assets?type=X&ward=Y` | List assets | JWT |
| POST | `/api/assets/{id}/reserve` | Reserve asset | JWT |
| GET | `/api/roster?ward=X` | Current roster | JWT |
| GET | `/api/fatigue?ward=X&zone=Y` | Fatigue scores | JWT + manager/leadership |
| GET | `/api/resources?ward=X` | Resource utilization | JWT + manager/leadership |
| GET | `/api/kpis?ward=X&period=Y` | Ward KPIs | JWT + manager/leadership |
| GET | `/api/wards/compare` | Cross-ward comparison | JWT + leadership |
| GET | `/api/events/chain/{id}` | Event chain audit | JWT + manager/leadership |
| GET | `/api/notifications` | User's notifications | JWT |
| GET | `/api/session/{id}` | Conversation session | JWT |

### WebSocket Endpoints

| Path | Description | Auth |
|------|-------------|------|
| `ws://host:8000/ws/voice?token=JWT` | Streaming voice (Pi + mobile) | JWT in query param |
| `ws://host:8000/ws/notifications?token=JWT` | Real-time notifications | JWT in query param |

---

## 21. Tech Stack & Project Structure

### Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| **LLM** | Ollama + Qwen2.5:7b | Ollama 0.5+, Qwen2.5 latest |
| **STT** | whisper.cpp (or faster-whisper) | base/small model |
| **TTS** | Piper TTS / espeak-ng | Latest |
| **Backend** | Python 3.11 + FastAPI | FastAPI 0.109+ |
| **Orchestrator** | LangChain + Ollama provider | LangChain 0.1+ |
| **Database** | SQLite | Built-in |
| **Auth** | PyJWT | 2.8+ |
| **Mobile** | React Native + Expo | Expo 50+ |
| **Pi Client** | Python + PyAudio + websockets | Pi OS (64-bit) |
| **Wake Word** | Porcupine / Snowboy / VAD | — |
| **MCP** | MCP SDK | 1.0+ |

### Project Structure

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
│   │   ├── tts.py             # Piper TTS / espeak
│   │   ├── session.py         # Conversation session manager
│   │   ├── earcons.py         # Audio earcon player
│   │   ├── confirmation.py    # Voice-only confirmation handler
│   │   ├── error_recovery.py  # Voice error recovery
│   │   └── earcons/           # Generated .wav earcon files
│   │       ├── wake_chime.wav
│   │       ├── success_arpeggio.wav
│   │       ├── error_tone.wav
│   │       ├── confirm_pips.wav
│   │       ├── thinking_ticks.wav
│   │       ├── notification_bell.wav
│   │       ├── session_end.wav
│   │       ├── denied_buzz.wav
│   │       └── listening_hum.wav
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
│   └── requirements.txt
├── mobile/
│   ├── App.tsx
│   ├── package.json
│   ├── app.json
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
│   └── generate_earcons.py    # Generates earcon .wav files programmatically
└── docs/
```

### Backend Dependencies (`requirements.txt`)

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

### Pi Client Dependencies (`pi_client/requirements.txt`)

```
websockets==12.0
sounddevice==0.4.6
numpy==1.26.3
pvporcupine==3.0.0
pygame==2.5.2
```

---

## 22. Client Interfaces (Pi + Mobile)

### Raspberry Pi — The Primary Demo Device

The Pi is the **hero of the demo**. It sits on the table. Judges see it. They talk to it.

#### Interaction Flow (Zero-Touch)
1. **Idle:** LED green, silent — "I'm ready"
2. **Wake word detected:** LED blue, `WAKE` chime — "I'm listening"
3. **Recording:** LED pulses blue, soft `LISTENING` hum — capturing speech
4. **Processing:** LED yellow, `THINKING` ticks — "working on it"
5. **Speaking response:** LED white — playing TTS
6. **Awaiting confirmation:** LED purple pulsing, `CONFIRM_NEEDED` pips — "say yes or no"
7. **Success:** LED green flash 2×, `SUCCESS` arpeggio — "done"
8. **Error:** LED red flash 2×, `ERROR` tone — recovery phrase spoken
9. **Ambient notification:** LED blue flash, `NOTIFICATION` bell — announcement spoken
10. **Session end:** LED returns to green, `SESSION_END` fade — back to idle

#### Pi Demo Script (Fully Hands-Free)
```
[Pi sits on table, green LED glowing, silent]

Presenter: "This is Ward Voice — it sits at the nursing station. 
            No one touches it. They just talk to it."

[Walks to Pi]
"Hey Ward"
[WAKE chime plays, blue LED]
"Bed 5 patient just discharged"
[THINKING ticks play, yellow LED, brief pause]
[SUCCESS arpeggio, white LED, speaks]: "Got it. I'll create a cleaning 
ticket for bed 5 and assign Lakshmi. Should I also release the equipment? 
Say yes or no."
"Yes, release everything"
[THINKING ticks, brief pause]
[SUCCESS arpeggio, speaks]: "Done. Cleaning ticket created, Lakshmi 
notified. O2 cylinder and monitor released. Bed 5 is ready for the 
next admission."
[SESSION_END fade tone, green LED]

Presenter: "She never touched anything. One conversation — seven actions."
```

### Mobile App — The Supporting Interface

The mobile app is for:
- **On-the-go use** — staff walking between rooms
- **Visual data** — cards, charts, lists
- **Leadership** — KPI dashboards
- **Notifications** — push alerts

#### Mobile Screens

| Screen | Purpose | Personas |
|--------|---------|----------|
| LoginScreen | Staff ID + PIN | All |
| DashboardScreen | Ward overview, recent tickets, notifications | All |
| VoiceScreen | Push-to-talk + response cards | Frontline + Manager |
| LeadershipScreen | KPI dashboard, cross-ward comparison | Leadership |

#### Card Types (Mobile)

| Card | Color | Content |
|------|-------|---------|
| Ticket | Green with countdown | Ticket details, SLA timer, assignee |
| Asset List | Blue grid | Equipment status badges |
| Roster | White table | Staff list with load indicators |
| Fatigue | Red/green heatmap | Zone scores, breakdown |
| Bed Summary | White with sections | Vitals, notes, labs, meds, alerts |
| KPI Dashboard | Purple metrics | Numbers + trend arrows + alerts |
| Cross-Ward | Comparison table | Side-by-side rankings |
| Event Chain | Timeline | Event sequence with timestamps |
| Confirmation | Yellow action | Preview + Voice prompt (Pi) or Confirm/Edit/Cancel buttons (Mobile) |
| Denial | Red warning | Permission denied message |

---

## 23. Demo Strategy — Value-Ordered

### Principle: Lead with Wow, End with Safety

Reorder the demo to show the most impressive, highest-value features first. Judges decide early. Start strong.

### Demo Flow (8 minutes total)

| Order | Flow | Time | Why This Order |
|-------|------|------|----------------|
| **1** | 🔊 **Pi Introduction + Discharge Cascade** | 120s | **WOW FACTOR** — physical device, one command → 7 actions. Sets the tone. |
| **2** | 🎫 **Ticket Creation (conversational)** | 90s | **Bread & butter** — shows the core use case everyone understands |
| **3** | ⚠️ **Fatigue Monitoring + Redistribution** | 90s | **Business innovation** — unique, no one else has this |
| **4** | 📋 **Patient Bed Summary** | 60s | **Clinical value** — 30-second handover vs 10 minutes |
| **5** | 🏥 **Leadership KPIs + Cross-Ward** | 60s | **Multi-persona** — same system serves CNO |
| **6** | 🔧 **Equipment Tracking** | 45s | **Practical utility** — equipment search + reserve |
| **7** | 👥 **Shift Roster** | 30s | **Quick win** — "who's on duty?" |
| **8** | 🚫 **RBAC Denial** | 15s | **Safety** — permissions work. End with trust. |

### Why This Order

| Old Order | Problem | New Order | Advantage |
|-----------|---------|-----------|-----------|
| Ticket first | Generic, doesn't differentiate | **Cascade first** | "7 actions from 1 command" is memorable |
| Equipment second | Low drama | **Ticket second** | After cascade, basic ticket feels natural |
| Fatigue fourth | Too late, judges already decided | **Fatigue third** | Business innovation shown early |
| Leadership last | Afterthought | **Leadership fifth** | Multi-persona shown mid-demo |
| RBAC early | Negative tone | **RBAC last** | End on safety, positive impression |

### Key Talking Points (for judges)

1. **"This is a physical ward device, not another phone app"** — point to Pi
2. **"One command triggered 7 coordinated actions in 3 seconds"** — discharge cascade
3. **"The LLM runs locally — no cloud, no API cost, no patient data leaving the hospital"** — Ollama + Qwen2.5
4. **"The nurse didn't fill a single form"** — voice-first
5. **"Fatigue monitoring is a first-of-its-kind feature"** — nobody else does this
6. **"Same platform serves nurse, manager, and CNO"** — multi-persona
7. **"Every action is auditable"** — audit log
8. **"The agents coordinate through events, not hard-coded scripts"** — real architecture

---

## 24. Build Plan

### Sprint Order (hackathon-optimized)

| Priority | Component | Time Est. | Why This Order |
|----------|-----------|-----------|---------------|
| P0 | Ollama + Qwen2.5 setup, basic tool calling | 2h | Foundation — everything depends on this |
| P0 | FastAPI + SQLite + seed data | 1h | Backend skeleton |
| P0 | Ticket Agent + Asset Agent | 2h | Core demo flows |
| P0 | Orchestrator + intent routing | 2h | Connects everything |
| P1 | WebSocket + Pi client (mic → server → speaker) | 3h | The demo hero |
| P1 | Whisper STT + Piper TTS (local) | 2h | Voice pipeline |
| P1 | Conversation session management | 2h | Multi-turn |
| P1 | Event Bus + discharge cascade | 2h | Killer feature |
| P2 | Fatigue Agent + redistribution | 2h | Business value |
| P2 | Summary Agent + MCP | 2h | Patient summaries |
| P2 | RBAC + confirmation flow | 1h | Safety layer |
| P2 | Mobile app (basic screens) | 3h | Visual interface |
| P3 | Leadership KPIs + cross-ward | 2h | Multi-persona |
| P3 | Notification system | 1h | Real-time alerts |
| P3 | Polish: LED status, earcons, wake word, fallbacks | 2h | Demo quality |

### Minimum Viable Demo (if short on time)

If pressed for time, these 4 features alone make a compelling demo:

1. ✅ **Pi + voice → ticket creation** (voice-first + hardware)
2. ✅ **Discharge cascade** (event chaining — WOW)
3. ✅ **Fatigue monitoring** (business innovation)
4. ✅ **RBAC denial** (safety)

---

## 25. Future Roadmap

| Phase | Feature | Value |
|-------|---------|-------|
| Post-hackathon | FHIR/HL7 integration for real EHR data | Clinical accuracy |
| Post-hackathon | Multi-language voice (Hindi, Tamil via Qwen2.5) | India-wide deployment |
| Post-hackathon | Fine-tune Qwen2.5 on hospital terminology | Better intent accuracy |
| Post-hackathon | Multiple Pi devices per ward (mesh) | Full ward coverage |
| v2 | Predictive analytics (admission/discharge forecasting) | Proactive operations |
| v2 | Integration with nurse call systems | Hardware ecosystem |
| v2 | Mobile offline mode with sync | Rural hospital support |
| v3 | Multi-hospital deployment | Enterprise scale |
| v3 | Clinical decision support (with physician oversight) | Clinical value |

---

*Version 6.0 · February 14, 2026 · Hands-free UX · Conversational-first · Raspberry Pi · Ollama + Qwen2.5 · Value-ordered demo*
