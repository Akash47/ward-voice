# Agent Specifications

## Agent Architecture Overview

All specialist agents implement the same `BaseAgent` interface. The orchestrator (powered by **Ollama + Qwen2.5** running locally) treats them as interchangeable tools — it never knows what's behind an agent (SQLite today, ServiceNow tomorrow).

> **Hands-Free Principle:** Every agent response MUST include a `ttsText` field — a natural-language spoken version of the result. On the Pi, this is the primary output. Data cards are secondary (mobile only).

---

## Base Agent Interface

```python
class BaseAgent(ABC):
    name: str                          # "TicketAgent", "AssetAgent", etc.
    handles_intents: list[str]         # Intents this agent can process
    
    async def execute(request: AgentRequest) -> AgentResponse
    def get_tools() -> list[Tool]      # LangChain Tool objects
    def emits_events() -> list[str]    # Event types this agent can emit
    def format_tts(data: dict) -> str  # Generate spoken response text
```

### Contract Rules
1. **Never throw** — always return an `AgentResponse` (even on error)
2. **Own your domain** — don't call other agents directly
3. **Log your timing** — include `processingMs` in response
4. **Include explain** — what you did and why, for audit/transparency
5. **Emit events** — after successful state changes, emit events to the Event Bus for chaining
6. **Always include ttsText** — natural spoken text suitable for TTS playback (no JSON, no bullet points, conversational tone)
7. **Include followUp** — proactive suggestion for the next likely action (nullable)

---

## 🎫 Ticket Agent

**Domain:** Operational tickets — cleaning, transport, maintenance, supplies.

### Tools

| Tool | Description | Params | Returns |
|------|-------------|--------|---------|
| `create_ticket` | Create a new operational ticket | `category`, `location`, `priority`, `notes` | Ticket object with ID, SLA, assignee |
| `get_ticket_status` | Get status of existing ticket | `ticketId` | Ticket detail with SLA remaining |
| `update_ticket` | Change ticket status | `ticketId`, `newStatus` | Updated ticket |
| `list_tickets` | List tickets with filters | `ward`, `status`, `category` | Ticket list |

### SLA Rules

| Category | Default SLA | Priority Multiplier | Escalation At |
|----------|------------|--------------------:|--------------|
| CLEANING | 30 min | LOW: ×2, HIGH: ×0.5, URGENT: ×0.25 | 80% of SLA |
| TRANSPORT | 15 min | LOW: ×2, HIGH: ×0.5, URGENT: ×0.25 | 80% of SLA |
| MAINTENANCE | 60 min | LOW: ×2, HIGH: ×0.5, URGENT: ×0.25 | 80% of SLA |
| SUPPLIES | 120 min | LOW: ×2, HIGH: ×0.5, URGENT: ×0.25 | 80% of SLA |

### Auto-Assignment
- CLEANING → next available HOUSEKEEPING staff in ward
- TRANSPORT → next available HOUSEKEEPING staff in ward
- MAINTENANCE → "Maintenance_Team" (static)
- SUPPLIES → "Unassigned" (manual)

### Events Emitted

| Event | When | Subscribers |
|-------|------|-------------|
| `TICKET_CREATED` | After successful create | Notification Service, Summary Agent (KPI update) |
| `TICKET_COMPLETED` | After status → COMPLETED | Asset Agent (release related), Fatigue Agent (recalc), Summary Agent |
| `TICKET_ESCALATED` | After SLA breach | Notification Service (alert manager + leadership) |
| `TICKET_REASSIGNED` | After redistribution | Notification Service (notify old + new assignee) |

### Example Request/Response

**Input:** `create_ticket(category="CLEANING", location="Bed5", priority="NORMAL", notes="post discharge")`

**Output:**
```json
{
  "status": "SUCCESS",
  "type": "TICKET",
  "data": {
    "ticketId": "TKT-124",
    "category": "CLEANING",
    "location": "Bed5",
    "priority": "NORMAL",
    "slaMinutes": 30,
    "assignedTo": "hk_priya",
    "createdAt": "2026-02-14T10:30:02Z"
  },
  "explain": "Created cleaning ticket. Assigned to HK Priya (least loaded in WardA, 2 active tasks).",
  "ttsText": "Done. Cleaning ticket created for bed 5, assigned to Priya — she has the lowest load right now. SLA is 30 minutes. Priya has been notified.",
  "followUp": "Want me to check if any equipment needs releasing from bed 5?"
}
```

### Voice Response Patterns

How the Ticket Agent's responses sound when spoken through the Pi:

| Scenario | Spoken Response (ttsText) |
|----------|--------------------------|
| Ticket created | "Done. {category} ticket created for {location}, assigned to {name}. SLA is {sla} minutes. {name} has been notified." |
| Ticket created (urgent) | "URGENT {category} ticket created for {location}. Assigned to {name} — SLA is {sla} minutes. I've flagged it as high priority." |
| Confirmation prompt | "I'll create a {priority} {category} ticket for {location} and assign it to {name} — she has {load} active tasks. Say yes to confirm, or tell me what to change." |
| Ticket status | "Ticket {id} for {location} — currently {status}. {assignee} is handling it. {sla_remaining} minutes left on SLA." |
| Ticket list | "You have {count} open tickets. The most urgent is {category} at {location} with {sla_remaining} minutes remaining. Want details on any of them?" |
| No tickets | "No open tickets in your ward right now. All clear." |

---

## 🔧 Asset Agent

**Domain:** Medical equipment — search, availability, reservation.

### Tools

| Tool | Description | Params | Returns |
|------|-------------|--------|---------|
| `find_equipment` | Search available equipment | `type`, `ward` | List of matching assets |
| `reserve_equipment` | Soft-lock an asset | `assetId`, `durationMinutes` | Reservation detail |
| `release_equipment` | Release reservation | `assetId` | Confirmation |
| `check_availability` | Count available by type/ward | `type`, `ward` | Count + locations |

### Reservation Rules
- Default duration: 30 minutes
- Max duration: 120 minutes
- Auto-release on expiry (checked on next query)
- Cannot reserve if status ≠ AVAILABLE
- If nothing available in target ward, suggest nearest ward with availability

### Conflict Handling
```
Request: reserve(WC-02)
WC-02.status = IN_USE, reserved_by = nurse_ravi

Response: {
  "status": "FAILED",
  "errorCode": "ASSET_UNAVAILABLE",
  "message": "WC-02 is currently in use by Nurse Ravi.",
  "suggestion": "WC-01 is available in Room 101 (same ward).",
  "ttsText": "Wheelchair 2 is in use by Nurse Ravi. But Wheelchair 1 is available in Room 101, same ward. Want me to reserve that one instead?"
}
```

### Voice Response Patterns

| Scenario | Spoken Response (ttsText) |
|----------|--------------------------|
| Equipment found | "Found {count} available {type}. {name} in {location}. Want me to reserve one?" |
| Equipment found (multiple) | "Found {count} {type}. {name1} in {location1}, {name2} in {location2}. Which one?" |
| Equipment reserved | "{name} reserved for you until {time}. It's in {location}." |
| Equipment released | "{name} released. It's back in the available pool." |
| None available (same ward) | "No {type} available in your ward right now. Nearest one is in {other_ward}. Want me to reserve it?" |
| Conflict | "{name} is in use by {user}. {alternative} is available in {location}. Want that one instead?" |
| Reservation confirmation | "Reserve {name} in {location} for {duration} minutes? Say yes or no." |

### Events Emitted

| Event | When | Subscribers |
|-------|------|-------------|
| `ASSET_RESERVED` | After successful reservation | Notification Service, Summary Agent (utilization update) |
| `ASSET_RELEASED` | After release or expiry | Summary Agent (utilization update) |
| `RESOURCE_THRESHOLD` | When availability < 20% for a type | Notification Service (alert manager + leadership) |

---

## 👥 Shift Agent

**Domain:** Staff roster queries, task assignment suggestions.

### Tools

| Tool | Description | Params | Returns |
|------|-------------|--------|---------|
| `get_roster` | Current shift roster | `ward`, `zone`, `timeRange` | Staff list with details |
| `suggest_assignment` | Recommend least-loaded staff | `ward`, `zone`, `taskType` | Suggested staff + reason |
| `get_coverage_gaps` | Find uncovered periods | `ward`, `timeRange` | Gap list |

### Assignment Algorithm
1. Filter staff: active shift in target ward/zone
2. Count each staff member's open tickets (current load)
3. Sort by load ascending
4. Return least-loaded staff with explanation

### Example
**Input:** `suggest_assignment(ward="WardA", zone="ZoneB", taskType="wound_dressing")`

**Output:**
```json
{
  "suggestedStaff": "nurse_ravi",
  "currentLoad": 2,
  "reason": "Least loaded NURSE in ZoneB (2 active tasks vs 5 for Nurse Sarah in ZoneA)",
  "requiresConfirmation": true,
  "ttsText": "I'd suggest Nurse Ravi — he has the lowest load in Zone B with just 2 active tasks. Want me to assign him?"
}
```

### Voice Response Patterns

| Scenario | Spoken Response (ttsText) |
|----------|--------------------------|
| Roster query | "{shift} shift in {ward}: {count} doctors — {names}. {count} nurses — {names}. {count} housekeeping — {names}. {busiest} has the highest load at {load} tasks." |
| Assignment suggestion | "I'd suggest {name} — {pronoun} has the lowest load in {zone} with {load} active tasks. Want me to assign?" |
| Coverage gap found | "There's a gap in {zone} from {start} to {end} — no {role} on duty. Want me to flag this for the manager?" |
| No gaps | "Full coverage across all zones for the current shift. No gaps." |

---

## ⚠️ Fatigue Agent

**Domain:** Workload analysis, fatigue scoring, redistribution suggestions.

### Tools

| Tool | Description | Params | Returns |
|------|-------------|--------|---------|
| `check_fatigue` | Compute fatigue scores | `ward`, `zone` (optional) | Scores per staff/zone |
| `suggest_redistribution` | Recommend task moves | `ward` | From/to zones + count |

### Fatigue Formula

$$\text{Score} = 0.35 \cdot \frac{\text{tasks}_{4h}}{10} + 0.25 \cdot \frac{\text{overtime}}{8} + 0.20 \cdot (1 - \text{break\_ratio}) + 0.20 \cdot \frac{\text{pt\_ratio}}{8}$$

Capped at 1.0. Levels: LOW (< 0.3), MODERATE (0.3-0.6), HIGH (0.6-0.8), CRITICAL (≥ 0.8).

### Redistribution Logic
- Compare zone scores
- If any zone is HIGH/CRITICAL and another is LOW → suggest moving `(overloaded_tasks - underloaded_tasks) / 2` tasks
- Suggestions are non-clinical (move cleaning/transport tasks, not patient care)

### Voice Response Patterns

| Scenario | Spoken Response (ttsText) |
|----------|--------------------------|
| Fatigue report (normal) | "Fatigue levels for {ward}: Zone 1 is {level1} at {score1}, Zone 2 is {level2} at {score2}. All within normal range." |
| Fatigue report (high) | "Zone {zone} fatigue is {level} at {score}. {name} has {tasks} tasks in 4 hours with no break. {name2} has {tasks2} tasks with no break. Want me to suggest redistribution?" |
| Redistribution suggestion | "I can move {count} tasks from Zone {from} to Zone {to} — {to_name} has capacity. That would bring Zone {from} down from {old_level} to {new_level}. Say yes to confirm." |
| Redistribution done | "Done. {count} tasks redistributed. Zone {from} fatigue is now {new_score} — {new_level}. Staff have been notified." |
| Fatigue critical alert | "Warning: Zone {zone} fatigue is now CRITICAL at {score}. Immediate redistribution recommended." |

### Events Emitted

| Event | When | Subscribers |
|-------|------|-------------|
| `FATIGUE_CRITICAL` | When any zone score ≥ 0.8 | Notification Service (alert manager + leadership), Shift Agent |
| `FATIGUE_RECOMPUTED` | After periodic recalculation | Summary Agent (KPI update) |

---

## 📋 Summary Agent (Patient + Resource — MCP-Integrated)

**Domain:** Operational bed summaries, shift handover briefs, resource utilization reports, ward KPIs, cross-ward comparisons, and patient flow analytics.

> **Note:** This agent leverages the **existing MCP server** (already built) for external tool access and data enrichment.

### Tools

| Tool | Description | Params | Returns | Audience |
|------|-------------|--------|---------|----------|
| `get_bed_summary` | Summarize one bed | `bedId`, `hours` | Structured summary card | Nurse, Manager |
| `get_handover_brief` | Multi-bed ward summary | `ward`, `shift` | Brief for all beds | Nurse, Manager |
| `get_resource_utilization` | Equipment + ticket + bed metrics | `ward`, `timeRange` | Utilization report | Manager, Leadership |
| `get_ward_kpis` | Ward-level KPI dashboard | `ward`, `timeRange` | KPIs with trends | Manager, Leadership |
| `get_cross_ward_comparison` | Compare all wards | `timeRange` | Side-by-side rankings | Leadership only |
| `get_patient_flow` | Admissions/discharges/transfers | `ward`, `timeRange` | Flow summary | Manager, Leadership |

### Patient Summary Pipeline
1. Query `patient_context` table for bed in time range
2. Group by event_type (VITALS, NOTE, LAB, TASK, ALERT, MEDICATION)
3. Pass to Qwen2.5 (via Ollama) with prompt: "Summarize for nurse handover. Be concise."
4. Return structured sections + raw events + disclaimer

### Resource Summarization Pipeline
1. Query `assets` table → compute utilization % by type
2. Query `tickets` table → compute throughput, SLA compliance, avg resolution
3. Query `patient_context` → compute bed turnover (discharges/admissions per time)
4. Query `shifts` → compute staff utilization
5. (Optional) Call MCP server for enriched context
6. Aggregate into structured report

### MCP Integration

The Summary Agent uses the **existing MCP server** as a tool provider:

```python
class SummaryAgent(BaseAgent):
    name = "SummaryAgent"
    handles_intents = [
        "GET_PATIENT_SUMMARY", "GET_HANDOVER",
        "GET_RESOURCE_UTIL", "GET_WARD_KPIS", 
        "GET_CROSS_WARD", "GET_PATIENT_FLOW"
    ]
    
    def __init__(self, mcp_session):
        self.mcp = mcp_session  # MCP client session (already connected)
    
    async def resource_utilization(self, ward: str, time_range: str) -> dict:
        # Local DB queries
        equipment = self._compute_equipment_utilization(ward)
        tickets = self._compute_ticket_throughput(ward, time_range)
        beds = self._compute_bed_turnover(ward, time_range)
        
        # Enrich via MCP server tools (already built)
        mcp_context = await self.mcp.call_tool(
            "get_ward_metrics", {"ward": ward, "range": time_range}
        )
        
        return {
            "type": "RESOURCE_UTILIZATION",
            "equipment": equipment,
            "tickets": tickets,
            "beds": beds,
            "enriched": mcp_context
        }
```

### Example: Resource Utilization Report

**Input:** `get_resource_utilization(ward="Cardiology-A", timeRange="24h")`

**Output:**
```json
{
  "status": "SUCCESS",
  "type": "RESOURCE_UTILIZATION",
  "data": {
    "ward": "Cardiology-A",
    "timeRange": "Last 24 hours",
    "equipment": {
      "totalAssets": 15,
      "available": 5,
      "inUse": 7,
      "reserved": 1,
      "maintenance": 2,
      "utilizationRate": 0.67,
      "byType": [
        { "type": "WHEELCHAIR", "total": 4, "available": 2, "utilization": 0.50 },
        { "type": "INFUSION_PUMP", "total": 4, "available": 1, "utilization": 0.75 },
        { "type": "MONITOR", "total": 3, "available": 1, "utilization": 0.67 }
      ]
    },
    "tickets": {
      "created": 10,
      "completed": 2,
      "slaComplianceRate": 0.80,
      "avgResolutionMinutes": 22,
      "byCategory": [
        { "category": "CLEANING", "count": 4, "avgMin": 25 },
        { "category": "TRANSPORT", "count": 3, "avgMin": 18 }
      ]
    },
    "bedTurnover": {
      "discharges": 3,
      "admissions": 2,
      "avgTurnoverMinutes": 42,
      "bedsAvailable": 4,
      "bedsOccupied": 8
    }
  },
  "explain": "Equipment utilization at 67%. Infusion pumps highest demand (75%). SLA compliance 80% — 2 breaches in transport."
}
```

### Example: Ward KPIs (Leadership View)

**Input:** `get_ward_kpis(ward="Cardiology-A", timeRange="7d")`

**Output:**
```json
{
  "status": "SUCCESS",
  "type": "WARD_KPIS",
  "data": {
    "ward": "Cardiology-A",
    "timeRange": "This week",
    "kpis": {
      "slaCompliance": { "value": 0.82, "trend": "improving", "delta": "+0.05" },
      "avgTicketResolution": { "value": "22 min", "trend": "stable" },
      "equipmentUtilization": { "value": 0.67, "trend": "stable" },
      "staffFatigueAvg": { "value": 0.45, "level": "MODERATE", "trend": "worsening", "delta": "+0.08" },
      "breakCompliance": { "value": 0.60, "trend": "worsening", "delta": "-0.10" },
      "patientFlowRate": { "value": "3.2 patients/day", "trend": "stable" }
    },
    "alerts": [
      "⚠️ Break compliance dropped 10% — staff wellness risk",
      "⚠️ Zone-1 fatigue trending HIGH for 3 consecutive shifts"
    ]
  },
  "explain": "SLA improving but fatigue worsening. Break compliance needs attention."
}
```

### Example: Cross-Ward Comparison (Leadership Only)

**Input:** `get_cross_ward_comparison(timeRange="30d")`

**Output:**
```json
{
  "status": "SUCCESS",
  "type": "CROSS_WARD_COMPARISON",
  "data": {
    "wards": [
      { "ward": "Cardiology-A", "sla": 0.82, "fatigue": 0.45, "equipUtil": 0.67, "ticketVol": 142 },
      { "ward": "Orthopedics-B", "sla": 0.91, "fatigue": 0.32, "equipUtil": 0.58, "ticketVol": 98 },
      { "ward": "General-C", "sla": 0.75, "fatigue": 0.61, "equipUtil": 0.72, "ticketVol": 210 }
    ],
    "insights": "General-C has highest volume and fatigue — consider staffing adjustment.",
    "disclaimer": "⚠️ Operational metrics only — not clinical outcomes"
  },
  "explain": "3 wards compared. General-C is the bottleneck — high volume + high fatigue."
}
```

### Voice Response Patterns

| Scenario | Spoken Response (ttsText) |
|----------|--------------------------|
| Bed summary | "Bed {bed}, {condition} patient. Vitals {trend} — {detail}. {key_meds}. Next: {next_actions}. Quick reminder — this is operational data, verify in the patient chart." |
| Handover brief | "Handover for {ward}, {shift} shift. {bed_count} beds occupied. Key items: {highlights}. {alerts_count} alerts flagged." |
| Resource utilization | "Equipment utilization is {rate} percent. {highest_type} is most in demand at {highest_rate}. {ticket_count} open tickets, SLA compliance at {sla_rate} percent." |
| Ward KPIs | "This week for {ward}: SLA compliance {sla} percent, {sla_trend}. Average resolution {avg_min} minutes. Fatigue index {fatigue}, {fatigue_trend}. {alert_count} alerts — {top_alert}." |
| Cross-ward comparison | "{ward_count} wards compared. {best_ward} is performing best with {best_sla} SLA compliance. {worst_ward} needs attention — {worst_reason}." |
| Patient flow | "{discharges} discharges and {admissions} admissions today. Average turnover {turnover} minutes. {pending} pending discharges — {blockers}." |

### Events Emitted

| Event | When | Subscribers |
|-------|------|-------------|
| `DISCHARGE_INITIATED` | When discharge flow starts | Ticket Agent (auto-clean), Asset Agent (release), Fatigue Agent |
| `KPI_UPDATED` | After metrics recalculated | Notification Service (leadership digest) |
| `RESOURCE_THRESHOLD` | When equipment availability < 20% | Notification Service (alert) |
| `HANDOVER_READY` | When shift handover brief generated | Notification Service (notify incoming staff) |

### Safety Rules
- **Always** include: `"⚠️ Not medical advice — verify in EHR"`
- **Always** show data timestamps (how fresh the data is)
- **Always** cite source for each event (nurse station, lab system, etc.)
- **Never** interpret clinical data (just present it)
- **Resource reports** include: `"⚠️ Operational metrics only — not clinical outcomes"`

---

*Last Updated: February 14, 2026 · Version 5.0 · Ollama + Qwen2.5 · Hands-Free Voice Patterns · 5 Personas (DOCTOR, NURSE, HOUSEKEEPING, MANAGER, LEADERSHIP) · Event Chaining + MCP*
