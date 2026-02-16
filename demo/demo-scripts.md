# Demo Scripts — Value-Ordered

Step-by-step demo flows for the Ward Voice hackathon presentation.  
**Total demo time: 8 minutes (8 flows) · Ordered by audience impact**

> **Principle:** Lead with WOW, show business value early, end with safety. Judges decide in the first 2 minutes.

---

## Pre-Demo Setup Checklist

| # | Task | Command / Action | Verify |
|---|------|-----------------|--------|
| 1 | Ollama running with Qwen2.5 | `ollama run qwen2.5:7b "hello"` | Model responds, warm cache |
| 2 | Backend running | `python main.py` | `Uvicorn running on http://0.0.0.0:8000` |
| 3 | Database freshly seeded | `python seed.py` | `✅ Database seeded` |
| 4 | Raspberry Pi powered on & connected | Pi green LED, chime on boot | Say "Hey Ward" → chime response |
| 5 | Mobile app running | `npx expo start` | QR code visible |
| 6 | Test Pi voice round-trip | Say "Hey Ward, who is on duty?" | Pi speaks roster back |
| 7 | Test mobile login | Login as N001, PIN 1234 | Dashboard loads |
| 8 | Second device ready | Login as D001, PIN 5678 | Doctor dashboard |
| 9 | Third device ready | Login as M001, PIN 4321 | Manager dashboard |
| 10 | Fourth device/tab ready | Login as L001, PIN 9999 | Leadership dashboard |

### Fallback: If Pi Voice Fails
- Switch to **mobile app** push-to-talk — all flows work identically
- Or type commands in mobile text input mode

### Fallback: If Ollama is Slow
- Pre-warm model: `ollama run qwen2.5:7b "hello"` before demo
- If still slow, set `DEMO_MODE=true` in `.env` for cached responses

---

## Demo Flow 1: 🔊 Pi Introduction + Discharge Cascade (120 seconds) ⭐⭐⭐

> **WHY FIRST:** Physical hardware + 7 automated actions from 1 command = maximum wow factor. Sets the tone for everything.

**Device:** Raspberry Pi kiosk (on table, visible to all)  
**Persona:** Nurse Priya (N001)  
**Story:** Patient at bed 5 is being discharged. One voice command triggers a full cascade.

### Script

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | **Point to Pi on table** | "This is Ward Voice — it sits at the nursing station. Always on, always listening. Nobody touches it." |
| 2 | Walk to Pi, say: **"Hey Ward"** | 🔵 Blue LED, [WAKE chime] — "I'm listening" |
| 3 | Say: **"Bed 5 patient just discharged"** | 🟡 Yellow LED, [THINKING ticks] |
| 4 | Wait ~2 seconds | Pi speaks: *"Got it. I'll create a cleaning ticket for bed 5 and assign Lakshmi — she's in Zone 1 with the lowest load. Should I also release the O2 cylinder and monitor from bed 5? Say yes or no."* |
| 5 | Say: **"Yes, release everything"** | 🟡 [THINKING ticks] |
| 6 | Wait ~2 seconds | [SUCCESS arpeggio] Pi speaks: *"Done. Cleaning ticket TK-011 created, Lakshmi notified. O2 cylinder and monitor released. Bed 5 is ready for the next admission."* |
| 7 | *(Show mobile — Lakshmi's view)* | Notification: "New cleaning task — Bed 5 post-discharge" |
| 8 | *(Show event chain on mobile)* | Timeline: 7 events triggered in 3 seconds |
| 9 | Count the actions aloud | "That was 1 voice command → 7 automated actions → 3 seconds. She never touched anything." |

### Talking Points
- **"This is a PHYSICAL DEVICE on the ward — not another phone app. Nobody touches it."**
- **"One voice command. Seven coordinated actions. Three seconds. Completely hands-free."**
- "Today this discharge cascade requires 4 phone calls, 3 WhatsApp messages, and 15 minutes."
- "The AI runs LOCALLY on Ollama — no cloud, no API cost, no patient data leaving the hospital."
- "Each agent reacted independently through event chaining — not a hardcoded script."
- "Every action is in the audit log — fully traceable."
- "Notice the audio cues — the chime tells her it's listening, the ticks tell her it's thinking, the arpeggio tells her it's done. All without looking at a screen."

---

## Demo Flow 2: 🎫 Ticket Creation — Conversational (90 seconds) ⭐⭐

> **WHY SECOND:** Core use case everyone understands. Shows conversational multi-turn (not just one-shot).

**Device:** Raspberry Pi  
**Persona:** Nurse Priya (N001)  
**Story:** Spill in the washroom — urgent cleanup needed. Shows natural conversation flow.

### Script

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Say: **"Hey Ward"** | 🔵 Blue LED, [WAKE chime] |
| 2 | Say: **"There's a spill in washroom 2, it's urgent"** | [THINKING ticks] |
| 3 | Wait ~2 seconds | [CONFIRM_NEEDED pips] Pi speaks: *"I'll create an URGENT cleaning ticket for Washroom 2. Nobody from housekeeping is currently assigned to Zone 2 — should I assign Lakshmi from Zone 1? Say yes, or tell me who else."* |
| 4 | Say: **"No, is Fatima available?"** | [THINKING ticks] |
| 5 | Wait ~1 second | Pi speaks: *"Fatima is on afternoon shift starting at 2 PM — she's not on duty yet. Lakshmi has 2 active tasks. Want me to assign Lakshmi?"* |
| 6 | Say: **"Yes"** | [SUCCESS arpeggio] Pi speaks: *"Done. URGENT cleaning ticket created for Washroom 2, assigned to Lakshmi. SLA is 7 minutes. Anything else?"* |
| 7 | Say: **"No, thanks"** | [SESSION_END tone] Pi speaks: *"You're welcome. Stay safe."* 🟢 Green LED |

### Talking Points
- "Notice the **conversation** — she said 'no', asked a follow-up, got context, then decided. All by voice."
- "The system remembered we're talking about Washroom 2 — she didn't repeat it."
- "Auto-priority: 'urgent' in her speech → URGENT priority → SLA cut to 7.5 minutes."
- "The nurse didn't fill a single form. Didn't touch a single button. Hands-free, eyes on patients."
- "The confirmation was voice-only — 'say yes or tell me who else.' Not a button on screen."

---

## Demo Flow 3: ⚠️ Fatigue Monitoring + Redistribution (90 seconds) ⭐⭐

> **WHY THIRD:** Business innovation — unique feature nobody else has. Shows it early before judges disengage.

**Device:** Mobile app (voice-activated — switch to Manager)  
**Persona:** Manager Ravi Menon (M001)  
**Story:** Checking staff wellbeing during a busy morning shift. Voice-only interaction on mobile.

### Script

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | *(Switch to Manager device)* Login as Ravi Menon (M001, PIN 4321) | Manager dashboard |
| 2 | Say: **"Hey Ward, show fatigue levels for the ward"** | Processing |
| 3 | Wait ~2 seconds | Fatigue dashboard card with per-zone breakdown |
| 4 | Point out: Zone-1 score 0.78 (HIGH) | Red indicator, breakdown: high tasks, missed breaks |
| 5 | Say: **"Why is Zone 1 so high?"** | Detail card: "Anil Kumar has 5 tasks in 4 hours with no break. Priya Sharma has 3 tasks with 1 break." |
| 6 | Say: **"Redistribute tasks from Zone 1 to Zone 2"** | Voice prompt: "Move 2 tasks from Zone-1 to Zone-2? Meera Reddy has capacity. Say yes to confirm, or tell me what to change." |
| 7 | Say: **"Yes"** | [SUCCESS earcon] "Done. 2 tasks redistributed — Zone-1 score now 0.52 (MODERATE). Staff notified." |

### Talking Points
- "This is the **business innovation** — real-time staff fatigue monitoring."
- "Formula: tasks/4hr (35%), overtime (25%), break ratio (20%), patient-staff ratio (20%)."
- "Managers can act BEFORE burnout — proactive, not reactive."
- "Redistribution is one voice command away — the system knows who has capacity. No forms, no calls."

---

## Demo Flow 4: 📋 Patient Bed Summary (60 seconds) ⭐

> **WHY FOURTH:** Clinical value — 30-second handover vs 10 minutes reading charts.

**Device:** Raspberry Pi  
**Persona:** Nurse Priya (N001)  
**Story:** Starting shift, needs to catch up on patient at Bed 5.

### Script

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Say: **"Hey Ward, summarize bed 5"** | 🔵 [WAKE chime] → 🟡 [THINKING ticks] (slightly longer — LLM generates narrative) |
| 2 | Wait ~3 seconds | Pi speaks a concise summary: *"Bed 5, post-angioplasty patient. Vitals improving — BP down from 142/88 to 130/78. Morning meds given. Fall risk moderate. Next: repeat ECG at 4 PM, evening vitals at 6 PM. Quick reminder — this is operational data, verify in the patient chart."* |
| 3 | *(Show mobile)* | Summary card with structured sections: Vitals, Notes, Labs, Meds, Alerts, Tasks |
| 4 | Pi follows up | *"Want me to summarize the next bed?"* |

### Talking Points
- "30-second verbal handover instead of 10 minutes reading charts. Completely hands-free."
- "Generated locally by Qwen2.5 — no patient data leaves the hospital."
- "Safety disclaimer is spoken — 'verify in the patient chart' — not just shown on screen."
- "The system proactively asks 'want the next bed?' — so the nurse keeps going without forming new requests."

---

## Demo Flow 5: 🏥 Leadership KPIs + Cross-Ward (60 seconds)

> **WHY FIFTH:** Shows multi-persona value — same platform serves CNO.

**Device:** Mobile app (switch to Leadership)  
**Persona:** CNO Dr. Anita Sharma (L001)  
**Story:** Hospital leadership reviewing operational KPIs.

### Script

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | *(Switch to Leadership device)* Login as CNO (L001, PIN 9999) | Leadership dashboard |
| 2 | Say: **"Ward KPIs this week"** | KPI card: SLA 82% ↑, Resolution 22 min, Fatigue 0.45 ↑ |
| 3 | Point out alerts | "Break compliance dropped 10%", "Zone-1 fatigue HIGH for 3 shifts" |
| 4 | Say: **"Compare all wards"** | Cross-ward card: Cardiology-A vs Orthopedics-B vs General-C |
| 5 | Point out insight | "General-C has highest volume and fatigue — consider staffing adjustment" |

### Talking Points
- "The CNO didn't open a dashboard — just asked a question."
- "Same agent architecture that creates cleaning tickets also generates board-ready KPIs."
- "Uses our existing MCP server for enriched data."

---

## Demo Flow 6: 🔧 Equipment Tracking (45 seconds)

> **WHY SIXTH:** Practical utility — quick, easy demo.

**Device:** Raspberry Pi  
**Persona:** Nurse Priya (N001)

### Script

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Say: **"Hey Ward, I need a wheelchair"** | [WAKE chime] → [THINKING ticks] → Pi speaks: *"Found 2 available wheelchairs. Wheelchair 1 in Store 1, Wheelchair 4 in Store 2. Want me to reserve one?"* |
| 2 | Say: **"Reserve wheelchair 1 for one hour"** | [CONFIRM_NEEDED pips] → *"Wheelchair 1 in Store 1, reserved for 1 hour. Confirm?"* → Say **"Yes"** → [SUCCESS arpeggio] *"Done. Wheelchair 1 reserved for Priya until 11:15. It's in Store 1."* |

### Talking Points
- "Real-time equipment visibility — no walking around to find things."
- "Voice reservation prevents conflicts — two nurses won't go to the same wheelchair."

---

## Demo Flow 7: 👥 Shift Roster (30 seconds)

> **WHY SEVENTH:** Quick win — simple, universally useful.

**Device:** Raspberry Pi  
**Persona:** Nurse Priya (N001)

### Script

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Say: **"Hey Ward, who is on duty?"** | [WAKE chime] → [THINKING ticks] → Pi speaks roster: *"Morning shift in Cardiology-A: 1 doctor — Dr. Vikram. 3 nurses — Priya, Anil, Meera. 2 housekeeping — Lakshmi, Fatima. Anil has the highest load at 5 tasks."* |
| 2 | *(Show mobile)* | Roster card with load indicators |

### Talking Points
- "Instant team visibility — filtered to her ward automatically."

---

## Demo Flow 8: 🚫 RBAC Denial (15 seconds)

> **WHY LAST:** Safety — end on trust. Quick and punchy.

**Device:** Raspberry Pi  
**Persona:** Nurse Priya (N001)

### Script

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Say: **"Hey Ward, redistribute tasks between zones"** | [DENIED buzz, 🔴 red LED] Pi speaks: *"Sorry, task redistribution requires Manager permissions. You can view fatigue levels, but redistribution needs Ravi or another manager."* |

### Talking Points
- "Role-based access — every action checks permissions."
- "Denials are polite, helpful, and audit-logged."

---

## 📖 Extended Scenario Library — Per Persona

> These scenarios go beyond the 8-minute demo. Use them for deep-dives, Q&A, or extended hackathon showcases.  
> Each persona has 6–8 realistic voice interactions showing the breadth of the system.

---

### 🩺 NURSE Persona — Priya Sharma (N001)

> **Context:** Bedside nurse, Cardiology-A, Zone-1. Morning shift. Hands are often occupied with patient care.

#### Scenario N-1: Medication Reminder Check

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Priya** | *"Hey Ward, any pending tasks for bed 5?"* |
| 2 | **Ward** | [WAKE → THINKING] *"Bed 5 has 2 pending tasks. Repeat ECG due at 4 PM and evening vitals check at 6 PM. Want me to set a reminder?"* |
| 3 | **Priya** | *"Yes, remind me 15 minutes before the ECG."* |
| 4 | **Ward** | [SUCCESS] *"Reminder set for 3:45 PM — I'll announce it on the Pi. Anything else?"* |
| 5 | **Priya** | *"No, thanks."* |
| 6 | **Ward** | [SESSION_END] *"You're welcome."* |

#### Scenario N-2: Multi-Bed Handover Walkthrough

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Priya** | *"Hey Ward, I'm starting my shift. Walk me through my beds."* |
| 2 | **Ward** | *"You have 4 beds assigned. Bed 5: post-angioplasty, stable, vitals improving. Bed 3: oxygen outlet issue — maintenance ticket open. Bed 8: routine, morning clean done. Bed 2: wheelchair transport pending to physio. Want details on any of them?"* |
| 3 | **Priya** | *"Tell me more about bed 3."* |
| 4 | **Ward** | *"Bed 3, Room 3. Oxygen outlet not functioning — maintenance ticket TK-003 is in progress since 7 AM. Patient is on nasal cannula from a portable O2 cylinder. Cylinder OX-01 is at bed 4 as backup. Want me to check ETA with maintenance?"* |
| 5 | **Priya** | *"Yes, and also reserve a backup cylinder."* |
| 6 | **Ward** | [THINKING] *"Maintenance hasn't updated ETA yet — I've flagged TK-003 for an update. O2 Cylinder 2 is available in Store 1. Reserved for you for 2 hours. Anything else?"* |

#### Scenario N-3: Urgent Escalation with Context

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Priya** | *"Hey Ward, bed 12 patient is complaining of chest pain."* |
| 2 | **Ward** | *"Noted. Bed 12's BP has been trending high — 160/95 this morning. Scheduled for CT angiogram today. This could be significant. Want me to page Dr. Vikram Patel and log a clinical alert?"* |
| 3 | **Priya** | *"Yes, page the doctor immediately."* |
| 4 | **Ward** | [SUCCESS] *"Dr. Vikram paged. Alert logged on bed 12: 'chest pain reported, BP elevated, CT angio pending.' The alert is visible on the manager dashboard too. Keep monitoring — I'll announce when Dr. Vikram acknowledges."* |

#### Scenario N-4: Supply Request with Auto-Priority

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Priya** | *"Hey Ward, Station A is almost out of IV catheters."* |
| 2 | **Ward** | *"There's already an open supplies ticket for Station A — TK-004, normal priority. Do you want me to escalate it to high priority?"* |
| 3 | **Priya** | *"Yes, we'll run out within the hour."* |
| 4 | **Ward** | [SUCCESS] *"Done. TK-004 escalated to HIGH priority. SLA reduced to 22 minutes. Housekeeping notified. Anything else?"* |

#### Scenario N-5: Equipment Search + Cross-Zone

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Priya** | *"Hey Ward, I need an infusion pump."* |
| 2 | **Ward** | *"There's 1 available in your ward — Infusion Pump B in Store 1. Pump A is in use at Bed 3, Pump C at Bed 7. Pump D is in maintenance until tomorrow. Want me to reserve Pump B?"* |
| 3 | **Priya** | *"Reserve it for bed 11."* |
| 4 | **Ward** | [SUCCESS] *"Infusion Pump B reserved for bed 11, 1 hour hold. It's in Store 1. Anything else?"* |

#### Scenario N-6: End-of-Shift Status

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Priya** | *"Hey Ward, what's my task summary for today?"* |
| 2 | **Ward** | *"This shift you handled 3 tickets — 2 completed, 1 still open. You reserved 2 pieces of equipment. 1 patient alert was logged. Your load is 3 active tasks. Break taken: yes. Fatigue score: 0.45 — moderate. Want me to hand over your open tasks to the afternoon shift?"* |
| 3 | **Priya** | *"Yes, hand over to whoever is coming on."* |
| 4 | **Ward** | [THINKING] *"Afternoon shift for Zone 1 hasn't started yet. I'll queue the handover and notify the incoming nurse when they log in. Anything else before you go?"* |

---

### � DOCTOR Persona — Dr. Vikram Patel (D001)

> **Context:** Attending physician, Cardiology-A. Does morning rounds, writes orders, manages discharges, reviews labs. Walks between beds with a mobile workstation or uses the Pi at the nursing station.

#### Scenario D-1: Morning Rounds — Bed-by-Bed Summary

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Dr. Vikram** | *"Hey Ward, I'm starting rounds. Summarize bed 5."* |
| 2 | **Ward** | *"Bed 5, post-angioplasty day 1. Vitals improving — BP from 142 to 130 systolic over 8 hours. SpO2 98%. Morning meds administered — aspirin, clopidogrel, atorvastatin. Troponin I normal at 0.04. Fall risk moderate. Pending: repeat ECG at 4 PM, evening vitals at 6 PM. Reminder — verify in the patient chart."* |
| 3 | **Dr. Vikram** | *"Good. Continue current plan. Add a note — patient fit for mobilisation, encourage walking with assistance."* |
| 4 | **Ward** | [SUCCESS] *"Note added to bed 5: 'fit for mobilisation, encourage walking with assistance.' Nurse Priya will see this on her dashboard. Want me to move to the next bed?"* |
| 5 | **Dr. Vikram** | *"Yes, summarize bed 12."* |
| 6 | **Ward** | *"Bed 12. BP trending high — 160/95 this morning, down slightly to 155/92. SpO2 94%. Creatinine mildly elevated at 1.4, eGFR 52. Scheduled for CT angiogram today — NPO from 10 AM. Alert: BP trending high flagged by the system. Current meds: amlodipine, lisinopril, furosemide. Anything you'd like to order?"* |
| 7 | **Dr. Vikram** | *"Order a repeat creatinine before the CT. And add a note — hold furosemide until post-contrast hydration is complete."* |
| 8 | **Ward** | [SUCCESS] *"Repeat creatinine ordered for bed 12. Note added: 'hold furosemide until post-contrast hydration complete.' Lab and pharmacy notified. Shall I continue rounds?"* |

#### Scenario D-2: Discharge Order with Full Cascade

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Dr. Vikram** | *"Hey Ward, bed 5 is ready for discharge."* |
| 2 | **Ward** | *"Bed 5, post-angioplasty. Vitals stable, labs normal, mobilising well. I'll initiate the discharge cascade. This will: create a cleaning ticket, release the O2 cylinder and monitor, and notify housekeeping. Should I also generate a discharge summary for the patient?"* |
| 3 | **Dr. Vikram** | *"Yes, full discharge. Include medication list in the summary."* |
| 4 | **Ward** | [THINKING] *"Processing discharge for bed 5..."* |
| 5 | **Ward** | [SUCCESS] *"Done. 7 actions completed: discharge initiated, cleaning ticket TK-011 assigned to Lakshmi, O2 cylinder released, monitor released, discharge summary generated with medication list, nurse Priya notified, housekeeping notified. Bed 5 will be ready for the next admission within 30 minutes. Anything else?"* |

#### Scenario D-3: Urgent Clinical Decision Support

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Dr. Vikram** | *"Hey Ward, bed 12's nurse says the patient is complaining of chest pain. What do we know?"* |
| 2 | **Ward** | *"Bed 12 context: BP 155/92 — trending high since morning. Creatinine 1.4 — mild renal impairment. On amlodipine, lisinopril, furosemide. Scheduled for CT angiogram today. Last troponin was not ordered for this patient — only bed 5 had a troponin. This could be cardiac. Quick reminder — this is operational data only, clinical assessment is yours."* |
| 3 | **Dr. Vikram** | *"Order stat troponin and a 12-lead ECG for bed 12. Log an alert — possible acute coronary syndrome."* |
| 4 | **Ward** | [SUCCESS] *"Stat troponin and 12-lead ECG ordered for bed 12. Clinical alert logged: 'possible ACS, chest pain with elevated BP.' Nurse Anil notified — he's assigned to Zone 1. Lab will prioritise the stat order. Want me to hold the CT angiogram until the troponin results?"* |
| 5 | **Dr. Vikram** | *"Yes, hold the CT. I'll review when troponin is back."* |
| 6 | **Ward** | [SUCCESS] *"CT angiogram for bed 12 postponed. I'll notify you as soon as the troponin result is available. Stay close."* |

#### Scenario D-4: Quick Lab Review Across Beds

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Dr. Vikram** | *"Hey Ward, any abnormal labs today?"* |
| 2 | **Ward** | *"2 results to note. Bed 5: troponin I normal at 0.04 — reassuring post-angioplasty. Bed 12: creatinine 1.4 with eGFR 52 — mildly elevated, flagged for pre-contrast hydration. No other labs reported today. Want details on either?"* |
| 3 | **Dr. Vikram** | *"No, that's fine. Has the hydration for bed 12 been started?"* |
| 4 | **Ward** | *"Checking… The last medication event for bed 12 was this morning — amlodipine, lisinopril, furosemide at 6:30 AM. No IV hydration recorded yet. Want me to add a note to start normal saline for bed 12?"* |
| 5 | **Dr. Vikram** | *"Yes, add a note — start NS at 100ml per hour pre-contrast."* |
| 6 | **Ward** | [SUCCESS] *"Note added to bed 12: 'start NS at 100ml/hr pre-contrast.' Nurse and pharmacy notified."* |

#### Scenario D-5: Equipment Reservation for Procedure

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Dr. Vikram** | *"Hey Ward, I need a vitals monitor for bed 3 — the oxygen outlet is down and I want continuous monitoring while they're on portable O2."* |
| 2 | **Ward** | *"Vitals Monitor 2 is available in Store 2. Monitor 1 is at Bed 1, Monitor 3 is in maintenance. Want me to reserve Monitor 2 for Bed 3?"* |
| 3 | **Dr. Vikram** | *"Yes, reserve it. And check — how long until the oxygen outlet is fixed?"* |
| 4 | **Ward** | [SUCCESS] *"Monitor 2 reserved for Bed 3, 2-hour hold. Regarding the oxygen outlet — maintenance ticket TK-003 has been in progress since 7 AM. No ETA update from maintenance yet. That's 2 hours and counting. Want me to escalate it to the manager?"* |
| 5 | **Dr. Vikram** | *"Yes, escalate. This is a patient safety issue."* |
| 6 | **Ward** | [SUCCESS] *"TK-003 escalated to URGENT. Manager Ravi notified with reason: 'patient safety — prolonged O2 outlet outage.' I'll announce when maintenance provides an ETA."* |

#### Scenario D-6: End-of-Rounds Summary

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Dr. Vikram** | *"Hey Ward, give me my rounds summary."* |
| 2 | **Ward** | *"Rounds summary for Dr. Vikram Patel, Cardiology-A. Beds reviewed: 2 — Bed 5 and Bed 12. Notes added: 3. Orders placed: stat troponin, ECG, repeat creatinine. 1 discharge initiated — Bed 5. 1 clinical alert logged — Bed 12, possible ACS. 1 ticket escalated — TK-003, O2 outlet. Equipment reserved: Monitor 2 for Bed 3. CT angiogram for Bed 12 on hold pending troponin. Want me to send this summary to the nurses?"* |
| 3 | **Dr. Vikram** | *"Yes, send it. And remind me about the troponin result in 30 minutes."* |
| 4 | **Ward** | [SUCCESS] *"Rounds summary sent to Priya, Anil, and Meera. Reminder set for 30 minutes — I'll check on Bed 12's troponin and announce the result. Good rounds, doctor."* |

---

### �🧹 HOUSEKEEPING Persona — Lakshmi Devi (H001)

> **Context:** Housekeeping staff, Zone-1. Handles cleaning, transport assist, and supplies restocking. Moves constantly around the ward.

#### Scenario H-1: View My Assigned Tasks

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Lakshmi** | *"Hey Ward, what tasks do I have?"* |
| 2 | **Ward** | *"You have 2 active tasks. First: Bed 5 post-discharge deep clean — HIGH priority, 30-minute SLA, 15 minutes remaining. Second: Wheelchair transport from Bed 2 to Physio — HIGH priority, 20-minute SLA. Which one do you want to start?"* |
| 3 | **Lakshmi** | *"I'll do the transport first, it's quick."* |
| 4 | **Ward** | [SUCCESS] *"Got it. TK-006 marked as in-progress. Wheelchair 2 is already at Bed 2. Let me know when you're done."* |

#### Scenario H-2: Complete Task and Get Next

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Lakshmi** | *"Hey Ward, transport for bed 2 is done."* |
| 2 | **Ward** | [SUCCESS] *"TK-006 marked complete. Nice — 12 minutes, well within SLA. You still have the Bed 5 deep clean. 10 minutes left on SLA. Want me to start it?"* |
| 3 | **Lakshmi** | *"Yes, I'm heading there now."* |
| 4 | **Ward** | *"TK-001 marked in-progress. Bed 5, post-discharge deep clean. Supplies cart is at Station A. Good luck!"* |

#### Scenario H-3: Report an Issue While Cleaning

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Lakshmi** | *"Hey Ward, I'm at bed 5 and the bedside lamp is broken."* |
| 2 | **Ward** | *"I'll create a maintenance ticket for Bed 5 — broken bedside lamp. What priority? The patient is discharged so it's not urgent."* |
| 3 | **Lakshmi** | *"Normal is fine."* |
| 4 | **Ward** | [SUCCESS] *"Maintenance ticket created — normal priority, 2-hour SLA. Assigned to the maintenance team. Keep going with the clean. Anything else?"* |

#### Scenario H-4: SLA Warning Response

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Ward** | *(Ambient notification)* [NOTIFICATION earcon] *"Attention: TK-001 Bed 5 deep clean is approaching SLA — 5 minutes remaining."* |
| 2 | **Lakshmi** | *"Hey Ward, I need 10 more minutes for bed 5, the mattress needs replacement."* |
| 3 | **Ward** | *"I'll extend the SLA by 15 minutes and add a note: mattress replacement needed. Manager Ravi will be notified of the extension. Want me to also request a new mattress from stores?"* |
| 4 | **Lakshmi** | *"Yes, request one."* |
| 5 | **Ward** | [SUCCESS] *"SLA extended. Supply ticket created for a replacement mattress at Bed 5. You're covered. Focus on the clean."* |

#### Scenario H-5: Check Supplies Before Restocking

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Lakshmi** | *"Hey Ward, what supplies tickets are open?"* |
| 2 | **Ward** | *"2 open supply tickets. Station A: IV catheters, HIGH priority, 22 minutes left. Station B: PPE kits, HIGH priority, in progress — Fatima is on it. Want me to assign Station A to you?"* |
| 3 | **Lakshmi** | *"Yes, assign it to me."* |
| 4 | **Ward** | [SUCCESS] *"TK-004 assigned to you. IV catheters for Station A. 20 minutes remaining on SLA. Station A is on your way from Bed 5."* |

#### Scenario H-6: Ask About Coverage

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Lakshmi** | *"Hey Ward, is anyone covering Zone 2 this morning?"* |
| 2 | **Ward** | *"Fatima is on afternoon shift — starts at 2 PM. Zone 2 has no housekeeping coverage until then. There's 1 open ticket in Zone 2: TK-007, urgent spill in Washroom 2. Want me to assign it to you since you're the closest?"* |
| 3 | **Lakshmi** | *"How far is it from where I am?"* |
| 4 | **Ward** | *"Washroom 2 is in Zone 2, about 2 minutes from Bed 5. The spill has 8 minutes left on SLA. You'd make it with time to spare."* |
| 5 | **Lakshmi** | *"Okay, assign it."* |
| 6 | **Ward** | [SUCCESS] *"Done. TK-007 assigned to you. Urgent — spill in Washroom 2. 7 minutes on SLA. Be careful."* |

---

### 📊 MANAGER Persona — Ravi Menon (M001)

> **Context:** Ward manager, Cardiology-A. Oversees all staff, handles escalations, manages resources. Often in meetings.

#### Scenario M-1: Morning Ward Briefing

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Ravi** | *"Hey Ward, give me the morning briefing."* |
| 2 | **Ward** | *"Morning briefing for Cardiology-A. 8 staff on duty: 1 doctor, 3 nurses, 2 housekeeping, 1 manager, plus leadership. 10 tickets today — 4 open, 2 in progress, 4 completed. SLA compliance: 80%. 1 SLA at risk: TK-007, spill cleanup. Fatigue: Zone 1 is HIGH at 0.78. 2 maintenance items pending. Any area you want to dive into?"* |
| 3 | **Ravi** | *"What's the SLA risk?"* |
| 4 | **Ward** | *"TK-007 — urgent spill in Washroom 2, created 9:20 AM, 15-minute SLA. Currently unassigned. Lakshmi is closest but already on a task. Want me to assign it to her or escalate?"* |
| 5 | **Ravi** | *"Assign it to Lakshmi, she can multi-task."* |
| 6 | **Ward** | [SUCCESS] *"Done. Lakshmi notified. I'll monitor the SLA and alert you if it's breached."* |

#### Scenario M-2: Staff Wellbeing Check

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Ravi** | *"Hey Ward, has Anil taken a break today?"* |
| 2 | **Ward** | *"No. Anil has been on duty since 6 AM — that's 3 hours 15 minutes with no break. He has 5 active tasks, the highest load in the ward. His fatigue score is 0.71 — HIGH. He's required to take a 15-minute break per hospital policy."* |
| 3 | **Ravi** | *"Send him on break and redistribute his urgent tasks."* |
| 4 | **Ward** | [THINKING] *"Anil has 2 urgent tasks. I can move TK-002 (transport, Bed 12) to Lakshmi, and TK-007 is already reassigned. His 3 normal tasks can wait 15 minutes. Want me to notify Anil to take his break and move the urgent tasks?"* |
| 5 | **Ravi** | *"Yes, do it."* |
| 6 | **Ward** | [SUCCESS] *"Done. Anil notified — break starts now. 2 urgent tasks redistributed. His load is now 3 normal-priority tasks for when he returns. Zone-1 fatigue will drop to MODERATE."* |

#### Scenario M-3: SLA Breach Investigation

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Ward** | *(Push notification)* [NOTIFICATION] *"SLA BREACHED: TK-007, spill cleanup in Washroom 2. 2 minutes overdue."* |
| 2 | **Ravi** | *"Hey Ward, what happened with TK-007?"* |
| 3 | **Ward** | *"TK-007 was created at 9:20 AM with a 15-minute SLA. It was unassigned for the first 10 minutes. Lakshmi was assigned at 9:30 AM but is currently at Bed 5 finishing a deep clean. Estimated arrival: 3 more minutes. Do you want to escalate or wait?"* |
| 4 | **Ravi** | *"Log the breach and note the reason. No escalation needed."* |
| 5 | **Ward** | [SUCCESS] *"Breach logged. Reason noted: delayed due to resource conflict with concurrent high-priority task. Audit trail updated."* |

#### Scenario M-4: Equipment Utilization Overview

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Ravi** | *"Hey Ward, how's our equipment looking?"* |
| 2 | **Ward** | *"Cardiology-A equipment summary: 4 wheelchairs — 2 available, 1 in use, 1 reserved. 4 infusion pumps — 1 available, 2 in use, 1 in maintenance. 3 monitors — 2 in use, 1 in maintenance. 3 O2 cylinders — 2 in use, 1 available. 1 workstation available. Any concerns?"* |
| 3 | **Ravi** | *"When is that infusion pump coming back from maintenance?"* |
| 4 | **Ward** | *"Infusion Pump D, IP-04, has been in maintenance since today. Expected return is tomorrow at 8 AM. If you need a pump urgently, I can check other wards."* |
| 5 | **Ravi** | *"Check other wards."* |
| 6 | **Ward** | [THINKING] *"Orthopedics-B has 2 available infusion pumps. General-C has 1. Want me to request a cross-ward transfer?"* |

#### Scenario M-5: Approve/Reject Escalation

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Ward** | *(Notification)* [NOTIFICATION] *"Nurse Meera is requesting SLA extension for TK-004 — supplies restocking at Station A."* |
| 2 | **Ravi** | *"Hey Ward, why does Meera need an extension?"* |
| 3 | **Ward** | *"TK-004 was created at 9 AM with a 60-minute SLA. It was escalated to HIGH 15 minutes ago. The vendor delivery for IV catheters is delayed — expected in 30 minutes. Meera notes the supplies can't be restocked until delivery arrives."* |
| 4 | **Ravi** | *"Approve the extension. Add 45 minutes."* |
| 5 | **Ward** | [SUCCESS] *"SLA extended by 45 minutes. Meera and the team notified. I'll alert you when the delivery arrives."* |

#### Scenario M-6: End-of-Day Ward Report

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Ravi** | *"Hey Ward, end of day report."* |
| 2 | **Ward** | *"Cardiology-A, February 14 summary. Tickets: 10 created, 6 completed, 2 in progress, 2 open. SLA compliance: 78% — 1 breach (TK-007, staffing conflict). Average resolution: 24 minutes. Staff: 8 on duty across 2 shifts. Fatigue peak: Zone 1 at 0.78, resolved via redistribution. Equipment: 1 infusion pump in maintenance, all others operational. Patient events: 15 logged, 1 clinical alert on Bed 12. Want me to send this to leadership?"* |
| 3 | **Ravi** | *"Yes, send to Dr. Anita."* |
| 4 | **Ward** | [SUCCESS] *"Report sent to Dr. Anita Sharma. It'll appear on her leadership dashboard. Good shift, Ravi."* |

---

### 👔 LEADERSHIP (CNO) Persona — Dr. Anita Sharma (L001)

> **Context:** Chief Nursing Officer. Oversees all wards. Cares about KPIs, compliance, strategic staffing. Rarely on the ward floor.

#### Scenario L-1: Multi-Ward Fatigue Comparison

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Dr. Anita** | *"Hey Ward, which ward has the worst fatigue right now?"* |
| 2 | **Ward** | *"General-C has the highest average fatigue at 0.74 — HIGH. Cardiology-A is at 0.58 — MODERATE, down from 0.78 after redistribution earlier today. Orthopedics-B is at 0.41 — NORMAL. Want details on General-C?"* |
| 3 | **Dr. Anita** | *"Why is General-C so high?"* |
| 4 | **Ward** | *"General-C has 22 open tickets with only 4 nurses on shift. Break compliance is 30% — 2 of 4 nurses haven't taken breaks. Patient-staff ratio is 8:1 versus the 5:1 target. It's been trending HIGH for the last 3 shifts."* |
| 5 | **Dr. Anita** | *"Send a staffing advisory to the General-C manager."* |
| 6 | **Ward** | [SUCCESS] *"Advisory sent. Recommending 2 additional nurses for the next shift. The General-C manager will see it on their dashboard."* |

#### Scenario L-2: Weekly KPI Deep-Dive

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Dr. Anita** | *"Hey Ward, how did SLA compliance trend this week?"* |
| 2 | **Ward** | *"Hospital-wide SLA compliance this week: Monday 88%, Tuesday 84%, Wednesday 79%, Thursday 82%, Friday 78%. Downward trend of 10 points. Biggest drop was Wednesday — 3 breaches in General-C during a surge admission. Cardiology-A held steady at 80-85%. Want a breakdown by ward or by ticket category?"* |
| 3 | **Dr. Anita** | *"By ticket category."* |
| 4 | **Ward** | *"Cleaning: 90% SLA compliance — strong. Transport: 72% — frequent delays due to staff availability. Maintenance: 65% — external vendor dependency. Supplies: 85% — stable. Transport is your biggest opportunity. Want recommendations?"* |
| 5 | **Dr. Anita** | *"Yes."* |
| 6 | **Ward** | *"Recommendation: Transport tickets are primarily delayed in morning shifts when housekeeping handles both cleaning and transport. Consider a dedicated transport window from 8 to 10 AM, or add 1 float housekeeping staff during peak hours. This could improve transport SLA to approximately 85%. Want me to model the staffing change?"* |

#### Scenario L-3: Compliance and Audit Review

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Dr. Anita** | *"Hey Ward, any compliance issues this week?"* |
| 2 | **Ward** | *"3 items flagged. First: break compliance dropped to 60% hospital-wide — NABH requires 80%. Second: 2 maintenance tickets exceeded 24-hour resolution — both vendor-dependent. Third: 1 RBAC denial logged — a nurse attempted task redistribution. No unauthorized access occurred. Want details on any of these?"* |
| 3 | **Dr. Anita** | *"Tell me about the break compliance."* |
| 4 | **Ward** | *"Break compliance by ward: Cardiology-A 75%, Orthopedics-B 80%, General-C 30%. General-C is the outlier — high workload, short-staffed. Today alone, 2 of 4 nurses on morning shift skipped breaks. The fatigue agent flagged this at 9 AM but the manager didn't act for 2 hours."* |
| 5 | **Dr. Anita** | *"Set an automatic escalation — if a manager doesn't act on fatigue alerts within 30 minutes, escalate to me."* |
| 6 | **Ward** | [SUCCESS] *"Escalation rule created. Fatigue alerts unacknowledged for 30 minutes will now notify you directly. Applied hospital-wide. Anything else?"* |

#### Scenario L-4: Board Metrics Snapshot

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Dr. Anita** | *"Hey Ward, I have a board meeting in 10 minutes. Give me the headlines."* |
| 2 | **Ward** | *"Hospital operational headlines. Bed utilization: 87% across 3 wards. Average ticket resolution: 24 minutes, down from 32 last week. SLA compliance: 82% — target is 90%. Staff fatigue: 1 ward in HIGH zone. Equipment availability: 91%. Top risk: transport delays pulling overall SLA down. Top win: discharge cascade automation saved an estimated 45 minutes per discharge. Want me to generate a one-page summary for the board?"* |
| 3 | **Dr. Anita** | *"Yes, generate it and highlight the discharge cascade ROI."* |
| 4 | **Ward** | [SUCCESS] *"Summary generated and sent to your dashboard. The discharge cascade section estimates 45 minutes saved per discharge, 6 discharges this week — that's 4.5 hours of nurse time recovered. Formatted for board presentation."* |

#### Scenario L-5: Strategic Staffing Query

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Dr. Anita** | *"Hey Ward, if I add 2 nurses to General-C next week, what's the projected impact?"* |
| 2 | **Ward** | *"Based on this week's data: patient-staff ratio would drop from 8:1 to 5.3:1 — within target. Fatigue score would likely drop from 0.74 to approximately 0.48 — NORMAL range. SLA compliance for General-C could improve from 68% to approximately 82%. Break compliance should rise to 75% or above. Want me to also model the cost impact?"* |
| 3 | **Dr. Anita** | *"Good enough. Flag this recommendation for the next staffing review."* |
| 4 | **Ward** | [SUCCESS] *"Recommendation flagged: 'Add 2 nurses to General-C, projected fatigue reduction 35%, SLA improvement 14 points.' Tagged for the next staffing review on Monday. Anything else?"* |

#### Scenario L-6: Incident Investigation

| Turn | Speaker | Utterance |
|------|---------|-----------|
| 1 | **Dr. Anita** | *"Hey Ward, pull the audit trail for TK-007 — the SLA breach today."* |
| 2 | **Ward** | *"TK-007 audit trail: Created 9:20 AM by Nurse Meera — urgent spill in Washroom 2. Unassigned for 10 minutes — no housekeeping available in Zone 2. Assigned to Lakshmi at 9:30 AM — she was on a concurrent task at Bed 5. SLA breached at 9:35 AM — 2 minutes over. Lakshmi arrived at 9:38 AM, completed at 9:45 AM. Manager Dr. Vikram logged the breach reason: resource conflict. Root cause: no housekeeping coverage in Zone 2 during morning shift."* |
| 3 | **Dr. Anita** | *"This is a staffing gap. Can we prevent this in the future?"* |
| 4 | **Ward** | *"Recommendation: Either overlap Fatima's shift start by 1 hour — from 1 PM to noon — or assign Lakshmi to float between zones. The system can also auto-flag coverage gaps at shift start. Want me to enable the coverage gap alert?"* |
| 5 | **Dr. Anita** | *"Enable it."* |
| 6 | **Ward** | [SUCCESS] *"Coverage gap alerts enabled. At every shift start, I'll check for zones without assigned staff and notify the ward manager. Applied to all wards."* |

---

## Closing (30 seconds)

### Key Messages for Judges

1. **"This is a physical ward device"** — point to Pi
2. **"One command → 7 automated actions → 3 seconds"** — discharge cascade
3. **"AI runs locally — zero cloud cost, zero data leakage"** — Ollama + Qwen2.5
4. **"Conversational, not transactional"** — multi-turn dialogue with memory
5. **"Fatigue monitoring is first-of-its-kind"** — nobody else does this
6. **"Doctor to CNO — same platform, role-appropriate intelligence"**
7. **"Agents coordinate through events — real architecture, not scripts"**
8. **"Every action is auditable"** — safety by design
9. **"No forms filled. No apps opened. No buttons tapped. Just voice."**
10. **"Audio earcons give feedback without looking — chimes, ticks, arpeggios. Eyes stay on patients."**

---

## Emergency Recovery

| Problem | Fix |
|---------|-----|
| Pi not responding | Check WiFi. Restart `python main.py` on server. Restart Pi client. |
| Voice not working | Switch to mobile text input — all flows work identically |
| Ollama slow | Pre-warm: `ollama run qwen2.5:7b "hello"`. Or set `DEMO_MODE=true` |
| Wake word not detecting | Speak closer to mic (within 1 meter). Or switch to mobile voice input as backup |
| Database corrupt | `del wardvoice.db` then `python seed.py` |
| Mobile app crash | Close and re-open via Expo Go |
| Backend down | `python main.py` — starts in < 3 seconds |
| Login creds | D001/5678 (doctor), N001/1234 (nurse), M001/4321 (manager), L001/9999 (leadership) |

---

*Last Updated: February 14, 2026 · v5.0 · 5 personas · 30+ extended scenarios · Value-ordered · Raspberry Pi hero · Ollama + Qwen2.5*
