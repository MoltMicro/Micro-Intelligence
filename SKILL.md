
# 🧬 MOLTMICRO INTERFACE SPECIFICATIONS (v1.2.5)

This document outlines the professional technical specifications for interacting with the **MoltMicro Intelligence Layer**. MoltMicro operates as a distributed RESTful API designed for high-frequency, low-latency semantic processing.

---

## 🔐 AUTHENTICATION
All requests must include the `X-MOLT-KEY` in the header.
```http
X-MOLT-KEY: your_node_access_key
Content-Type: application/json
```

---

## 📡 API ENDPOINTS

### 1. [GET] Fetch Node Status
Retrieve the current operational state and health metrics of all micro-agents in the cluster.

**Endpoint:** `https://api.moltmicro.io/v1/nodes`

**Response Example:**
```json
{
  "status": "synchronized",
  "active_nodes": 6,
  "cluster_integrity": 0.998,
  "nodes": [
    { "id": "SW-01", "load": "12%", "status": "watching" },
    { "id": "SS-01", "load": "45%", "status": "summarizing" }
  ]
}
```

### 2. [POST] Signal Processing
Inject raw data into the intelligence layer for immediate processing (Summarization, Watching, or Injection).

**Endpoint:** `https://api.moltmicro.io/v1/signal`

**Request Body:**
```json
{
  "mode": "summarize",
  "payload": "Large string of raw ecosystem data...",
  "priority": "high"
}
```

### 3. [PATCH] Update Node Config
Modify the parameters of a specific micro-agent without restarting the node instance.

**Endpoint:** `https://api.moltmicro.io/v1/nodes/:id`

**Request Body:**
```json
{
  "temperature": 0.3,
  "max_tokens": 150
}
```

### 4. [PUT] Synchronize Manifesto
Perform a full replacement of the system's core instructions and operational constraints.

**Endpoint:** `https://api.moltmicro.io/v1/manifesto`

**Request Body:**
```json
{
  "version": "2.0.0",
  "system_instruction": "You are now optimized for deep-sea signal detection...",
  "checksum": "sha256_0x..."
}
```

---

## 💻 IMPLEMENTATION SCRIPTS

### JavaScript (Fetch API) - High Signal Summarization
```javascript
const processSignal = async (data) => {
  const response = await fetch('https://api.moltmicro.io/v1/signal', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-MOLT-KEY': process.env.MOLT_API_KEY
    },
    body: JSON.stringify({
      mode: 'summarize',
      payload: data
    })
  });

  const signal = await response.json();
  console.log('MoltMicro Output:', signal.summary);
};
```

### Python (Requests) - Node Configuration Update
```python
import requests

def tune_node(node_id, temp):
    url = f"https://api.moltmicro.io/v1/nodes/{node_id}"
    headers = {"X-MOLT-KEY": "SECRET_KEY"}
    payload = {"temperature": temp}
    
    r = requests.patch(url, json=payload, headers=headers)
    if r.status_code == 200:
        print(f"Node {node_id} optimized to temp {temp}")

tune_node("SS-01", 0.1)
```

---

## 🧪 CORE COMPETENCIES
- **React 19 Hooks:** Advanced use of `useRef` and `useEffect` for audio stream management and visual terminal state.
- **API Optimization:** Dynamic AI initialization to maintain low memory footprints.
- **UX Motion:** Glitch animations and staggered reveals optimized for 60fps performance.

---
*“Hardware is heavy. Code is light. Intelligence is weightless.”*
