# edge-anomaly-mesh

A distributed anomaly detection system that simulates cargo monitoring in supply chains. It classifies IoT sensor motion data (accelerometer/gyroscope at 50-100 Hz) into 4 motion types (IDLE, TERRESTRIAL, MARITIME, LIFT) and detects anomalies in real-time.

> **Note:** This is a skeleton codebase with extensive TODO comments. Most modules have scaffolding but incomplete implementations.

---

## Background & Motivation

### The Real-World Problem

Global supply chains move billions of packages annually through complex networks of warehouses, trucks, ships, and aircraft. During transit, cargo faces numerous risks:

- **Physical damage** from drops, impacts, or rough handling
- **Environmental exposure** to extreme temperatures, humidity, or vibration
- **Theft or tampering** during extended transit periods
- **Delays and misrouting** causing spoilage of time-sensitive goods
- **Equipment failures** in refrigeration units or handling machinery

Traditional monitoring relies on periodic checkpoints and manual inspections, which means problems are often discovered only after damage has occurred. By the time a damaged shipment reaches its destination, the cost has already been incurred—and determining where the damage happened becomes nearly impossible.

Real-time sensor-based monitoring with edge computing and anomaly detection offers a solution: continuous visibility into cargo conditions with immediate alerts when something goes wrong.

### Use Cases for Cargo/Package Monitoring Systems

**Pharmaceutical & Healthcare Logistics**
- Temperature-sensitive vaccines and medications require strict cold chain compliance
- Anomaly detection can identify refrigeration failures before product spoilage
- Regulatory requirements (FDA, WHO) mandate documented handling conditions

**High-Value Electronics & Manufacturing**
- Sensitive components (semiconductors, displays) are vulnerable to shock and vibration
- Early detection of rough handling enables rerouting or inspection before delivery
- Reduces costly returns and warranty claims

**Food & Perishables**
- Fresh produce, seafood, and frozen goods have narrow temperature tolerances
- Motion patterns can indicate improper storage (e.g., a pallet that should be stationary is moving)
- Contamination risks from handling anomalies

**E-Commerce & Last-Mile Delivery**
- High package volumes make manual inspection impractical
- Automated anomaly detection scales to millions of shipments
- Customer satisfaction depends on arrival condition

**Industrial & Heavy Equipment**
- Oversized cargo requires specialized handling
- Tilt, shock, and orientation monitoring prevents damage to machinery
- Insurance claims require documented handling evidence

### Why Anomaly Detection Matters in Logistics

**Proactive vs. Reactive**
Traditional logistics discovers problems at delivery. Anomaly detection shifts to real-time awareness, enabling intervention while cargo is still in transit.

**Cost Reduction**
- Damaged goods cost the logistics industry over $50 billion annually
- Early detection reduces claim disputes and speeds resolution
- Predictive maintenance of handling equipment prevents breakdowns

**Accountability & Transparency**
- Sensor data creates an immutable record of handling conditions
- Identifies exactly when and where anomalies occurred
- Enables data-driven carrier performance evaluation

**Scalability**
- Machine learning models can process millions of sensor readings per second
- Edge computing reduces bandwidth by filtering normal data locally
- Only anomalies and summaries need to reach central systems

**Regulatory Compliance**
- Industries like pharmaceuticals require chain-of-custody documentation
- Automated anomaly logging satisfies audit requirements
- Reduces manual paperwork and human error

### Target Audience & Intended Users

**Supply Chain & Logistics Professionals**
- Operations managers seeking visibility into cargo handling
- Quality assurance teams monitoring compliance
- Route planners optimizing for cargo safety

**Developers & Engineers**
- IoT/embedded systems developers building sensor networks
- ML engineers working on time-series anomaly detection
- Platform engineers designing distributed monitoring systems

**Researchers & Students**
- Those studying edge computing and mesh networks
- Machine learning practitioners exploring real-world classification problems
- Supply chain researchers modeling logistics networks

**Technology Evaluators**
- Companies assessing cargo monitoring solutions
- Consultants advising on logistics technology investments
- Startups exploring the smart logistics space

---

## Tech Stack

- **Python 3** - Core language
- **[Redis](https://redis.io/)** - Message broker for real-time sensor data streaming (pub/sub)
- **[PyTorch](https://pytorch.org/)** - Deep learning framework for motion classification
- **[SQLite](https://www.sqlite.org/)** - Database for storing inference results and anomaly events
- **[Tkinter](https://docs.python.org/3/library/tkinter.html)** - GUI library for the dashboard
- **[NumPy](https://numpy.org/) / [SciPy](https://scipy.org/)** - Numerical computing and signal processing

---

## Architecture

The project is organized into 4 modules connected via Redis pub/sub:

```
node-simulator  ──►  ml  ──►  database  ──►  ui
   (Team 1)       (Team 2)    (Team 3)     (Team 4)
```

**Inter-module communication:**
- Raw sensor data: `sensor:raw:{node_id}` channel
- Inference results: `inference:results:{node_id}` channel

### Module Overview

| Directory | Description |
|-----------|-------------|
| [node-simulator/](node-simulator/) | Sensor simulation and data generation |
| [ml/](ml/) | Motion classification and anomaly detection |
| [database/](database/) | SQLite persistence and queries |
| [ui/](ui/) | Tkinter dashboard for visualization |
| [scripts/](scripts/) | Redis pub/sub tools and data generation scripts |
| [tests/](tests/) | Pytest test suites |
| [data/](data/) | Generated training and simulation data |
| [models/](models/) | Saved ML model weights |

### Node Simulator (`node-simulator/`)
- `simulation.py` - Main entry point
- `src/` - Motion generators: `idle.py`, `terrestrial.py`, `maritime.py`, `lift.py`, `anomalies.py`
- `src/node.py`, `src/hub.py`, `src/route.py` - Network topology classes
- `nodeConfig.json` - Configuration

### Machine Learning (`ml/`)
- `train_classifier.py` - PyTorch MLP training (20 features → 64 → 32 → 4 classes)
- `feature_extraction.py` - Windowed feature engineering (RMS, peaks, variance, FFT)
- `redis_insteam.py`, `redis_outstream.py` - Redis pub/sub integration
- `data_pipeline.py` - Data loading and preprocessing
- `classifier/` - Model definitions

### Database (`database/`)
- `schema.py` - Table definitions (`inference_results`, `nodes`, `anomaly_events`)
- `queries.py` - Query functions
- `redis_listener.py` - Subscribes to inference results

### UI (`ui/`)
- Tkinter dashboard with tabs: Network, Anomalies, Analytics, Node Details

---

## The 4 Motion Classes

The system learns to classify movement into 4 categories:

1. **IDLE** - Cargo sitting stationary in a warehouse.
   - Device is completely still
   - Only gravity acts (9.81 m/s² downward)
   - Minimal noise/vibration
   - Example: Flat line with Z-axis near 9.81

2. **TERRESTRIAL** - Cargo in a truck/train moving on roads/rails.
   - Horizontal shaking from road bumps
   - Regular, periodic vibration pattern (2-5 Hz)
   - Less vertical movement than horizontal
   - Example: Varied movement, jagged to flat, random peaks across all axes (most peaks in X and Y)

3. **MARITIME** - Cargo on a ship in rough seas.
   - Chaotic 3D motion (all axes equally affected)
   - Random wave impacts (sudden spikes)
   - Non-periodic, unpredictable pattern
   - Example: Sine wave pattern, peaks in X and Y axes (if the ocean was a perfect sine wave)

4. **LIFT** - Cargo being lifted by a forklift or freight elevator
   - Vertical acceleration/deceleration
   - Clear 8-10 second cycle: up → hold → down → rest
   - Minimal horizontal movement
   - Example: Z-axis shows distinctive trapezoid shape

---

## Development Setup

```bash
# Install dependencies for each module
pip install -r ml/requirements.txt
pip install -r database/requirements.txt
pip install -r node-simulator/requirements.txt

# Start Redis via Docker (required for inter-module communication)
docker run --name redis-server -p 6379:6379 -d redis:latest

# Stop/start Redis
docker stop redis-server
docker start redis-server
```

---

## Common Commands

```bash
# Run sensor simulator
python node-simulator/simulation.py

# Generate training data
python scripts/generate_init_data.py --duration 30

# Train ML model
python ml/train_classifier.py
python ml/train_classifier.py --epochs 200 --batch-size 64 --learning-rate 0.0005

# Run all tests
pytest tests/

# Run specific test modules
pytest tests/test-data-engineering/
pytest tests/test-machine-learning/
pytest tests/test-databases/

# Run a single test file
pytest tests/test-machine-learning/test_feature_extraction.py
```

---

## Data Formats

**Raw Sensor Data** (node-simulator → ml via `sensor:raw:{node_id}`):
```json
{
  "m_type": "raw-data",
  "m_id": "node_001_12345",
  "event_id": "node_001_2026-01-22T18:52:14.818400",
  "node_id": "node_001",
  "timestamp": "2026-01-22T18:52:14.818400",
  "accel_mss": {"x": 0.05, "y": 0.02, "z": 9.81},
  "gyro_rads": {"x": 0.01, "y": 0.01, "z": 0.01},
  "meta": {"sample_rate_hz": 50, "battery_pct": 95, "sim_mode": "IDLE", "sim_anomaly": false}
}
```

**Inference Output** (ml → database via `inference:results:{node_id}`):
```json
{
  "m_type": "inference-output",
  "m_id": "ml_00001",
  "event_id": "node_001_2026-01-22T18:52:14.818400",
  "node_id": "node_001",
  "timestamp": "2026-01-22T18:52:14.818400",
  "classification": "IDLE",
  "confidence": 0.95,
  "is_anomaly": false,
  "anomaly_score": 0.12
}
```

---

## Redis Pub/Sub Testing

```bash
# Monitor all Redis activity (useful for debugging)
docker exec -it redis-server redis-cli monitor

# List active pub/sub channels
docker exec -it redis-server redis-cli pubsub channels

# Manual publish/subscribe for testing
cd scripts
python redis_sub.py sensor:raw:node_001    # Terminal 1: subscribe
python redis_pub.py sensor:raw:node_001    # Terminal 2: publish
```

## Key Constraints

- **Motion classes:** `IDLE`, `TERRESTRIAL`, `MARITIME`, `LIFT`, `UNKNOWN` (always uppercase)
- **Scores:** `anomaly_score` and `confidence` must be in range [0.0, 1.0]
- **Sample rate:** 50-100 Hz (default 50)
- **Timestamps:** Must increase monotonically; use ISO 8601 with microseconds
- **Database:** Queries must respond in < 500ms
- **Messaging:** Handle out-of-order/duplicate messages gracefully

### ID Formats
- `node_id`: `node_{number}` (e.g., `node_001`)
- `hub_id`: `hub_{city}_{number}` (e.g., `hub_nyc_01`)
- `event_id`: `{node_id}_{timestamp}` (e.g., `node_001_2026-01-22T18:52:14.818400`)
