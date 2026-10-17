# API Reference & Data Schemas

DisasterLens AI provides a fully documented RESTful and WebSocket API compliant with OpenAPI 3.1 specifications. All data schemas are strictly validated via Pydantic models on the backend and TypeScript interfaces on the frontend.

---

## 🗄️ 1. Entity-Relationship Data Model

The platform stores operational state across six core relational entities within SQLite (WAL mode):

```mermaid
erDiagram
    INCIDENT ||--o{ RAW_REPORT : aggregates
    INCIDENT ||--o| TACTICAL_RECOMMENDATION : generates
    INCIDENT ||--o{ COMMANDER_ACTION : receives
    INCIDENT }o--|| RESOURCE_DEPOT : dispatches_from
    COMMANDER_ACTION ||--|| AUDIT_BLOCK : seals_into

    INCIDENT {
        string id PK
        float latitude
        float longitude
        string hazard_type
        float flood_depth_m
        int trapped_count
        float risk_score
        string severity_band
        boolean sentry_override
        string status
        timestamp created_at
    }

    RAW_REPORT {
        string id PK
        string incident_id FK
        string source_type
        string raw_text
        float confidence
        timestamp received_at
    }

    RESOURCE_DEPOT {
        string id PK
        string name
        float latitude
        float longitude
        int boats_available
        int medical_teams_available
        int trucks_available
        int pumps_available
    }

    TACTICAL_RECOMMENDATION {
        string id PK
        string incident_id FK
        string depot_id FK
        json allocated_units
        float estimated_eta_mins
        string route_geometry_geojson
        float match_confidence
    }

    COMMANDER_ACTION {
        string id PK
        string incident_id FK
        string officer_id
        string action_type
        string reason_code
        json modification_diffs
        timestamp executed_at
    }

    AUDIT_BLOCK {
        int index PK
        string prev_hash
        string block_hash
        string event_type
        json payload_snapshot
        timestamp hashed_at
    }
```

---

## ⚡ 2. WebSocket Real-Time Event Communication

EOC command terminals maintain a persistent WebSocket connection to receive instant state updates:

```mermaid
sequenceDiagram
    autonumber
    actor Terminal as EOC Command Terminal
    participant WS as WebSocket Gateway (/ws)
    participant Broker as Event Broker
    participant Agents as Micro-Agent Pipeline

    Terminal->>WS: Connect: ws://api.disasterlens.gov/ws
    WS-->>Terminal: Connection Established (Client ID assigned)
    
    Agents->>Broker: Incident #104 Clamped to CRITICAL by Sentry
    Broker->>WS: Broadcast Event: INCIDENT_ESCALATED
    WS-->>Terminal: Push: {"type": "INCIDENT_ESCALATED", "incident_id": "INC-104", "risk_score": 95.0}
    
    Terminal->>Terminal: UI Triggers Audio Alarm & Red Pulsing Marker on Map
    
    Terminal->>WS: Send Action: {"type": "COMMANDER_SIGN_DISPATCH", "incident_id": "INC-104", "units": 4}
    WS->>Broker: Forward Signed Order to Dispatch Worker
    Broker-->>WS: Broadcast: ACTION_COMMITTED
    WS-->>Terminal: Update State: SHA-256 Block #1845 Verified
```

---

## 📡 3. REST API Endpoint Reference

### 1. Ingest Emergency Incident
- **Endpoint**: `POST /api/v1/incidents/ingest`
- **Description**: Ingests raw emergency telemetry from hotlines, mobile SOS, or drone sensors.

#### Request Body
```json
{
  "source": "citizen_voice_hotline",
  "text": "Harmu lowlands under water. 14 people stranded on rooftop near transformer.",
  "latitude": 23.3452,
  "longitude": 85.3128,
  "water_depth_meters": 1.4,
  "people_count": 14,
  "critical_infrastructure_nearby": ["substation", "residential_slum"]
}
```

#### Response Payload (`201 Created`)
```json
{
  "status": "success",
  "incident_id": "INC-8831",
  "action_taken": "CREATED_CANONICAL_MASTER",
  "risk_score": 90.0,
  "severity_band": "CRITICAL",
  "sentry_override": true,
  "override_reasons": ["ELECTROCUTION_GRID_HAZARD", "MASS_CASUALTY_RISK"],
  "cluster_member_count": 1,
  "timestamp": "2026-10-17T13:00:00.000Z"
}
```

---

### 2. Fetch Active Incidents
- **Endpoint**: `GET /api/v1/incidents`
- **Query Params**:
  - `severity`: Filter by `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`
  - `status`: Filter by `TRIAGED`, `ACTION_PROPOSED`, `DISPATCHED`, `RESOLVED`

#### Response (`200 OK`)
```json
[
  {
    "id": "INC-8831",
    "location": { "lat": 23.3452, "lng": 85.3128 },
    "risk_score": 90.0,
    "severity": "CRITICAL",
    "sentry_override": true,
    "depth_m": 1.4,
    "trapped_people": 14,
    "status": "ACTION_PROPOSED",
    "cluster_size": 8
  }
]
```

---

### 3. Generate Tactical Resource Recommendation
- **Endpoint**: `GET /api/v1/incidents/{id}/recommendation`
- **Response (`200 OK`)**:
```json
{
  "recommendation_id": "REC-4412",
  "incident_id": "INC-8831",
  "assigned_depot": {
    "id": "DEPOT-A",
    "name": "Morabadi Stadium Hub",
    "distance_km": 4.2
  },
  "allocated_resources": {
    "motorized_rescue_boats": 2,
    "mobile_paramedic_teams": 1,
    "submersible_pumps": 0
  },
  "estimated_eta_minutes": 8.4,
  "recommended_route_type": "HIGH_GROUND_RIDGE",
  "submerged_hazards_avoided": 3,
  "confidence_score": 0.94
}
```

---

### 4. Authorize / Modify Commander Dispatch
- **Endpoint**: `POST /api/v1/incidents/{id}/approve`
- **Description**: Cryptographically signs the mission dispatch order.

#### Request Body
```json
{
  "officer_id": "CDR-4491",
  "officer_rank": "DISTRICT_MAGISTRATE_EOC_DIRECTOR",
  "decision": "APPROVE",
  "resource_overrides": null,
  "justification_notes": "Immediate boat deployment authorized. High-voltage grid trip confirmed with electricity board."
}
```

#### Response (`200 OK`)
```json
{
  "status": "AUTHORIZED_AND_DISPATCHED",
  "incident_id": "INC-8831",
  "sha256_audit_block": {
    "block_index": 1845,
    "block_hash": "a8fbc4919d80340b8ee830e2f51952a1b1b11b59a6cf71b569e2cb92873cf189",
    "previous_hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
  }
}
```

---

### 5. Verify Cryptographic Ledger Integrity
- **Endpoint**: `GET /api/v1/audit/verify`
- **Response (`200 OK`)**:
```json
{
  "audit_status": "VALID",
  "total_blocks_verified": 1845,
  "tamper_detected": false,
  "verification_time_ms": 6.8,
  "genesis_hash": "0000000000000000000000000000000000000000000000000000000000000000",
  "latest_hash": "a8fbc4919d80340b8ee830e2f51952a1b1b11b59a6cf71b569e2cb92873cf189"
}
```
