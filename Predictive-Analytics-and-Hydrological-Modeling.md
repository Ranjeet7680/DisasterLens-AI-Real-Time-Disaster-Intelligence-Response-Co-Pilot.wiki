# Predictive Analytics & Hydrological Modeling

Effective disaster response cannot rely solely on lagging indicators (reports after water enters living rooms). It must predict flood crests **hours before they arrive** by modeling river basin dynamics, upstream dam discharge rates, and precipitation forecasts.

DisasterLens AI incorporates a **predictive hydrological forecasting engine** calibrated for urban and riverine flood dynamics.

---

## 🌊 1. Hydrological Inundation Architecture

The predictive pipeline ingests radar precipitation forecasts and dam spillway telemetry to simulate downstream water stage heights:

```mermaid
flowchart TD
    subgraph INFLOW["Hydrological Ingestion Layer"]
        RADAR["IMD Doppler Radar (Rainfall Intensity mm/h)"]
        DAM["Getalsud & Kanke Dam Spillway Gates Discharge (cusecs)"]
        SOIL["Soil Moisture & Ground Saturation Index (SMAP Satellite)"]
    end

    subgraph MODEL["Hydrodynamic Simulation Engine"]
        RUNOFF["Rainfall-Runoff Transformation (SCS-CN Model)"]
        HYDRAULIC["1D/2D St. Venant Hydrodynamic Open Channel Flow"]
        TOPOGRAPHY["Digital Elevation Model (DEM) Cross-Section Inundation"]
    end

    subgraph PREDICTION["Predictive Early Warnings"]
        STAGE["River Stage Height Forecast (+6h, +12h, +24h, +48h)"]
        BREACH["Embankment Overtopping & Breach Probability"]
        ACTION_TRIGGERS["Automated Pre-Evacuation Directives"]
    end

    INFLOW --> RUNOFF
    DAM --> HYDRAULIC
    SOIL --> RUNOFF
    RUNOFF --> HYDRAULIC
    HYDRAULIC --> TOPOGRAPHY
    TOPOGRAPHY --> STAGE
    TOPOGRAPHY --> BREACH
    STAGE --> ACTION_TRIGGERS
    BREACH --> ACTION_TRIGGERS

    classDef in fill:#1e293b,stroke:#64748b,stroke-width:1px,color:#f8fafc;
    classDef model fill:#1e1b4b,stroke:#8b5cf6,stroke-width:2px,color:#f8fafc;
    classDef out fill:#7f1d1d,stroke:#ef4444,stroke-width:2px,color:#fca5a5;

    class RADAR,DAM,SOIL in;
    class RUNOFF,HYDRAULIC,TOPOGRAPHY model;
    class STAGE,BREACH,ACTION_TRIGGERS out;
```

---

## 📈 2. River Discharge & Spillway Inflow Forecast (24-Hour Horizon)

The predictive model tracks the hydrograph of the Subarnarekha River Basin, alerting commanders well before river levels breach the danger threshold (24.50 meters):

```mermaid
xychart-beta
    title "Subarnarekha River Basin: Inflow Hydrograph vs. Danger Stage Threshold (m3/s)"
    x-axis ["00:00", "04:00", "08:00", "12:00", "16:00 (Crest)", "20:00", "24:00"]
    y-axis "Discharge (m3/s)" 0 --> 3500
    bar [620, 940, 1850, 2900, 3420, 2750, 1600]
    line [1200, 1200, 2500, 2500, 2500, 2500, 2500]
```

*Bars: Forecasted River Discharge | Line: Danger Stage Threshold (2,500 m³/s — Warning Line breached at 11:30)*

---

## 🧮 3. Hydrological Equations & Open Channel Flow

### Manning's Equation for Open Channel River Velocity
To compute flow velocity $v$ and total discharge $Q$ in the Harmu and Subarnarekha drainage channels:

$$v = \frac{1}{n} R_h^{2/3} S^{1/2}$$

$$Q = A \cdot v = \frac{1}{n} A R_h^{2/3} S^{1/2}$$

Where:
- $n$ is Manning's roughness coefficient ($n = 0.035$ for winding natural riverbeds with weeds/debris).
- $A$ is the cross-sectional flow area ($m^2$).
- $R_h = \frac{A}{P_w}$ is the hydraulic radius, where $P_w$ is the wetted perimeter ($m$).
- $S$ is the energy hydraulic slope (bed gradient).

### Soil Conservation Service Curve Number (SCS-CN) Runoff
For urban catchment runoff depth $Q_{\text{runoff}}$ given cumulative rainfall $P_{\text{rain}}$:

$$Q_{\text{runoff}} = \frac{(P_{\text{rain}} - I_a)^2}{(P_{\text{rain}} - I_a) + S_{\text{pot}}}$$

Where $S_{\text{pot}} = \frac{25400}{CN} - 254$ and initial abstraction $I_a = 0.2 S_{\text{pot}}$. For paved high-density urban wards, $CN = 92$, yielding rapid surface runoff within 15 minutes of heavy downpours.

---

## 🏙️ 4. Ward Vulnerability Index (WVI) Formula & Matrix

DisasterLens AI ranks municipal wards using a comprehensive multi-factor Vulnerability Index:

$$\text{WVI} = 0.35 \cdot \Phi_{\text{elevation}} + 0.25 \cdot \Phi_{\text{density}} + 0.20 \cdot \Phi_{\text{drainage}} + 0.20 \cdot \Phi_{\text{demographic}}$$

```mermaid
graph TD
    subgraph HIGH_RISK["EXTREME VULNERABILITY (WVI > 0.75)"]
        W1["Ward 14 (Harmu Lowland Basti) - WVI: 0.89"]
        W2["Ward 22 (Namkum Confluence) - WVI: 0.84"]
        W3["Ward 09 (Hindpiri Chokepoints) - WVI: 0.79"]
    end

    subgraph MOD_RISK["MODERATE VULNERABILITY (0.45 <= WVI <= 0.75)"]
        W4["Ward 05 (Doranda Residential) - WVI: 0.62"]
        W5["Ward 18 (Bariatu Hillfoot) - WVI: 0.53"]
        W6["Ward 03 (Lalpur Commercial) - WVI: 0.48"]
    end

    subgraph LOW_RISK["LOW VULNERABILITY (WVI < 0.45)"]
        W7["Ward 01 (Morabadi Plateau) - WVI: 0.18"]
        W8["Ward 02 (Kanke High Ground) - WVI: 0.24"]
    end

    HIGH_RISK -.->|"Pre-emptive Staging of Rescue Boats"| EOC["EOC Command Decisions"]
    MOD_RISK -.->|"Deploy Municipal Sump Pumps"| EOC
    LOW_RISK -.->|"Designated Evacuation Shelters"| EOC

    style HIGH_RISK fill:#7f1d1d,stroke:#ef4444,stroke-width:2px,color:#fef2f2;
    style MOD_RISK fill:#713f12,stroke:#eab308,stroke-width:2px,color:#fefce8;
    style LOW_RISK fill:#14532d,stroke:#22c55e,stroke-width:2px,color:#f0fdf4;
    style EOC fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc;
```

---

## 📊 5. Hydro-Meteorological Multi-Day Forecast Projections

| Forecast Window | Projected Cumulative Rainfall | Subarnarekha Stage Height | Harmu River Backflow | Estimated Exposed Population | Preparedness Posture |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Current (+0h)** | 42 mm | 22.10 m (Safe: < 23.00m) | Normal channel flow | 1,200 (Low-lying riverbank) | Level 1: Standby Monitoring |
| **Next +12h** | 128 mm | 23.85 m (Warning: 23.50m) | Minor stormwater backup | 8,500 (Harmu Basti) | Level 2: Stage Boats at Depots |
| **Next +24h** | 245 mm | **25.20 m (DANGER: 24.50m)** | Severe reverse drainage surge | 32,000 (Wards 09, 14, 22) | **Level 3: MANDATORY EVACUATION** |
| **Next +48h** | 310 mm | 24.60 m (Receding crest) | Standing water 0.4m - 1.2m | 18,000 (In shelters) | Level 3: Dewatering & Food Drops |
| **Next +72h** | 335 mm | 23.20 m (Below danger) | Drainage gravity restoring | 6,000 (Awaiting sanitization)| Level 2: Relief & Medical Camps |

---

## 🔔 6. Automated Pre-Evacuation Triggers

When the predictive forecast indicates river stage height will cross the **24.50m Danger Mark** within 6 hours:
1. DisasterLens AI automatically drafts an **Emergency Evacuation Broadcast Order** for the Incident Commander.
2. The System pre-allocates bus convoys and high-clearance trucks from Depot Bravo to designated rally points in Ward 14.
3. Designated high-ground shelters (Morabadi Dome & St. Xavier's) receive automated advance notices to prepare sleeping kits, drinking water, and diesel generator fuel.
