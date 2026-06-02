# AI_Route_Planner
Real-world AI pathfinding — Dijkstra vs A* on live OpenStreetMap data, visualized in the browser.

# 🗺️ AI Route Planner

> **Dijkstra's & A\* pathfinding algorithms on real-world city maps using live OpenStreetMap data.**

A full-stack web application that visually compares two classic AI search algorithms — Dijkstra's and A\* — running on actual road networks fetched from OpenStreetMap. Built with Flask, OSMnx, and Leaflet.js.

---

## ✨ Features

- 🔵 **Dijkstra's Algorithm** — guaranteed shortest path, exhaustive exploration
- 🟢 **A\* Algorithm** — heuristic-guided search, faster with comparable accuracy
- 🗺️ **Real Map Data** — pulls live road networks from OpenStreetMap via OSMnx
- 📍 **Click-to-Set** — click anywhere on the map to set origin and destination
- ⚖️ **Two Modes** — optimize by shortest distance *or* fastest travel time
- 📊 **Side-by-side Stats** — distance, travel time, nodes explored, execution time
- 📈 **Bar Chart Comparison** — visualizes how efficiently each algorithm searched
- ⚡ **Graph Caching** — map data is downloaded once and cached in memory

---

## 🖥️ Demo

| Metric | Dijkstra | A* |
|---|---|---|
| Route shown as | 🔵 Blue solid line | 🟢 Green dashed line |
| Strategy | Explores all nodes uniformly | Uses Haversine heuristic to guide search |
| Nodes explored | More | Fewer (typically 20–60% less) |
| Optimality | Always optimal | Optimal with admissible heuristic ✅ |

---

## 🚀 Quick Start

### 1. Clone the repository
```bash
git clone https://github.com/your-username/ai-route-planner.git
cd ai-route-planner
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the server
```bash
python app.py
```

### 4. Open in browser
```
http://localhost:5000
```

> ⏳ **First run:** The app downloads OSM road network data for your city (~15–30 seconds). All subsequent runs use the in-memory cache — instant.

---

## 🧭 How to Use

1. **Enter a city** in the City field (default: `Islamabad, Pakistan`)
2. **Choose optimization mode** — Shortest Distance or Fastest Time
3. **Set origin & destination** — either:
   - Type coordinates manually into the lat/lng fields, **or**
   - Click directly on the map (1st click = origin 📍, 2nd click = destination 🏁)
4. Hit **Find Route** and watch both algorithms race in real time

---

## 📁 Project Structure

```
AI Project/
├── app.py               ← Flask backend: algorithms, API routes, graph cache
├── requirements.txt     ← Python dependencies
├── README.md
├── templates/
│   └── index.html       ← Frontend: Leaflet map, UI, chart, results panel
└── cache/               ← Auto-generated OSM graph cache (JSON)
```

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | Serves the main web UI |
| `POST` | `/api/route` | Runs Dijkstra + A\* and returns both paths with stats |
| `GET` | `/api/geocode?q=place` | Geocodes a place name to lat/lng |
| `GET` | `/api/health` | Health check — returns `{ "ok": true }` |

### POST `/api/route` — Request Body
```json
{
  "city": "Islamabad, Pakistan",
  "origin": { "lat": 33.6844, "lng": 73.0479 },
  "destination": { "lat": 33.7294, "lng": 73.0931 },
  "weight": "length"
}
```
`weight` accepts `"length"` (shortest distance) or `"travel_time"` (fastest route).

### POST `/api/route` — Response
```json
{
  "dijkstra": {
    "found": true,
    "coords": [[33.68, 73.04], ...],
    "distance_km": 7.3,
    "travel_min": 14.2,
    "nodes_explored": 3821,
    "time_ms": 312.5
  },
  "astar": { ... },
  "snap": {
    "origin": [33.684, 73.048],
    "destination": [33.729, 73.093]
  }
}
```

---

## ⚙️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask, Flask-CORS |
| Algorithms | Custom Dijkstra & A\* (pure Python + `heapq`) |
| Map Data | OSMnx (OpenStreetMap), NetworkX |
| Frontend | HTML/CSS/JS, Leaflet.js |
| Heuristic | Haversine formula (great-circle distance) |

---

## 🧠 Algorithm Details

### Dijkstra's Algorithm
Explores nodes in order of cumulative cost from the source. Guarantees the optimal path but may explore many unnecessary nodes far from the destination.

```
Time Complexity:  O((V + E) log V)
Space Complexity: O(V)
Optimal:          ✅ Always
```

### A\* Algorithm
Extends Dijkstra by adding a heuristic `h(n)` — the straight-line (Haversine) distance to the destination. This guides the search toward the goal, dramatically reducing nodes explored.

```
Time Complexity:  O((V + E) log V)  — best case much better
Space Complexity: O(V)
Optimal:          ✅ Yes (Haversine is admissible — never overestimates)
Heuristic:        Haversine great-circle distance
```

---

## 📦 Dependencies

```
flask==3.0.3
flask-cors==4.0.1
osmnx==1.9.4
networkx==3.3
scipy==1.13.1
```

Install all with:
```bash
pip install -r requirements.txt
```

---

## 🗒️ Notes

- The app snaps your clicked coordinates to the **nearest road node** in the graph automatically.
- If origin and destination snap to the same node, the app will prompt you to choose points further apart.
- City graphs are cached **in memory** for the session — restarting the server clears the cache.
- The `cache/` folder stores downloaded OSM data as JSON so repeated server restarts are faster.

---

## 👤 Author

**Your Name**
BS Software Engineer (Syed Najam ul Hassan) — AI Subject Project
