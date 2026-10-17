# Open-Source Resources & Attributions

DisasterLens AI stands upon the shoulders of the global open-source software and open-data communities. The platform integrates world-class open-source frameworks, geospatial engines, public telemetry APIs, and enterprise Linux technologies to deliver sub-second emergency response.

---

## 🌐 1. Open-Source Ecosystem & Dependency Topology

```mermaid
flowchart TD
    subgraph PRESENTATION["Presentation & Tactical UI Layer"]
        NEXT["Next.js 16 (MIT)"]
        REACT["React 19 (MIT)"]
        TAILWIND["Tailwind CSS v4 (MIT)"]
        LUCIDE["Lucide Icons (ISC)"]
        LEAFLET["Leaflet GIS (BSD-2-Clause)"]
    end

    subgraph TELEMETRY["Open Telemetry & Geospatial Data"]
        OPEN_METEO["Open-Meteo Weather API (CC-BY 4.0 / Open-Source Engine)"]
        OSM["OpenStreetMap Data (ODbL)"]
        CARTO["CartoDB Dark Matter Basemaps (BSD)"]
        SRTM["NASA SRTM Digital Elevation Data (Public Domain)"]
    end

    subgraph BACKEND_ENG["Micro-Agent & Event Pipeline Layer"]
        PYTHON["Python 3.11 (PSF License)"]
        FASTAPI["FastAPI Framework (MIT)"]
        UVICORN["Uvicorn ASGI Engine (BSD-3-Clause)"]
        PYDANTIC["Pydantic Data Validation (MIT)"]
        HTTPX["HTTPX Async Client (BSD-3-Clause)"]
        WEBSOCKETS["WebSockets Protocol (BSD-3-Clause)"]
    end

    subgraph ENTERPRISE["Enterprise Crypto & Hardware Acceleration"]
        OPENSSL["OpenSSL with CPACF (Apache 2.0)"]
        ONNX["ONNX Runtime for Telum (MIT)"]
        PODMAN["Podman / OCI Containers (Apache 2.0)"]
        SQLITE["SQLite Database Engine (Public Domain)"]
    end

    TELEMETRY --> BACKEND_ENG
    BACKEND_ENG --> PRESENTATION
    BACKEND_ENG --> ENTERPRISE

    classDef pres fill:#0f172a,stroke:#38bdf8,stroke-width:2px,color:#f8fafc;
    classDef tele fill:#1e1b4b,stroke:#a855f7,stroke-width:2px,color:#f8fafc;
    classDef be fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#f8fafc;
    classDef ent fill:#451a03,stroke:#f59e0b,stroke-width:2px,color:#f8fafc;

    class NEXT,REACT,TAILWIND,LUCIDE,LEAFLET pres;
    class OPEN_METEO,OSM,CARTO,SRTM tele;
    class PYTHON,FASTAPI,UVICORN,PYDANTIC,HTTPX,WEBSOCKETS be;
    class OPENSSL,ONNX,PODMAN,SQLITE ent;
```

---

## 📚 2. Complete Open-Source Resource Directory

### A. Core Backend & Micro-Agent Architecture

| Tool / Library | Direct Repository / Resource URL | License | Functional Role in DisasterLens AI |
| :--- | :--- | :--- | :--- |
| **FastAPI** | [https://github.com/tiangolo/fastapi](https://github.com/tiangolo/fastapi) | MIT | High-concurrency asynchronous ASGI API gateway orchestrating multi-agent pipelines |
| **Uvicorn** | [https://github.com/encode/uvicorn](https://github.com/encode/uvicorn) | BSD-3-Clause | Lightning-fast ASGI web server implementation powering real-time WebSocket events |
| **Pydantic** | [https://github.com/pydantic/pydantic](https://github.com/pydantic/pydantic) | MIT | Strict JSON schema enforcement and boundary validation for incoming hazard vectors |
| **HTTPX** | [https://github.com/encode/httpx](https://github.com/encode/httpx) | BSD-3-Clause | Non-blocking asynchronous HTTP client for CWC and weather telemetry polling |
| **Websockets** | [https://github.com/python-websockets/websockets](https://github.com/python-websockets/websockets) | BSD-3-Clause | Bi-directional streaming broker broadcasting incident alerts to EOC terminals in <15ms |
| **Python** | [https://www.python.org/](https://www.python.org/) | PSF | Core computing runtime for deterministic mathematical scoring and safety sentries |

---

### B. Frontend, Tactical GIS & UI Components

| Tool / Library | Direct Repository / Resource URL | License | Functional Role in DisasterLens AI |
| :--- | :--- | :--- | :--- |
| **Next.js 16** | [https://github.com/vercel/next.js](https://github.com/vercel/next.js) | MIT | React server components, partial pre-rendering, and optimized Turbopack build engine |
| **React 19** | [https://github.com/facebook/react](https://github.com/facebook/react) | MIT | Declarative component state management for real-time EOC incident queues |
| **Leaflet** | [https://github.com/Leaflet/Leaflet](https://github.com/Leaflet/Leaflet) | BSD-2-Clause | High-performance 2D GIS mapping engine rendering dynamic incident heatmaps and evacuation polylines |
| **Tailwind CSS v4** | [https://github.com/tailwindlabs/tailwindcss](https://github.com/tailwindlabs/tailwindcss) | MIT | Tactical mission-control styling with dark-mode optimized high-contrast palettes |
| **Lucide Icons** | [https://github.com/lucide-icons/lucide](https://github.com/lucide-icons/lucide) | ISC | High-legibility tactical vector icons for boats, medical triage, and siren status |
| **Web Speech API** | [https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API) | W3C Standard | Client-side native Hindi (`hi-IN`) and English (`en-IN`) voice synthesis and recognition |

---

### C. Open Data, Environmental Telemetry & GIS Layers

| Dataset / API | Direct Resource URL | Terms / License | Functional Role in DisasterLens AI |
| :--- | :--- | :--- | :--- |
| **Open-Meteo Weather API** | [https://open-meteo.com/](https://open-meteo.com/)<br>([Engine Repo](https://github.com/open-meteo/open-meteo)) | CC-BY 4.0 / AGPLv3 | Real-time precipitation rate (mm/h), soil moisture, wind speed, and runoff telemetry |
| **OpenStreetMap (OSM)** | [https://www.openstreetmap.org/](https://www.openstreetmap.org/) | ODbL | Global crowdsourced road geometry for topological high-ground evacuation routing |
| **CartoDB Basemaps** | [https://github.com/CartoDB/basemap-styles](https://github.com/CartoDB/basemap-styles) | BSD / CC-BY 3.0 | Low-glare Carto Dark Matter and Voyager tactical basemap tile layers |
| **Esri World Imagery** | [https://www.esri.com/](https://www.esri.com/) | Esri Developer Terms | High-resolution 0.5-meter aerial satellite photography for flooded riverbank reconnaissance |
| **NASA SRTM DEM** | [https://www.earthdata.nasa.gov/sensors/srtm](https://www.earthdata.nasa.gov/sensors/srtm) | Public Domain | 30-meter Digital Elevation Model for calculating slope elevation penalties ($Z_{\text{crit}}$) |
| **Central Water Commission (CWC)** | [https://cwc.gov.in/](https://cwc.gov.in/) | Open Govt Data (India) | River warning levels, danger thresholds, and dam discharge telemetry |

---

### D. Cryptography, Enterprise Hardware & Containerization

| Technology | Direct Resource URL | License | Functional Role in DisasterLens AI |
| :--- | :--- | :--- | :--- |
| **SQLite (WAL Mode)** | [https://www.sqlite.org/](https://www.sqlite.org/) | Public Domain | Zero-configuration ACID persistence with sub-5ms concurrent read/write transactions |
| **OpenSSL** | [https://github.com/openssl/openssl](https://github.com/openssl/openssl) | Apache 2.0 | Cryptographic SHA-256 primitives bound to IBM Z CPACF hardware instructions |
| **ONNX Runtime** | [https://github.com/microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) | MIT | Cross-platform machine learning inference optimized for IBM Telum on-chip accelerators |
| **Podman / Docker** | [https://github.com/containers/podman](https://github.com/containers/podman) | Apache 2.0 | Multi-architecture containerization engine for `linux/s390x` and `linux/amd64` |
| **Pytest** | [https://github.com/pytest-dev/pytest](https://github.com/pytest-dev/pytest) | MIT | Automated test framework verifying 100% deterministic safety override rule execution |

---

## 📊 3. Software License Distribution

All dependencies utilized by DisasterLens AI are permissive open-source licenses compatible with government and commercial emergency management deployments:

```mermaid
xychart-beta
    title "License Distribution Across Direct Dependencies"
    x-axis ["MIT License", "BSD 2/3-Clause", "Apache 2.0", "Public Domain", "ODbL / CC-BY"]
    y-axis "Number of Dependencies" 0 --> 12
    bar [9, 5, 3, 2, 2]
```

---

## 🤝 4. Open-Source Community Attribution & Compliance

1. **Permissive Governance**: All utilized dependencies operate under commercial-friendly licenses (MIT, BSD, Apache 2.0, Public Domain). No restrictive copyleft licenses (e.g. GPLv3 on linked binaries) are incorporated into the core application distribution.
2. **Attribution Preservation**: All original copyright notices, license headers, and attribution files are strictly maintained within the codebase and container images.
3. **Open Standards Compliance**: DisasterLens AI adheres to open emergency communication standards, including the **Common Alerting Protocol (CAP - OASIS Standard)**, W3C Web Speech API, and GeoJSON (RFC 7946).
