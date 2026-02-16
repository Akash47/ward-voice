# Mock Data Examples

Seed data for the Ward Voice hackathon demo. All data lives in a single SQLite file (`wardvoice.db`).
Import these using the `seed_database()` function in `backend/seed.py`.

---

## 1. Staff

```json
[
  { "staff_id": "D001", "name": "Dr. Vikram Patel","role": "DOCTOR",       "ward": "Cardiology-A", "zone": null,     "pin_hash": "hashed_5678" },
  { "staff_id": "N001", "name": "Priya Sharma",   "role": "NURSE",        "ward": "Cardiology-A", "zone": "Zone-1", "pin_hash": "hashed_1234" },
  { "staff_id": "N002", "name": "Anil Kumar",     "role": "NURSE",        "ward": "Cardiology-A", "zone": "Zone-1", "pin_hash": "hashed_1234" },
  { "staff_id": "N003", "name": "Meera Reddy",    "role": "NURSE",        "ward": "Cardiology-A", "zone": "Zone-2", "pin_hash": "hashed_1234" },
  { "staff_id": "H001", "name": "Lakshmi Devi",   "role": "HOUSEKEEPING", "ward": "Cardiology-A", "zone": "Zone-1", "pin_hash": "hashed_1234" },
  { "staff_id": "H002", "name": "Fatima Begum",   "role": "HOUSEKEEPING", "ward": "Cardiology-A", "zone": "Zone-2", "pin_hash": "hashed_1234" },
  { "staff_id": "M001", "name": "Ravi Menon",     "role": "MANAGER",      "ward": "Cardiology-A", "zone": null,     "pin_hash": "hashed_4321" },
  { "staff_id": "L001", "name": "Dr. Anita Sharma","role": "LEADERSHIP",  "ward": null,           "zone": null,     "pin_hash": "hashed_9999" }
]
```

## 2. Shifts (Current Day)

```json
[
  { "staff_id": "D001", "shift_type": "MORNING",   "start_time": "2025-02-14T07:00:00", "end_time": "2025-02-14T15:00:00", "break_taken": false, "current_load": 0 },
  { "staff_id": "N001", "shift_type": "MORNING",   "start_time": "2025-02-14T06:00:00", "end_time": "2025-02-14T14:00:00", "break_taken": true,  "current_load": 3 },
  { "staff_id": "N002", "shift_type": "MORNING",   "start_time": "2025-02-14T06:00:00", "end_time": "2025-02-14T14:00:00", "break_taken": false, "current_load": 5 },
  { "staff_id": "N003", "shift_type": "MORNING",   "start_time": "2025-02-14T06:00:00", "end_time": "2025-02-14T14:00:00", "break_taken": true,  "current_load": 2 },
  { "staff_id": "H001", "shift_type": "MORNING",   "start_time": "2025-02-14T06:00:00", "end_time": "2025-02-14T14:00:00", "break_taken": true,  "current_load": 2 },
  { "staff_id": "H002", "shift_type": "AFTERNOON", "start_time": "2025-02-14T14:00:00", "end_time": "2025-02-14T22:00:00", "break_taken": false, "current_load": 0 },
  { "staff_id": "M001", "shift_type": "MORNING",   "start_time": "2025-02-14T06:00:00", "end_time": "2025-02-14T18:00:00", "break_taken": true,  "current_load": 0 }
]
```

## 3. Tickets

```json
[
  {
    "ticket_id": "TK-001",
    "category": "CLEANING",
    "location": "Bed5",
    "ward": "Cardiology-A",
    "priority": "HIGH",
    "status": "OPEN",
    "sla_minutes": 30,
    "assigned_to": "H001",
    "created_by": "N001",
    "created_at": "2025-02-14T08:15:00",
    "notes": "Post-discharge deep clean"
  },
  {
    "ticket_id": "TK-002",
    "category": "TRANSPORT",
    "location": "Bed12",
    "ward": "Cardiology-A",
    "priority": "URGENT",
    "status": "OPEN",
    "sla_minutes": 15,
    "assigned_to": "N002",
    "created_by": "N002",
    "created_at": "2025-02-14T08:30:00",
    "notes": "Patient transport to Radiology for CT scan"
  },
  {
    "ticket_id": "TK-003",
    "category": "MAINTENANCE",
    "location": "Room-3",
    "ward": "Cardiology-A",
    "priority": "NORMAL",
    "status": "IN_PROGRESS",
    "sla_minutes": 120,
    "assigned_to": "Maintenance_Team",
    "created_by": "N001",
    "created_at": "2025-02-14T07:00:00",
    "notes": "Oxygen outlet not functioning"
  },
  {
    "ticket_id": "TK-004",
    "category": "SUPPLIES",
    "location": "Station-A",
    "ward": "Cardiology-A",
    "priority": "NORMAL",
    "status": "OPEN",
    "sla_minutes": 60,
    "assigned_to": null,
    "created_by": "N003",
    "created_at": "2025-02-14T09:00:00",
    "notes": "IV catheter supplies running low"
  },
  {
    "ticket_id": "TK-005",
    "category": "CLEANING",
    "location": "Bed8",
    "ward": "Cardiology-A",
    "priority": "NORMAL",
    "status": "COMPLETED",
    "sla_minutes": 30,
    "assigned_to": "H001",
    "created_by": "N002",
    "created_at": "2025-02-14T06:30:00",
    "completed_at": "2025-02-14T06:55:00",
    "notes": "Routine morning clean"
  },
  {
    "ticket_id": "TK-006",
    "category": "TRANSPORT",
    "location": "Bed2",
    "ward": "Cardiology-A",
    "priority": "HIGH",
    "status": "OPEN",
    "sla_minutes": 20,
    "assigned_to": "H001",
    "created_by": "N001",
    "created_at": "2025-02-14T09:10:00",
    "notes": "Wheelchair transport to physiotherapy"
  },
  {
    "ticket_id": "TK-007",
    "category": "CLEANING",
    "location": "Washroom-2",
    "ward": "Cardiology-A",
    "priority": "URGENT",
    "status": "OPEN",
    "sla_minutes": 15,
    "assigned_to": null,
    "created_by": "N003",
    "created_at": "2025-02-14T09:20:00",
    "notes": "Spill — immediate attention needed"
  },
  {
    "ticket_id": "TK-008",
    "category": "MAINTENANCE",
    "location": "Room-1",
    "ward": "Cardiology-A",
    "priority": "LOW",
    "status": "OPEN",
    "sla_minutes": 240,
    "assigned_to": null,
    "created_by": "M001",
    "created_at": "2025-02-14T08:00:00",
    "notes": "Light flickering — non-urgent"
  },
  {
    "ticket_id": "TK-009",
    "category": "TRANSPORT",
    "location": "Bed10",
    "ward": "Cardiology-A",
    "priority": "NORMAL",
    "status": "COMPLETED",
    "sla_minutes": 30,
    "assigned_to": "H002",
    "created_by": "N002",
    "created_at": "2025-02-14T07:30:00",
    "completed_at": "2025-02-14T07:50:00",
    "notes": "Transport to dialysis"
  },
  {
    "ticket_id": "TK-010",
    "category": "SUPPLIES",
    "location": "Station-B",
    "ward": "Cardiology-A",
    "priority": "HIGH",
    "status": "IN_PROGRESS",
    "sla_minutes": 45,
    "assigned_to": "H002",
    "created_by": "N003",
    "created_at": "2025-02-14T08:45:00",
    "notes": "PPE kits restocking"
  }
]
```

## 4. Assets

```json
[
  { "asset_id": "WC-01",  "type": "WHEELCHAIR",       "name": "Wheelchair #1",       "ward": "Cardiology-A", "room": "Store-1",  "status": "AVAILABLE",   "reserved_by": null,   "reserved_until": null },
  { "asset_id": "WC-02",  "type": "WHEELCHAIR",       "name": "Wheelchair #2",       "ward": "Cardiology-A", "room": "Bed2",     "status": "IN_USE",      "reserved_by": "N002", "reserved_until": "2025-02-14T10:00:00" },
  { "asset_id": "WC-03",  "type": "WHEELCHAIR",       "name": "Wheelchair #3",       "ward": "Cardiology-A", "room": "Physio",   "status": "RESERVED",    "reserved_by": "N001", "reserved_until": "2025-02-14T11:00:00" },
  { "asset_id": "IP-01",  "type": "INFUSION_PUMP",    "name": "Infusion Pump A",     "ward": "Cardiology-A", "room": "Bed3",     "status": "IN_USE",      "reserved_by": null,   "reserved_until": null },
  { "asset_id": "IP-02",  "type": "INFUSION_PUMP",    "name": "Infusion Pump B",     "ward": "Cardiology-A", "room": "Store-1",  "status": "AVAILABLE",   "reserved_by": null,   "reserved_until": null },
  { "asset_id": "IP-03",  "type": "INFUSION_PUMP",    "name": "Infusion Pump C",     "ward": "Cardiology-A", "room": "Bed7",     "status": "IN_USE",      "reserved_by": null,   "reserved_until": null },
  { "asset_id": "MON-01", "type": "MONITOR",          "name": "Vitals Monitor #1",   "ward": "Cardiology-A", "room": "Bed1",     "status": "IN_USE",      "reserved_by": null,   "reserved_until": null },
  { "asset_id": "MON-02", "type": "MONITOR",          "name": "Vitals Monitor #2",   "ward": "Cardiology-A", "room": "Store-2",  "status": "AVAILABLE",   "reserved_by": null,   "reserved_until": null },
  { "asset_id": "MON-03", "type": "MONITOR",          "name": "Vitals Monitor #3",   "ward": "Cardiology-A", "room": "Bed9",     "status": "MAINTENANCE", "reserved_by": null,   "reserved_until": "2025-02-14T15:00:00" },
  { "asset_id": "WS-01",  "type": "WORKSTATION",      "name": "Mobile Workstation",  "ward": "Cardiology-A", "room": "Station-A","status": "AVAILABLE",   "reserved_by": null,   "reserved_until": null },
  { "asset_id": "OX-01",  "type": "OXYGEN_CYLINDER",  "name": "O2 Cylinder #1",      "ward": "Cardiology-A", "room": "Bed4",     "status": "IN_USE",      "reserved_by": null,   "reserved_until": null },
  { "asset_id": "OX-02",  "type": "OXYGEN_CYLINDER",  "name": "O2 Cylinder #2",      "ward": "Cardiology-A", "room": "Store-1",  "status": "AVAILABLE",   "reserved_by": null,   "reserved_until": null },
  { "asset_id": "OX-03",  "type": "OXYGEN_CYLINDER",  "name": "O2 Cylinder #3",      "ward": "Cardiology-A", "room": "Bed11",    "status": "IN_USE",      "reserved_by": null,   "reserved_until": null },
  { "asset_id": "IP-04",  "type": "INFUSION_PUMP",    "name": "Infusion Pump D",     "ward": "Cardiology-A", "room": "Maintenance","status": "MAINTENANCE","reserved_by": null,   "reserved_until": "2025-02-15T08:00:00" },
  { "asset_id": "WC-04",  "type": "WHEELCHAIR",       "name": "Wheelchair #4",       "ward": "Cardiology-A", "room": "Store-2",  "status": "AVAILABLE",   "reserved_by": null,   "reserved_until": null }
]
```

## 5. Patient Context (for Bed Summary agent — simulated EHR events)

```json
[
  { "event_id": "EVT-001", "bed_id": "Bed5",  "ward": "Cardiology-A", "event_type": "VITALS",     "timestamp": "2025-02-14T06:00:00", "source": "Monitor",  "text": "BP 142/88, HR 78, SpO2 97%, Temp 37.1°C" },
  { "event_id": "EVT-002", "bed_id": "Bed5",  "ward": "Cardiology-A", "event_type": "VITALS",     "timestamp": "2025-02-14T10:00:00", "source": "Monitor",  "text": "BP 138/82, HR 72, SpO2 98%, Temp 36.9°C" },
  { "event_id": "EVT-003", "bed_id": "Bed5",  "ward": "Cardiology-A", "event_type": "VITALS",     "timestamp": "2025-02-14T14:00:00", "source": "Monitor",  "text": "BP 130/78, HR 70, SpO2 98%, Temp 36.8°C" },
  { "event_id": "EVT-004", "bed_id": "Bed5",  "ward": "Cardiology-A", "event_type": "NOTE",       "timestamp": "2025-02-14T07:30:00", "source": "Dr. Patel","text": "Patient stable post-angioplasty. Continue dual antiplatelet. Monitor for chest pain." },
  { "event_id": "EVT-005", "bed_id": "Bed5",  "ward": "Cardiology-A", "event_type": "NOTE",       "timestamp": "2025-02-14T11:00:00", "source": "Nurse Priya","text": "Patient ambulated to washroom with assistance. No dizziness or chest pain." },
  { "event_id": "EVT-006", "bed_id": "Bed5",  "ward": "Cardiology-A", "event_type": "LAB",        "timestamp": "2025-02-14T08:00:00", "source": "Lab",      "text": "Troponin I: 0.04 ng/mL (normal). CBC: Hb 12.8, WBC 7.2, Platelets 210." },
  { "event_id": "EVT-007", "bed_id": "Bed5",  "ward": "Cardiology-A", "event_type": "MEDICATION", "timestamp": "2025-02-14T06:30:00", "source": "Pharmacy", "text": "Aspirin 75mg, Clopidogrel 75mg, Atorvastatin 40mg administered." },
  { "event_id": "EVT-008", "bed_id": "Bed5",  "ward": "Cardiology-A", "event_type": "MEDICATION", "timestamp": "2025-02-14T12:00:00", "source": "Pharmacy", "text": "Metoprolol 25mg administered. Ramipril 2.5mg administered." },
  { "event_id": "EVT-009", "bed_id": "Bed5",  "ward": "Cardiology-A", "event_type": "ALERT",      "timestamp": "2025-02-14T09:15:00", "source": "System",   "text": "Fall risk score: MODERATE. Ensure bed rails up and call bell within reach." },
  { "event_id": "EVT-010", "bed_id": "Bed5",  "ward": "Cardiology-A", "event_type": "TASK",       "timestamp": "2025-02-14T14:30:00", "source": "System",   "text": "Due: Repeat ECG at 16:00. Due: Evening vitals check at 18:00." },
  { "event_id": "EVT-011", "bed_id": "Bed12", "ward": "Cardiology-A", "event_type": "VITALS",     "timestamp": "2025-02-14T06:00:00", "source": "Monitor",  "text": "BP 160/95, HR 92, SpO2 94%, Temp 37.5°C" },
  { "event_id": "EVT-012", "bed_id": "Bed12", "ward": "Cardiology-A", "event_type": "NOTE",       "timestamp": "2025-02-14T08:00:00", "source": "Dr. Patel","text": "Scheduled for CT angiogram today. NPO from 10:00. Monitor BP closely." },
  { "event_id": "EVT-013", "bed_id": "Bed12", "ward": "Cardiology-A", "event_type": "LAB",        "timestamp": "2025-02-14T07:00:00", "source": "Lab",      "text": "Creatinine: 1.4 mg/dL (mildly elevated). eGFR 52. Ensure hydration before contrast." },
  { "event_id": "EVT-014", "bed_id": "Bed12", "ward": "Cardiology-A", "event_type": "ALERT",      "timestamp": "2025-02-14T09:30:00", "source": "System",   "text": "⚠️ BP trending high: 160/95 → 155/92. Needs physician review." },
  { "event_id": "EVT-015", "bed_id": "Bed12", "ward": "Cardiology-A", "event_type": "MEDICATION", "timestamp": "2025-02-14T06:30:00", "source": "Pharmacy", "text": "Amlodipine 10mg, Lisinopril 20mg, Furosemide 40mg administered." }
]
```

## 6. Notifications (pre-seeded for demo)

```json
[
  { "id": "NOTIF-001", "target_user": "H001",  "target_role": null,          "target_ward": "Cardiology-A", "title": "New Cleaning Task",         "body": "Bed5 post-discharge deep clean assigned to you.", "type": "TICKET_ASSIGNED",   "related_id": "TK-001", "read": false, "created_at": "2025-02-14T08:15:00" },
  { "id": "NOTIF-002", "target_user": "N002",  "target_role": null,          "target_ward": "Cardiology-A", "title": "Urgent Transport",          "body": "Bed12 patient to Radiology — URGENT. Assigned to you.",  "type": "TICKET_ASSIGNED",   "related_id": "TK-002", "read": false, "created_at": "2025-02-14T08:30:00" },
  { "id": "NOTIF-003", "target_user": null,     "target_role": "MANAGER",    "target_ward": "Cardiology-A", "title": "SLA Warning",               "body": "TK-007 (spill cleanup) approaching SLA breach — 5 min remaining.", "type": "SLA_WARNING", "related_id": "TK-007", "read": false, "created_at": "2025-02-14T09:30:00" },
  { "id": "NOTIF-004", "target_user": null,     "target_role": "MANAGER",    "target_ward": "Cardiology-A", "title": "Fatigue Alert",             "body": "Zone-1 fatigue score CRITICAL (0.82). Recommend task redistribution.", "type": "FATIGUE_ALERT", "related_id": null, "read": false, "created_at": "2025-02-14T09:00:00" },
  { "id": "NOTIF-005", "target_user": "N001",  "target_role": null,          "target_ward": "Cardiology-A", "title": "Equipment Reserved",        "body": "Wheelchair #3 reserved for you until 11:00.",     "type": "EQUIPMENT_RESERVED","related_id": "WC-03", "read": true,  "created_at": "2025-02-14T08:00:00" }
]
```

## 7. SQLite Seed Script (Python)

```python
# backend/seed.py
import sqlite3, json, os
from datetime import datetime

DB_PATH = os.getenv("DB_PATH", "wardvoice.db")

SCHEMA = """
CREATE TABLE IF NOT EXISTS staff (
    staff_id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    role TEXT NOT NULL CHECK(role IN ('DOCTOR','NURSE','HOUSEKEEPING','MANAGER','LEADERSHIP')),
    ward TEXT NOT NULL,
    zone TEXT,
    pin_hash TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS shifts (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    staff_id TEXT NOT NULL REFERENCES staff(staff_id),
    shift_type TEXT NOT NULL CHECK(shift_type IN ('MORNING','AFTERNOON','NIGHT')),
    start_time TEXT NOT NULL,
    end_time TEXT NOT NULL,
    break_taken INTEGER DEFAULT 0,
    current_load INTEGER DEFAULT 0
);

CREATE TABLE IF NOT EXISTS tickets (
    ticket_id TEXT PRIMARY KEY,
    category TEXT NOT NULL CHECK(category IN ('CLEANING','TRANSPORT','MAINTENANCE','SUPPLIES')),
    location TEXT NOT NULL,
    ward TEXT NOT NULL,
    priority TEXT NOT NULL CHECK(priority IN ('LOW','NORMAL','HIGH','URGENT')),
    status TEXT NOT NULL DEFAULT 'OPEN' CHECK(status IN ('OPEN','IN_PROGRESS','COMPLETED','CANCELLED','ESCALATED')),
    sla_minutes INTEGER NOT NULL,
    assigned_to TEXT REFERENCES staff(staff_id),
    created_by TEXT NOT NULL REFERENCES staff(staff_id),
    created_at TEXT NOT NULL,
    updated_at TEXT,
    completed_at TEXT,
    notes TEXT
);

CREATE TABLE IF NOT EXISTS assets (
    asset_id TEXT PRIMARY KEY,
    type TEXT NOT NULL CHECK(type IN ('WHEELCHAIR','INFUSION_PUMP','MONITOR','WORKSTATION','OXYGEN_CYLINDER')),
    name TEXT NOT NULL,
    ward TEXT NOT NULL,
    room TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'AVAILABLE' CHECK(status IN ('AVAILABLE','RESERVED','IN_USE','MAINTENANCE')),
    reserved_by TEXT REFERENCES staff(staff_id),
    reserved_until TEXT
);

CREATE TABLE IF NOT EXISTS patient_events (
    event_id TEXT PRIMARY KEY,
    bed_id TEXT NOT NULL,
    ward TEXT NOT NULL,
    event_type TEXT NOT NULL CHECK(event_type IN ('VITALS','NOTE','LAB','MEDICATION','ALERT','TASK')),
    timestamp TEXT NOT NULL,
    source TEXT NOT NULL,
    text TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS notifications (
    id TEXT PRIMARY KEY,
    target_user TEXT,
    target_role TEXT,
    target_ward TEXT NOT NULL,
    title TEXT NOT NULL,
    body TEXT NOT NULL,
    type TEXT NOT NULL,
    related_id TEXT,
    read INTEGER DEFAULT 0,
    created_at TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS audit_log (
    id TEXT PRIMARY KEY,
    correlation_id TEXT,
    timestamp TEXT NOT NULL,
    user_id TEXT NOT NULL,
    role TEXT NOT NULL,
    ward TEXT NOT NULL,
    intent TEXT NOT NULL,
    request_text TEXT,
    response_summary TEXT,
    status TEXT NOT NULL,
    duration_ms INTEGER,
    agent_used TEXT,
    confidence REAL
);

CREATE TABLE IF NOT EXISTS event_log (
    id TEXT PRIMARY KEY,
    correlation_id TEXT NOT NULL,
    event_type TEXT NOT NULL,
    source_agent TEXT NOT NULL,
    timestamp TEXT NOT NULL,
    actor_id TEXT,
    data_json TEXT,
    triggered_by TEXT,
    chain_depth INTEGER DEFAULT 0
);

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
"""


def seed():
    conn = sqlite3.connect(DB_PATH)
    cur = conn.cursor()

    # Create tables
    cur.executescript(SCHEMA)

    # Check if already seeded
    cur.execute("SELECT COUNT(*) FROM staff")
    if cur.fetchone()[0] > 0:
        print("Database already seeded.")
        conn.close()
        return

    # --- Staff ---
    staff = [
        ("D001", "Dr. Vikram Patel","DOCTOR",       "Cardiology-A", None,     "hashed_5678"),
        ("N001", "Priya Sharma",    "NURSE",        "Cardiology-A", "Zone-1", "hashed_1234"),
        ("N002", "Anil Kumar",      "NURSE",        "Cardiology-A", "Zone-1", "hashed_1234"),
        ("N003", "Meera Reddy",     "NURSE",        "Cardiology-A", "Zone-2", "hashed_1234"),
        ("H001", "Lakshmi Devi",    "HOUSEKEEPING", "Cardiology-A", "Zone-1", "hashed_1234"),
        ("H002", "Fatima Begum",    "HOUSEKEEPING", "Cardiology-A", "Zone-2", "hashed_1234"),
        ("M001", "Ravi Menon",      "MANAGER",      "Cardiology-A", None,     "hashed_4321"),
        ("L001", "Dr. Anita Sharma","LEADERSHIP",   None,           None,     "hashed_9999"),
    ]
    cur.executemany("INSERT INTO staff VALUES (?,?,?,?,?,?)", staff)

    # --- Shifts ---
    shifts = [
        ("D001", "MORNING",   "2025-02-14T07:00:00", "2025-02-14T15:00:00", 0, 0),
        ("N001", "MORNING",   "2025-02-14T06:00:00", "2025-02-14T14:00:00", 1, 3),
        ("N002", "MORNING",   "2025-02-14T06:00:00", "2025-02-14T14:00:00", 0, 5),
        ("N003", "MORNING",   "2025-02-14T06:00:00", "2025-02-14T14:00:00", 1, 2),
        ("H001", "MORNING",   "2025-02-14T06:00:00", "2025-02-14T14:00:00", 1, 2),
        ("H002", "AFTERNOON", "2025-02-14T14:00:00", "2025-02-14T22:00:00", 0, 0),
        ("M001", "MORNING",   "2025-02-14T06:00:00", "2025-02-14T18:00:00", 1, 0),
    ]
    cur.executemany("INSERT INTO shifts (staff_id,shift_type,start_time,end_time,break_taken,current_load) VALUES (?,?,?,?,?,?)", shifts)

    # --- Tickets ---
    tickets = [
        ("TK-001","CLEANING",  "Bed5",      "Cardiology-A","HIGH",  "OPEN",       30, "H001","N001","2025-02-14T08:15:00",None,None,"Post-discharge deep clean"),
        ("TK-002","TRANSPORT", "Bed12",     "Cardiology-A","URGENT","OPEN",       15, "N002","N002","2025-02-14T08:30:00",None,None,"Patient transport to Radiology for CT scan"),
        ("TK-003","MAINTENANCE","Room-3",   "Cardiology-A","NORMAL","IN_PROGRESS",120,"Maintenance_Team","N001","2025-02-14T07:00:00",None,None,"Oxygen outlet not functioning"),
        ("TK-004","SUPPLIES",  "Station-A", "Cardiology-A","NORMAL","OPEN",       60, None,  "N003","2025-02-14T09:00:00",None,None,"IV catheter supplies running low"),
        ("TK-005","CLEANING",  "Bed8",      "Cardiology-A","NORMAL","COMPLETED",  30, "H001","N002","2025-02-14T06:30:00",None,"2025-02-14T06:55:00","Routine morning clean"),
        ("TK-006","TRANSPORT", "Bed2",      "Cardiology-A","HIGH",  "OPEN",       20, "H001","N001","2025-02-14T09:10:00",None,None,"Wheelchair transport to physiotherapy"),
        ("TK-007","CLEANING",  "Washroom-2","Cardiology-A","URGENT","OPEN",       15, None,  "N003","2025-02-14T09:20:00",None,None,"Spill — immediate attention needed"),
        ("TK-008","MAINTENANCE","Room-1",   "Cardiology-A","LOW",   "OPEN",       240,None,  "M001","2025-02-14T08:00:00",None,None,"Light flickering — non-urgent"),
        ("TK-009","TRANSPORT", "Bed10",     "Cardiology-A","NORMAL","COMPLETED",  30, "H002","N002","2025-02-14T07:30:00",None,"2025-02-14T07:50:00","Transport to dialysis"),
        ("TK-010","SUPPLIES",  "Station-B", "Cardiology-A","HIGH",  "IN_PROGRESS",45, "H002","N003","2025-02-14T08:45:00",None,None,"PPE kits restocking"),
    ]
    cur.executemany("INSERT INTO tickets VALUES (?,?,?,?,?,?,?,?,?,?,?,?,?)", tickets)

    # --- Assets ---
    assets = [
        ("WC-01", "WHEELCHAIR",     "Wheelchair #1",      "Cardiology-A","Store-1",    "AVAILABLE",  None,  None),
        ("WC-02", "WHEELCHAIR",     "Wheelchair #2",      "Cardiology-A","Bed2",       "IN_USE",     "N002","2025-02-14T10:00:00"),
        ("WC-03", "WHEELCHAIR",     "Wheelchair #3",      "Cardiology-A","Physio",     "RESERVED",   "N001","2025-02-14T11:00:00"),
        ("IP-01", "INFUSION_PUMP",  "Infusion Pump A",    "Cardiology-A","Bed3",       "IN_USE",     None,  None),
        ("IP-02", "INFUSION_PUMP",  "Infusion Pump B",    "Cardiology-A","Store-1",    "AVAILABLE",  None,  None),
        ("IP-03", "INFUSION_PUMP",  "Infusion Pump C",    "Cardiology-A","Bed7",       "IN_USE",     None,  None),
        ("MON-01","MONITOR",        "Vitals Monitor #1",  "Cardiology-A","Bed1",       "IN_USE",     None,  None),
        ("MON-02","MONITOR",        "Vitals Monitor #2",  "Cardiology-A","Store-2",    "AVAILABLE",  None,  None),
        ("MON-03","MONITOR",        "Vitals Monitor #3",  "Cardiology-A","Bed9",       "MAINTENANCE",None,  "2025-02-14T15:00:00"),
        ("WS-01", "WORKSTATION",    "Mobile Workstation", "Cardiology-A","Station-A",  "AVAILABLE",  None,  None),
        ("OX-01", "OXYGEN_CYLINDER","O2 Cylinder #1",     "Cardiology-A","Bed4",       "IN_USE",     None,  None),
        ("OX-02", "OXYGEN_CYLINDER","O2 Cylinder #2",     "Cardiology-A","Store-1",    "AVAILABLE",  None,  None),
        ("OX-03", "OXYGEN_CYLINDER","O2 Cylinder #3",     "Cardiology-A","Bed11",      "IN_USE",     None,  None),
        ("IP-04", "INFUSION_PUMP",  "Infusion Pump D",    "Cardiology-A","Maintenance","MAINTENANCE",None,  "2025-02-15T08:00:00"),
        ("WC-04", "WHEELCHAIR",     "Wheelchair #4",      "Cardiology-A","Store-2",    "AVAILABLE",  None,  None),
    ]
    cur.executemany("INSERT INTO assets VALUES (?,?,?,?,?,?,?,?)", assets)

    # --- Patient Events ---
    events = [
        ("EVT-001","Bed5", "Cardiology-A","VITALS",    "2025-02-14T06:00:00","Monitor",     "BP 142/88, HR 78, SpO2 97%, Temp 37.1°C"),
        ("EVT-002","Bed5", "Cardiology-A","VITALS",    "2025-02-14T10:00:00","Monitor",     "BP 138/82, HR 72, SpO2 98%, Temp 36.9°C"),
        ("EVT-003","Bed5", "Cardiology-A","VITALS",    "2025-02-14T14:00:00","Monitor",     "BP 130/78, HR 70, SpO2 98%, Temp 36.8°C"),
        ("EVT-004","Bed5", "Cardiology-A","NOTE",      "2025-02-14T07:30:00","Dr. Patel",   "Patient stable post-angioplasty. Continue dual antiplatelet. Monitor for chest pain."),
        ("EVT-005","Bed5", "Cardiology-A","NOTE",      "2025-02-14T11:00:00","Nurse Priya", "Patient ambulated to washroom with assistance. No dizziness or chest pain."),
        ("EVT-006","Bed5", "Cardiology-A","LAB",       "2025-02-14T08:00:00","Lab",         "Troponin I: 0.04 ng/mL (normal). CBC: Hb 12.8, WBC 7.2, Platelets 210."),
        ("EVT-007","Bed5", "Cardiology-A","MEDICATION","2025-02-14T06:30:00","Pharmacy",    "Aspirin 75mg, Clopidogrel 75mg, Atorvastatin 40mg administered."),
        ("EVT-008","Bed5", "Cardiology-A","MEDICATION","2025-02-14T12:00:00","Pharmacy",    "Metoprolol 25mg administered. Ramipril 2.5mg administered."),
        ("EVT-009","Bed5", "Cardiology-A","ALERT",     "2025-02-14T09:15:00","System",      "Fall risk score: MODERATE. Ensure bed rails up and call bell within reach."),
        ("EVT-010","Bed5", "Cardiology-A","TASK",      "2025-02-14T14:30:00","System",      "Due: Repeat ECG at 16:00. Due: Evening vitals check at 18:00."),
        ("EVT-011","Bed12","Cardiology-A","VITALS",    "2025-02-14T06:00:00","Monitor",     "BP 160/95, HR 92, SpO2 94%, Temp 37.5°C"),
        ("EVT-012","Bed12","Cardiology-A","NOTE",      "2025-02-14T08:00:00","Dr. Patel",   "Scheduled for CT angiogram today. NPO from 10:00. Monitor BP closely."),
        ("EVT-013","Bed12","Cardiology-A","LAB",       "2025-02-14T07:00:00","Lab",         "Creatinine: 1.4 mg/dL (mildly elevated). eGFR 52. Ensure hydration before contrast."),
        ("EVT-014","Bed12","Cardiology-A","ALERT",     "2025-02-14T09:30:00","System",      "⚠️ BP trending high: 160/95 → 155/92. Needs physician review."),
        ("EVT-015","Bed12","Cardiology-A","MEDICATION","2025-02-14T06:30:00","Pharmacy",    "Amlodipine 10mg, Lisinopril 20mg, Furosemide 40mg administered."),
    ]
    cur.executemany("INSERT INTO patient_events VALUES (?,?,?,?,?,?,?)", events)

    # --- Notifications ---
    notifs = [
        ("NOTIF-001","H001",None,       "Cardiology-A","New Cleaning Task",  "Bed5 post-discharge deep clean assigned to you.","TICKET_ASSIGNED",  "TK-001",0,"2025-02-14T08:15:00"),
        ("NOTIF-002","N002",None,       "Cardiology-A","Urgent Transport",   "Bed12 patient to Radiology — URGENT. Assigned to you.","TICKET_ASSIGNED",  "TK-002",0,"2025-02-14T08:30:00"),
        ("NOTIF-003",None,  "MANAGER",  "Cardiology-A","SLA Warning",        "TK-007 (spill cleanup) approaching SLA breach.", "SLA_WARNING",      "TK-007",0,"2025-02-14T09:30:00"),
        ("NOTIF-004",None,  "MANAGER",  "Cardiology-A","Fatigue Alert",      "Zone-1 fatigue score CRITICAL (0.82).",          "FATIGUE_ALERT",    None,    0,"2025-02-14T09:00:00"),
        ("NOTIF-005","N001",None,       "Cardiology-A","Equipment Reserved", "Wheelchair #3 reserved for you until 11:00.",    "EQUIPMENT_RESERVED","WC-03",1,"2025-02-14T08:00:00"),
    ]
    cur.executemany("INSERT INTO notifications VALUES (?,?,?,?,?,?,?,?,?,?)", notifs)

    conn.commit()
    conn.close()
    print(f"✅ Database seeded at {DB_PATH} with {len(staff)} staff, {len(tickets)} tickets, {len(assets)} assets, {len(events)} patient events, {len(notifs)} notifications.")


if __name__ == "__main__":
    seed()
```

---

*Last Updated: February 14, 2026 · v5.0 · 5 personas (DOCTOR, NURSE, HOUSEKEEPING, MANAGER, LEADERSHIP)*
