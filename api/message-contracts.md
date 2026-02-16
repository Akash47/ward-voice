# Message Contracts

All communication in Ward Voice follows typed message envelopes. This document defines every message schema.

> **LLM:** Ollama + Qwen2.5 (local inference) · **Clients:** Raspberry Pi (WebSocket streaming) + Mobile (REST/WebSocket)

---

## Core Envelopes

### VoiceRequest (Client → Server)

```json
{
  "messageId": "string (uuid)",
  "timestamp": "string (ISO 8601)",
  "actor": {
    "userId": "string",
    "role": "DOCTOR | NURSE | HOUSEKEEPING | MANAGER | LEADERSHIP",
    "ward": "string",
    "deviceId": "string (optional)",
    "deviceType": "RASPBERRY_PI | MOBILE | WEB"
  },
  "input": {
    "type": "AUDIO | TEXT",
    "audio": "base64 string (if AUDIO, from mobile) or raw bytes (if WebSocket from Pi)",
    "text": "string (if TEXT, or after transcription)",
    "locale": "string (default: en-IN)"
  },
  "context": {
    "sessionId": "string",
    "previousIntents": ["string"],
    "previousEntities": {},
    "conversationTurnCount": "number"
  }
}
```

### VoiceResponse (Server → Client)

```json
{
  "messageId": "string (uuid)",
  "correlationId": "string (matches request messageId)",
  "timestamp": "string (ISO 8601)",
  "status": "SUCCESS | NEEDS_CONFIRMATION | DENIED | FAILED | CLARIFY",
  "type": "TICKET | ASSET_LIST | RESERVATION | ROSTER | FATIGUE | SUMMARY | CONFIRMATION | ERROR | DENIED | RESOURCE_UTIL | WARD_KPIS | CROSS_WARD | PATIENT_FLOW | EVENT_CHAIN",
  "data": {},
  "explain": "string (human-readable explanation of what happened)",
  "ttsText": "string (what to speak back — always present for Pi, optional for mobile)",
  "ttsAudio": "base64 string (pre-rendered audio for Pi, optional)",
  "followUp": "string (proactive suggestion, nullable — e.g., 'Want me to release equipment too?')"
}
```

### WebSocket Voice Stream (Pi ↔ Server)

For Raspberry Pi streaming, audio is sent as binary frames over WebSocket:

```json
// Initial handshake (JSON text frame)
{
  "type": "AUTH",
  "token": "string (JWT)",
  "deviceType": "RASPBERRY_PI",
  "sampleRate": 16000,
  "channels": 1,
  "format": "WAV"
}

// Audio data: binary frames (raw PCM/WAV chunks)
// Server responds with:
{
  "type": "TRANSCRIPT",
  "text": "Bed 5 needs cleaning",
  "isFinal": true
}

// Then:
{
  "type": "RESPONSE",
  "ttsText": "Creating a cleaning ticket for bed 5...",
  "ttsAudio": "base64 (Piper TTS rendered audio)",
  "data": { ... },
  "status": "SUCCESS"
}

// Session keepalive:
{
  "type": "PING"
}
```

### Conversation Session

```json
{
  "sessionId": "string (uuid)",
  "userId": "string",
  "deviceType": "RASPBERRY_PI | MOBILE | WEB",
  "startedAt": "string (ISO 8601)",
  "lastActivity": "string (ISO 8601)",
  "turns": [
    {
      "role": "user | assistant",
      "text": "string",
      "intent": "string (if user turn)",
      "entities": {},
      "agentUsed": "string (if assistant turn)",
      "timestamp": "string (ISO 8601)"
    }
  ],
  "activeEntities": {
    "bed": "Bed5",
    "patient": "P123",
    "lastTicket": "TK-011"
  },
  "pendingConfirmation": {
    "action": "string (intent)",
    "preview": "string",
    "data": {}
  },
  "closed": "boolean",
  "timeoutSeconds": 120
}
```

---

## Agent Envelopes

### AgentRequest (Orchestrator → Agent)

```json
{
  "messageId": "string (uuid)",
  "correlationId": "string",
  "intent": "string (CREATE_TICKET, FIND_EQUIPMENT, etc.)",
  "actor": {
    "userId": "string",
    "role": "string",
    "ward": "string"
  },
  "params": {},
  "constraints": {
    "confirmed": "boolean",
    "maxResponseMs": "number (default: 2000)"
  }
}
```

### AgentResponse (Agent → Orchestrator)

```json
{
  "messageId": "string (uuid)",
  "correlationId": "string",
  "status": "SUCCESS | FAILED | NOT_FOUND",
  "type": "string (matches VoiceResponse types)",
  "data": {},
  "explain": "string",
  "processingMs": "number"
}
```

---

## Data Type Schemas

### Ticket

```json
{
  "ticketId": "string",
  "category": "CLEANING | TRANSPORT | MAINTENANCE | SUPPLIES",
  "location": "string (e.g., Bed5)",
  "ward": "string",
  "priority": "LOW | NORMAL | HIGH | URGENT",
  "status": "OPEN | IN_PROGRESS | COMPLETED | CANCELLED | ESCALATED",
  "slaMinutes": "number",
  "slaRemainingMinutes": "number (computed)",
  "assignedTo": "string (userId or team name)",
  "createdBy": "string (userId)",
  "createdAt": "string (ISO 8601)",
  "updatedAt": "string (ISO 8601, nullable)",
  "completedAt": "string (ISO 8601, nullable)",
  "notes": "string (nullable)"
}
```

### Asset

```json
{
  "assetId": "string",
  "type": "WHEELCHAIR | INFUSION_PUMP | MONITOR | WORKSTATION | OXYGEN_CYLINDER",
  "name": "string",
  "ward": "string",
  "room": "string",
  "status": "AVAILABLE | RESERVED | IN_USE | MAINTENANCE",
  "reservedBy": "string (nullable)",
  "reservedUntil": "string (ISO 8601, nullable)",
  "lastSeen": "string (ISO 8601)"
}
```

### Roster Entry

```json
{
  "staffId": "string",
  "name": "string",
  "role": "string",
  "ward": "string",
  "zone": "string",
  "shiftType": "MORNING | AFTERNOON | NIGHT",
  "startTime": "string (ISO 8601)",
  "endTime": "string (ISO 8601)",
  "breakTaken": "boolean",
  "currentLoad": "number (open tasks count)"
}
```

### Fatigue Score

```json
{
  "zone": "string",
  "score": "number (0.0 - 1.0)",
  "level": "LOW | MODERATE | HIGH | CRITICAL",
  "staffCount": "number",
  "breakdown": {
    "tasksLast4Hours": "number",
    "overtimeHours": "number",
    "breakRatio": "number (0.0 - 1.0)",
    "patientStaffRatio": "number"
  },
  "staff": [
    {
      "staffId": "string",
      "name": "string",
      "score": "number",
      "level": "string"
    }
  ]
}
```

### Redistribution Suggestion

```json
{
  "fromZone": "string",
  "toZone": "string",
  "tasksToMove": "number",
  "reason": "string"
}
```

### Bed Summary

```json
{
  "bedId": "string",
  "ward": "string",
  "timeRange": "string (e.g., Last 24 hours)",
  "summary": "string (natural language, generated by Qwen2.5 via Ollama)",
  "sections": {
    "vitals": [{ "time": "string", "text": "string", "source": "string" }],
    "notes": [{ "time": "string", "text": "string", "source": "string" }],
    "labs": [{ "time": "string", "text": "string", "source": "string" }],
    "tasks": [{ "text": "string", "source": "string" }],
    "alerts": [{ "time": "string", "text": "string", "source": "string" }]
  },
  "disclaimer": "⚠️ Not medical advice — verify in EHR"
}
```

### Confirmation Prompt

```json
{
  "correlationId": "string",
  "action": "string (intent name)",
  "preview": "string (human-readable description of what will happen)",
  "ttsText": "string (spoken confirmation prompt — always includes 'Say yes, no, or tell me what to change')",
  "options": ["confirm", "edit", "cancel"],
  "voiceAccepted": {
    "confirm": ["yes", "yeah", "sure", "confirm", "go ahead", "do it", "okay"],
    "cancel": ["no", "cancel", "stop", "never mind", "abort"],
    "edit": ["change", "edit", "actually", "wait", "instead"]
  },
  "timeoutSeconds": 8,
  "rePromptOnTimeout": true
}
```

### Resource Utilization

```json
{
  "ward": "string",
  "timestamp": "string (ISO 8601)",
  "beds": {
    "total": "number",
    "occupied": "number",
    "available": "number",
    "occupancyRate": "number (0.0 - 1.0)"
  },
  "equipment": {
    "wheelchairs": { "total": "number", "available": "number" },
    "infusionPumps": { "total": "number", "available": "number" },
    "monitors": { "total": "number", "available": "number" }
  },
  "staff": {
    "onDuty": "number",
    "nursePatientRatio": "number",
    "averageFatigueScore": "number (0.0 - 1.0)"
  },
  "openTickets": {
    "total": "number",
    "byCategory": {
      "CLEANING": "number",
      "TRANSPORT": "number",
      "MAINTENANCE": "number",
      "SUPPLIES": "number"
    }
  }
}
```

### Ward KPIs

```json
{
  "ward": "string",
  "period": "string (e.g., last_24h, last_7d)",
  "timestamp": "string (ISO 8601)",
  "kpis": {
    "avgTicketResolutionMin": "number",
    "slaComplianceRate": "number (0.0 - 1.0)",
    "bedTurnoverRate": "number",
    "avgDischargeToCleanMin": "number",
    "equipmentUtilizationRate": "number (0.0 - 1.0)",
    "staffFatigueIndex": "number (0.0 - 1.0)",
    "patientSatisfactionProxy": "number (0.0 - 1.0, nullable)"
  },
  "trends": {
    "ticketVolume": [{ "hour": "number", "count": "number" }],
    "fatigueOverTime": [{ "hour": "number", "avgScore": "number" }]
  }
}
```

### Cross-Ward Comparison

```json
{
  "comparedWards": ["string"],
  "timestamp": "string (ISO 8601)",
  "wards": [
    {
      "ward": "string",
      "bedOccupancy": "number (0.0 - 1.0)",
      "openTickets": "number",
      "avgResolutionMin": "number",
      "slaCompliance": "number (0.0 - 1.0)",
      "fatigueIndex": "number (0.0 - 1.0)",
      "equipmentAvailability": "number (0.0 - 1.0)"
    }
  ],
  "highlights": ["string (e.g., 'Ward 3C has highest SLA compliance at 94%')"],
  "recommendations": ["string (e.g., 'Consider moving 1 nurse from 3B to 3C')"]
}
```

### Patient Flow

```json
{
  "ward": "string",
  "period": "string",
  "timestamp": "string (ISO 8601)",
  "admissions": "number",
  "discharges": "number",
  "transfers": {
    "in": "number",
    "out": "number"
  },
  "avgLengthOfStayHours": "number",
  "pendingDischarges": [
    {
      "bedId": "string",
      "patientId": "string",
      "expectedDischargeTime": "string (ISO 8601)",
      "blockers": ["string (e.g., 'awaiting pharmacy', 'transport pending')"]
    }
  ],
  "predictedAdmissions": "number (next 4 hours, nullable)"
}
```

---

## Hands-Free UX Schemas

### Audio Earcon

Earcons are short audio cues played by the Pi to indicate system state — hands-free awareness without looking at LEDs.

```json
{
  "earconType": "WAKE | LISTENING | THINKING | SUCCESS | ERROR | CONFIRM_NEEDED | NOTIFICATION | SESSION_END | DENIED",
  "filename": "string (e.g., wake_chime.wav)",
  "durationMs": "number",
  "playBefore": "string (nullable — play before this action, e.g., 'TTS')",
  "blocking": "boolean (wait for earcon to finish before next action)"
}
```

#### Earcon Catalog

| Type | Sound | Duration | Trigger |
|------|-------|----------|---------|
| `WAKE` | Rising two-tone chime | 300ms | Wake word detected |
| `LISTENING` | Soft sustained hum | Looping | While recording speech |
| `THINKING` | Three gentle ticks | 600ms | Processing request |
| `SUCCESS` | Bright ascending arpeggio | 400ms | Action completed |
| `ERROR` | Low descending tone | 400ms | Action failed or unclear |
| `CONFIRM_NEEDED` | Two quick pips | 250ms | Awaiting voice confirmation |
| `NOTIFICATION` | Single bell tone | 200ms | Ambient alert incoming |
| `SESSION_END` | Soft fade-out tone | 300ms | Session timeout / goodbye |
| `DENIED` | Low buzz | 300ms | RBAC denial |

### Voice Confirmation (Pi ↔ Server)

Voice-only confirmation protocol — never requires touch. Sent as part of the WebSocket voice stream.

```json
// Server → Pi: Confirmation request (replaces button-based confirm)
{
  "type": "CONFIRM_REQUEST",
  "earcon": "CONFIRM_NEEDED",
  "ttsText": "I'll create a HIGH priority cleaning ticket for bed 5 and assign Lakshmi. Say yes to confirm, no to cancel, or tell me what to change.",
  "ttsAudio": "base64 (pre-rendered audio)",
  "preview": {
    "action": "CREATE_TICKET",
    "summary": "HIGH cleaning ticket → Bed 5 → Lakshmi Devi",
    "details": {
      "category": "CLEANING",
      "priority": "HIGH",
      "location": "Bed5",
      "assignedTo": "H001"
    }
  },
  "acceptedResponses": {
    "YES": ["yes", "yeah", "sure", "confirm", "go ahead", "do it", "okay"],
    "NO": ["no", "cancel", "stop", "never mind", "abort"],
    "CHANGE": ["change", "edit", "actually", "wait", "instead"]
  },
  "timeout": {
    "firstPromptSeconds": 8,
    "rePromptText": "Still there? Assign cleaning for bed 5 to Lakshmi?",
    "finalTimeoutSeconds": 8,
    "timeoutAction": "CANCEL",
    "timeoutText": "No response. I've cancelled that. Say Hey Ward when you're ready."
  }
}

// Pi → Server: User's voice confirmation response
{
  "type": "CONFIRM_RESPONSE",
  "sessionId": "string",
  "correlationId": "string (matches original request)",
  "responseType": "YES | NO | CHANGE | TIMEOUT",
  "rawText": "string (transcribed speech, e.g., 'yes go ahead')",
  "modification": "string (nullable — if CHANGE, what the user said, e.g., 'assign to Fatima instead')"
}
```

### Ambient Notification (Server → Pi)

Proactive announcements delivered through the Pi speaker — staff don't need to check phones.

```json
{
  "type": "AMBIENT_NOTIFICATION",
  "notificationId": "string (uuid)",
  "timestamp": "string (ISO 8601)",
  "priority": "LOW | NORMAL | HIGH | URGENT",
  "earcon": "NOTIFICATION",
  "ttsText": "string (what to announce — e.g., 'Attention: Cleaning ticket for bed 3 is approaching SLA — 6 minutes remaining.')",
  "ttsAudio": "base64 (pre-rendered audio, nullable)",
  "eventType": "string (SLA_WARNING, TICKET_ASSIGNED, FATIGUE_CRITICAL, etc.)",
  "targetAudience": "ALL | ROLE | SPECIFIC_USER",
  "targetRole": "string (nullable)",
  "targetUserId": "string (nullable)",
  "ward": "string",
  "interruptPolicy": {
    "canInterruptActive": false,
    "queueIfBusy": true,
    "maxQueueSize": 5,
    "expiresAfterSeconds": 300
  },
  "relatedId": "string (ticketId, assetId, etc.)"
}
```

### Pi State Update (Server → Pi)

Controls the Pi's LED and audio state for hands-free feedback.

```json
{
  "type": "STATE_UPDATE",
  "state": "IDLE | LISTENING | PROCESSING | SPEAKING | CONFIRMING | SUCCESS | ERROR | DENIED | NOTIFICATION | RECONNECTING",
  "led": {
    "color": "GREEN | BLUE | YELLOW | WHITE | PURPLE | RED",
    "pattern": "SOLID | PULSE | FLASH | FADE"
  },
  "earcon": "string (nullable — earcon to play)",
  "duration": "number (nullable — auto-revert to IDLE after ms)"
}
```

### Proactive Follow-Up (embedded in VoiceResponse)

```json
{
  "followUp": {
    "suggestion": "string (e.g., 'Should I also release the equipment from bed 5?')",
    "triggerAction": "string (intent to execute if user says yes)",
    "triggerParams": {},
    "timeoutSeconds": 5,
    "timeoutAction": "DISMISS"
  }
}
```

> **Note:** `followUp` is embedded in the `VoiceResponse` — not a separate message. The Pi speaks it as part of the response, then listens for "yes" / silence.

---

## Event Bus Schemas

### AgentEvent

Emitted by agents when significant actions occur, consumed by other agents via the in-process Event Bus for use-case chaining.

```json
{
  "eventId": "string (uuid)",
  "eventType": "TICKET_CREATED | TICKET_COMPLETED | DISCHARGE_INITIATED | ASSET_RESERVED | ASSET_RELEASED | SLA_WARNING | SLA_BREACHED | FATIGUE_CRITICAL | SHIFT_HANDOVER | RESOURCE_THRESHOLD",
  "timestamp": "string (ISO 8601)",
  "sourceAgent": "string (e.g., TicketAgent, AssetAgent)",
  "ward": "string",
  "data": {},
  "correlationId": "string (original request that triggered the chain, nullable)"
}
```

#### Event Type Data Payloads

**TICKET_CREATED / TICKET_COMPLETED:**
```json
{
  "ticketId": "string",
  "category": "string",
  "priority": "string",
  "location": "string",
  "assignedTo": "string (nullable)"
}
```

**DISCHARGE_INITIATED:**
```json
{
  "bedId": "string",
  "patientId": "string",
  "dischargeTime": "string (ISO 8601)",
  "cleaningRequired": "boolean",
  "equipmentToRelease": ["string (assetId)"]
}
```

**ASSET_RESERVED / ASSET_RELEASED:**
```json
{
  "assetId": "string",
  "assetType": "string",
  "reservedBy": "string (nullable)",
  "ward": "string"
}
```

**SLA_WARNING / SLA_BREACHED:**
```json
{
  "ticketId": "string",
  "category": "string",
  "slaMinutes": "number",
  "elapsedMinutes": "number",
  "assignedTo": "string"
}
```

**FATIGUE_CRITICAL:**
```json
{
  "zone": "string",
  "score": "number",
  "affectedStaff": ["string (staffId)"],
  "suggestedRedistribution": {}
}
```

**SHIFT_HANDOVER:**
```json
{
  "outgoingShift": "string",
  "incomingShift": "string",
  "ward": "string",
  "pendingItems": "number"
}
```

**RESOURCE_THRESHOLD:**
```json
{
  "resource": "string (e.g., wheelchairs, beds)",
  "currentAvailable": "number",
  "threshold": "number",
  "ward": "string"
}
```

### Event Chain Record

Returned when querying the event chain audit trail.

```json
{
  "chainId": "string (uuid)",
  "triggerEvent": "string (eventType)",
  "triggerEventId": "string (uuid)",
  "timestamp": "string (ISO 8601)",
  "events": [
    {
      "sequence": "number",
      "eventId": "string",
      "eventType": "string",
      "sourceAgent": "string",
      "timestamp": "string (ISO 8601)",
      "data": {}
    }
  ],
  "totalEvents": "number",
  "durationMs": "number (time from first to last event)"
}
```

### Audit Log Entry

```json
{
  "id": "string (uuid)",
  "correlationId": "string",
  "timestamp": "string (ISO 8601)",
  "userId": "string",
  "role": "string",
  "ward": "string",
  "intent": "string",
  "requestText": "string",
  "responseSummary": "string",
  "status": "SUCCESS | DENIED | FAILED | CANCELLED",
  "durationMs": "number",
  "agentUsed": "string",
  "confidence": "number (0.0 - 1.0)"
}
```

### Notification

```json
{
  "id": "string (uuid)",
  "targetUser": "string (nullable — if targeted to specific user)",
  "targetRole": "string (nullable — if targeted to role in ward)",
  "targetWard": "string",
  "title": "string",
  "body": "string",
  "type": "TICKET_CREATED | TICKET_ASSIGNED | TICKET_UPDATED | SLA_WARNING | SLA_BREACHED | FATIGUE_ALERT | TASK_ASSIGNED | EQUIPMENT_RESERVED | DISCHARGE_INITIATED | RESOURCE_THRESHOLD | EVENT_CHAIN_COMPLETE",
  "relatedId": "string (ticketId, assetId, etc.)",
  "read": "boolean",
  "createdAt": "string (ISO 8601)"
}
```

---

*Last Updated: February 14, 2026 — v5.0 (5 Personas incl. DOCTOR, Hands-Free UX schemas, Voice Confirmation, Audio Earcons, Ambient Notifications, Pi State, Conversational sessions, WebSocket, Ollama/Qwen2.5, Event Bus)*
