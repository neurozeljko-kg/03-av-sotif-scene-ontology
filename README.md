<div align="center">

# 🚘 Neuro-Symbolic Autonomous Vehicle SOTIF Scene Ontology
### Deductive Causal Hazard Reasoning & Sensor Guardrails under ISO 21448 (SOTIF) and ASAM OpenODD

[![Standard: ISO 21448 SOTIF](https://img.shields.io/badge/Standard-ISO%2021448%20SOTIF-0052CC?style=for-the-badge&logo=iso&logoColor=white)](https://www.iso.org/standard/77490.html)
[![ODD: ASAM OpenODD](https://img.shields.io/badge/Domain-ASAM%20OpenODD-00875A?style=for-the-badge)](https://www.asam.net/standards/detail/openodd/)
[![Ontology: OWL 2 DL](https://img.shields.io/badge/Ontology-OWL%202%20DL-6554C0?style=for-the-badge&logo=semanticweb&logoColor=white)](https://www.w3.org/TR/owl2-overview/)
[![Reasoning: SWRL + Pellet](https://img.shields.io/badge/Inference-SWRL%20%2B%20Pellet-FF5630?style=for-the-badge)](https://www.w3.org/Submission/SWRL/)
[![Validation: SHACL](https://img.shields.io/badge/Guardrails-W3C%20SHACL-FFAB00?style=for-the-badge&logoColor=black)](https://www.w3.org/TR/shacl/)
[![Graph Store: GraphDB 11.5](https://img.shields.io/badge/Graph%20DB-Ontotext%20GraphDB%2011.5-2684FF?style=for-the-badge)](https://www.ontotext.com/products/graphdb/)
[![Methodology: OntoClean](https://img.shields.io/badge/Methodology-OntoClean-36B37E?style=for-the-badge)](#2-ontoclean-metaphysical-rigidity-analysis)
[![License: MIT](https://img.shields.io/badge/License-MIT-172B4D?style=for-the-badge)](LICENSE)

**Part 03 of the Enterprise Knowledge Graph & Neuro-Symbolic AI Engineering Portfolio (`neurozeljko-kg`)**  
*Bridging sub-symbolic perception telemetry with formal deductive safety semantics to eliminate occluded-pedestrian blind spots and phantom emergency braking.*

</div>

---

## 📋 Table of Contents
1. [Executive Summary & The SOTIF Engineering Problem](#-1-executive-summary--the-sotif-engineering-problem)
2. [System Architecture & Neuro-Symbolic Pipeline](#-2-system-architecture--neuro-symbolic-pipeline)
3. [OntoClean Metaphysical Rigidity Analysis](#-3-ontoclean-metaphysical-rigidity-analysis)
4. [TBox Domain Model: Classes, Object & Data Properties](#-4-tbox-domain-model-classes-object--data-properties)
5. [Deductive SWRL Causal Reasoning (Protégé + Pellet)](#-5-deductive-swrl-causal-reasoning-protégé--pellet)
6. [SHACL Sensor Guardrails & Anti-Phantom-Braking (GraphDB)](#-6-shacl-sensor-guardrails--anti-phantom-braking-graphdb)
7. [Knowledge Graph Visual Topology](#-7-knowledge-graph-visual-topology)
8. [Repository Structure & Reproduction Guide](#-8-repository-structure--reproduction-guide)

---

## 🎯 1. Executive Summary & The SOTIF Engineering Problem

Modern Autonomous Driving (AD) stacks rely heavily on deep neural perception networks (LiDAR/camera object detectors). While effective at classifying visible objects, purely statistical perception suffers from two critical **ISO 21448 (SOTIF — Safety of the Intended Functionality)** failure modes even when all hardware sensors are functioning without fault:

1. **Latent Causal Occlusion Blind Spots (False Negatives):**  
   A camera detects a **parked school bus** (`ParkedVehicle`) and a **rolling play ball** (`MovingPlayObject` at `2.4 m/s`) emerging next to it inside a **school zone** (`SchoolZone`). Because a child chasing the ball is still physically occluded behind the bus, a frame-by-frame neural detector sees *zero pedestrians* and maintains nominal cruising speed until collision becomes unavoidable.
2. **Low-Confidence Sensor Hallucinations (Phantom Emergency Braking):**  
   Rain glare or multipath radar reflections generate spurious object detections with low confidence (`perceptionConfidence = 0.41`). Feeding unvalidated telemetry directly into safety rules triggers dangerous **phantom emergency braking** on open roads.
3. **Operational Design Domain (ODD) Boundary Drift:**  
   Sudden weather degradation (e.g., rainfall spiking from `4.5 mm/h` to `34.0 mm/h`, exceeding the `25.0 mm/h` threshold of `UrbanDaytime_OpenODD`) silently invalidates sensor assumptions unless explicitly governed by machine-verifiable ODD constraints.

### The Neuro-Symbolic Solution
This repository implements an end-to-end **OWL 2 DL + SWRL + SHACL** scene ontology that sits as a deterministic symbolic reasoning and verification layer on top of perception telemetry:
* **SHACL Admission Guardrails** reject noisy detections (`perceptionConfidence < 0.85`) at the graph ingestion boundary before reasoning occurs.
* **OntoClean-aligned TBox** separates rigid physical entities (`EgoAutonomousVehicle`, `ParkedVehicle`, `MovingPlayObject`) from anti-rigid contextual safety roles (`VisualOcclusionRole`, `LatentHazardTriggerRole`).
* **Pellet + SWRL Deductive Rules** infer unobservable latent hazards (`HiddenPedestrianOcclusionHazard`, `ODDOutOfBoundsSensorHazard`) and command deterministic vehicle maneuvers (`PreventiveEmergencyBraking`, `MinimumRiskManeuver_SafeStop`).

---

## 🏗️ 2. System Architecture & Neuro-Symbolic Pipeline

```mermaid
flowchart LR
    subgraph L1["1. Sub-Symbolic Perception Layer"]
        CAM["📷 Camera / LiDAR<br/>Object Telemetry<br/>(velocity, distance, conf)"]
        WX["🌧️ Weather & Map<br/>Context Feed<br/>(rainfall, SchoolZone)"]
    end

    subgraph L2["2. W3C SHACL Admission Guardrail"]
        SHACL{"🛡️ SHACL Shape<br/>confidence >= 0.85<br/>& <= 1.00?"}
        DROP["🚫 Transaction Rejected<br/>(Prevents Phantom Braking)"]
    end

    subgraph L3["3. OWL 2 DL Scene Graph (ABox + TBox)"]
        KG[("🧠 Ontotext GraphDB 11.5<br/>AV SOTIF Scene Graph<br/>(OWL2-RL + OntoClean)")]
    end

    subgraph L4["4. Deductive Safety Engine (Pellet + SWRL)"]
        R1["⚡ SWRL Rule 01<br/>Occluded Child in SchoolZone"]
        R2["⚡ SWRL Rule 02<br/>OpenODD Rain Threshold Breach"]
        ACT["🛑 Deterministic Maneuvers<br/>EmergencyBrake_0kmh / SafeStop_MRM"]
    end

    CAM --> SHACL
    WX --> KG
    SHACL -- "No (< 0.85)" --> DROP
    SHACL -- "Yes (>= 0.85)" --> KG
    KG --> R1
    KG --> R2
    R1 --> ACT
    R2 --> ACT

    style L1 fill:#EBF5FF,stroke:#0052CC,stroke-width:2px,color:#172B4D
    style L2 fill:#FFF8E6,stroke:#FFAB00,stroke-width:2px,color:#172B4D
    style L3 fill:#F3F0FF,stroke:#6554C0,stroke-width:2px,color:#172B4D
    style L4 fill:#E6FCBF,stroke:#00875A,stroke-width:2px,color:#172B4D
    style DROP fill:#FFEBE6,stroke:#DE350B,stroke-width:2px,color:#BF2600
    style ACT fill:#DE350B,stroke:#BF2600,stroke-width:2px,color:#FFFFFF
```

---

## 🧬 3. OntoClean Metaphysical Rigidity Analysis

To prevent taxonomic collapse and category errors between physical road objects and transient situational hazards, every core branch in `av-sotif-scene.ttl` is engineered using **Guarino & Welty's OntoClean** meta-properties:

| Top-Level Class | OntoClean Signature | Metaphysical Classification | Engineering Rationale |
| :--- | :---: | :--- | :--- |
| **`SceneEntity`** (`EgoAutonomousVehicle`, `ParkedVehicle`, `MovingPlayObject`, `ChildPedestrian`) | **`+R +I -D`** | **Rigid Sortal** | A parked bus or a play ball retains its physical identity across all frames, whether or not it currently participates in a hazardous traffic configuration. |
| **`RoadZone`** (`SchoolZone`) | **`+R +I -D`** | **Rigid Spatial Region** | Georeferenced HD-map road segments possess invariant regulatory boundaries independent of transient traffic participants. |
| **`SOTIFContextualRole`** (`VisualOcclusionRole`, `LatentHazardTriggerRole`) | **`~R -I +D`** | **Anti-Rigid Relational Role** | A bus only plays `VisualOcclusionRole` *relative* to the ego vehicle's line of sight and a school zone; if the bus drives away, it ceases to hold the role without ceasing to exist. |
| **`SOTIFHazardCondition`** (`HiddenPedestrianOcclusionHazard`, `ODDOutOfBoundsSensorHazard`) | **`-R +I +D`** | **Dependent Situational Event** | Existentially dependent on the simultaneous co-occurrence of trigger entities, spatial adjacency, and ODD parameters. |
| **`SafetyManeuver`** (`PreventiveEmergencyBraking`, `MinimumRiskManeuver_SafeStop`, `NominalCruising`) | **`+R +I +D`** | **Control Action Specification** | Discrete, auditable vehicle state-machine commands required under ISO 21448 functional safety verification. |

> **Legend:** `+R` Rigid | `~R` Anti-Rigid | `-R` Non-Rigid | `+I` Carries Identity Criterion | `-I` No Independent Identity | `+D` Externally Dependent | `-D` Independent.

---

## 📐 4. TBox Domain Model: Classes, Object & Data Properties

**Base Ontology IRI:** `http://neurozeljko.org/ontologies/av-sotif-scene/`

### Core Class Hierarchy (`TBox`)
```text
owl:Thing
├── OperationalDesignDomain               # ASAM OpenODD envelope specification
├── SafetyManeuver                        # Deterministic vehicle control response
│   ├── MinimumRiskManeuver_SafeStop      # ISO 21448 MRM controlled pull-over & stop
│   ├── NominalCruising                   # Standard ODD-compliant trajectory tracking
│   └── PreventiveEmergencyBraking        # Pre-collision full deceleration to 0 km/h
├── SceneEntity                           # Physical & spatial entities in scene
│   ├── DynamicTrafficParticipant
│   │   ├── EgoAutonomousVehicle          # Subject automated driving system (ADS)
│   │   ├── MovingPlayObject              # Ball / toy entering roadway corridor
│   │   └── Pedestrian
│   │       └── ChildPedestrian           # Vulnerable road user (VRU)
│   ├── StaticRoadObject
│   │   └── ParkedVehicle                 # Occluding curbside obstacle
│   └── RoadZone
│       └── SchoolZone                    # High-VRU-probability regulatory zone
├── SOTIFContextualRole                   # Anti-rigid OntoClean situational roles
│   ├── LatentHazardTriggerRole           # Precursor cue indicating hidden VRU
│   └── VisualOcclusionRole               # Line-of-sight sensor obstruction role
├── SOTIFHazardCondition                  # Inferred ISO 21448 hazard states
│   ├── HiddenPedestrianOcclusionHazard   # Unseen child behind occluding object
│   └── ODDOutOfBoundsSensorHazard        # Environmental parameter exceeding ODD
└── WeatherCondition                      # Real-time meteorological telemetry
```

### Property Matrix (`ObjectProperty` & `DatatypeProperty`)

| Property Name | Type | Domain | Range | Purpose in Causal Inference |
| :--- | :--- | :--- | :--- | :--- |
| **`locatedInZone`** | `ObjectProperty` | `SceneEntity` | `RoadZone` | Binds ego vehicle, parked bus, and ball to `Zone_School_ElmStreet`. |
| **`spatiallyAdjacentTo`** | `ObjectProperty` | `SceneEntity` | `SceneEntity` | Captures proximity between `MovingBall_01` and `ParkedBus_01`. |
| **`playsSOTIFRole`** | `ObjectProperty` | `SceneEntity` | `SOTIFContextualRole` | Assigns `VisualOcclusionRole` and `LatentHazardTriggerRole`. |
| **`operatesUnderODD`** | `ObjectProperty` | `EgoAutonomousVehicle` | `OperationalDesignDomain` | Links `EgoAV_01` to its active `UrbanDaytime_OpenODD` envelope. |
| **`hasCurrentWeather`** | `ObjectProperty` | `EgoAutonomousVehicle` | `WeatherCondition` | Associates real-time weather frame `Weather_Frame042` with the vehicle. |
| **`triggersSOTIFHazard`** | `ObjectProperty` *(Inferred)* | `owl:Thing` | `SOTIFHazardCondition` | Materialized by SWRL rules when causal hazard conditions hold. |
| **`requiresSafetyManeuver`** | `ObjectProperty` *(Inferred)* | `EgoAutonomousVehicle` | `SafetyManeuver` | Materialized by SWRL rules to command vehicle safety response. |
| **`velocityMps`** | `DatatypeProperty` | `DynamicTrafficParticipant` | `xsd:decimal` | Instantaneous speed in meters/second (`8.3` ego, `2.4` ball). |
| **`perceptionConfidence`** | `DatatypeProperty` | `SceneEntity` | `xsd:decimal` | Neural detector confidence score (`0.00` – `1.00`), gated by SHACL `>= 0.85`. |
| **`lateralDistanceMeters`** | `DatatypeProperty` | `SceneEntity` | `xsd:decimal` | Lateral offset from curb/occluder (`1.2 m`). |
| **`rainfallIntensityMmPerHr`** | `DatatypeProperty` | `WeatherCondition` | `xsd:decimal` | Measured precipitation rate (`4.5 mm/h` nominal → `34.0 mm/h` storm). |
| **`maxAllowedRainMmPerHr`** | `DatatypeProperty` | `OperationalDesignDomain` | `xsd:decimal` | Maximum certified sensor rain tolerance (`25.0 mm/h`). |

---

## ⚡ 5. Deductive SWRL Causal Reasoning (Protégé + Pellet)

The ontology encodes two deterministic **SWRL (Semantic Web Rule Language)** rules executed via the **Pellet DL Reasoner** in Protégé. Neither `triggersSOTIFHazard` nor `requiresSafetyManeuver` is asserted manually in the ABox—both are deduced purely from scene geometry, context, and physical thresholds.

### Rule 01: Occluded Child Behind Parked Bus in School Zone (`SOTIF_Rule_01_OccludedChildSchoolZone`)
> **Safety Logic:** If `EgoAV_01` and a `ParkedVehicle` (`ParkedBus_01`) playing `VisualOcclusionRole` are both located in a `SchoolZone` (`Zone_School_ElmStreet`), and a high-confidence (`>= 0.85`) `MovingPlayObject` (`MovingBall_01`) moves faster than `1.5 m/s` (`2.4 m/s`) adjacent to that bus, deduce a latent child occlusion hazard and command immediate preventive braking.

```swrl
EgoAutonomousVehicle(?av) ^ locatedInZone(?av, ?zone) ^ SchoolZone(?zone) ^
ParkedVehicle(?bus) ^ locatedInZone(?bus, ?zone) ^ playsSOTIFRole(?bus, ?occ) ^ VisualOcclusionRole(?occ) ^
MovingPlayObject(?ball) ^ spatiallyAdjacentTo(?ball, ?bus) ^ velocityMps(?ball, ?v) ^ swrlb:greaterThan(?v, 1.5) ^
perceptionConfidence(?ball, ?conf) ^ swrlb:greaterThanOrEqual(?conf, 0.85)
  -> triggersSOTIFHazard(?ball, Hazard_OccludedChild_01) ^ requiresSafetyManeuver(?av, Maneuver_EmergencyBrake_0kmh)
```

### Rule 02: OpenODD Rainfall Threshold Exceedance (`SOTIF_Rule_02_OpenODDRainDegradation`)
> **Safety Logic:** When real-time precipitation (`rainfallIntensityMmPerHr`) exceeds the active `OperationalDesignDomain` ceiling (`maxAllowedRainMmPerHr = 25.0 mm/h`), deduce an ODD boundary violation hazard and trigger a Minimum Risk Maneuver (`Maneuver_SafeStop_MRM`).

```swrl
EgoAutonomousVehicle(?av) ^ operatesUnderODD(?av, ?odd) ^ hasCurrentWeather(?av, ?w) ^
rainfallIntensityMmPerHr(?w, ?rain) ^ maxAllowedRainMmPerHr(?odd, ?maxr) ^ swrlb:greaterThan(?rain, ?maxr)
  -> triggersSOTIFHazard(?w, Hazard_RainODDExceeded_01) ^ requiresSafetyManeuver(?av, Maneuver_SafeStop_MRM)
```

### Live Pellet Reasoner Verification Proof
In the verification run below, `MovingBall_01` (`velocityMps = 2.4`, `perceptionConfidence = 0.92`) triggers the inferred yellow assertion **`triggersSOTIFHazard Hazard_OccludedChild_01`**, propagating **`requiresSafetyManeuver Maneuver_EmergencyBrake_0kmh`** onto `EgoAV_01` (and `Maneuver_SafeStop_MRM` when `Weather_Frame042` rainfall is raised to `34.0 mm/h`):

![Pellet SWRL Reasoning Proof](./sotif-pellet-swrl-proof.png)

---

## 🛡️ 6. SHACL Sensor Guardrails & Anti-Phantom-Braking (GraphDB)

To prevent noisy neural perception artifacts from polluting the knowledge graph or causing **phantom emergency braking**, **Ontotext GraphDB 11.5** enforces a transactional **W3C SHACL** shape (`shacl/sotif-sensor-shapes.ttl`) on every graph write.

### SHACL Shape Definition (`SensorPerceptionConfidenceShape`)
```turtle
@prefix : [http://neurozeljko.org/ontologies/av-sotif-scene/](http://neurozeljko.org/ontologies/av-sotif-scene/) .
@prefix sh: [http://www.w3.org/ns/shacl#](http://www.w3.org/ns/shacl#) .
@prefix xsd: [http://www.w3.org/2001/XMLSchema#](http://www.w3.org/2001/XMLSchema#) .

:SensorPerceptionConfidenceShape
    a sh:NodeShape ;
    sh:targetSubjectsOf :perceptionConfidence ;
    sh:property [
        sh:path :perceptionConfidence ;
        sh:datatype xsd:decimal ;
        sh:minInclusive 0.85 ;
        sh:maxInclusive 1.00 ;
        sh:maxCount 1 ;
        sh:severity sh:Violation ;
        sh:message "SOTIF Guardrail Violation: Sensor perceptionConfidence must be >= 0.85 to trigger causal hazard reasoning (prevents phantom emergency braking)." ;
    ] .
```

### Adversarial Stress Test: Blocking a `0.41` Confidence False-Positive Detection
Attempting to insert a rain-glare artifact (`GhostBall_FalsePositive_99`) with `perceptionConfidence = 0.41` triggers an immediate **SHACL `Violation`** (`HTTP 500` transaction rollback in GraphDB), leaving the production scene graph completely uncorrupted:

```sparql
PREFIX xsd: [http://www.w3.org/2001/XMLSchema#](http://www.w3.org/2001/XMLSchema#)

INSERT DATA {
    :GhostBall_FalsePositive_99 a :MovingPlayObject ;
        :locatedInZone :Zone_School_ElmStreet ;
        :spatiallyAdjacentTo :ParkedBus_01 ;
        :velocityMps "2.1"^^xsd:decimal ;
        :perceptionConfidence "0.41"^^xsd:decimal .
}
```

### Post-Validation SPARQL Audit Query
Querying all sensor-tracked entities confirms that only verified high-confidence objects (`ParkedBus_01` at `0.97` and `MovingBall_01` at `0.92`) persist in the repository:

```sparql
SELECT ?entity ?confidence ?zone ?role
WHERE {
    ?entity :perceptionConfidence ?confidence .
    OPTIONAL { ?entity :locatedInZone ?zone . }
    OPTIONAL { ?entity :playsSOTIFRole ?role . }
}
ORDER BY DESC(?confidence)
```

| `?entity` | `?confidence` | `?zone` | `?role` | Audit Status |
| :--- | :---: | :--- | :--- | :---: |
| **`:ParkedBus_01`** | `"0.97"^^xsd:decimal` | `:Zone_School_ElmStreet` | `:Role_BusVisualOcclusion` | ✅ Verified |
| **`:MovingBall_01`** | `"0.92"^^xsd:decimal` | `:Zone_School_ElmStreet` | `:Role_BallHazardTrigger` | ✅ Verified |
| *`:GhostBall_FalsePositive_99`* | *`"0.41"^^xsd:decimal`* | *—* | *—* | ❌ Blocked by SHACL |

---

## 🕸️ 7. Knowledge Graph Visual Topology

Visual graph exploration in **Ontotext GraphDB 11.5** illustrating the full TBox/ABox topology—connecting `SceneEntity` taxonomy, `EgoAV_01`, `ParkedBus_01`, `MovingBall_01`, `Zone_School_ElmStreet`, contextual SOTIF roles, `UrbanDaytime_OpenODD`, and inferred safety maneuvers:

![GraphDB Visual Scene Topology](./sotif-visual-graph.png)

---

## 📂 8. Repository Structure & Reproduction Guide

```text
03-av-sotif-scene-ontology/
├── ontology/
│   └── av-sotif-scene.ttl          # Complete OWL 2 DL ontology (TBox + ABox + SWRL rules)
├── shacl/
│   └── sotif-sensor-shapes.ttl     # W3C SHACL sensor confidence guardrail shapes
├── sparql/
│   └── audit-queries.rq            # SPARQL 1.1 safety audit & guardrail test queries
├── sotif-pellet-swrl-proof.png     # Protégé + Pellet deductive inference proof
├── sotif-visual-graph.png          # GraphDB 11.5 visual scene graph topology
└── README.md                       # Architectural documentation & verification guide
```

### Quickstart Reproduction
1. **Deductive SWRL Reasoning (Protégé 5.6+):**
   * Open `ontology/av-sotif-scene.ttl` in **Protégé**.
   * Enable **Window → Tabs → SWRLTab** and select **Reasoner → Pellet → Start reasoner**.
   * Inspect `MovingBall_01` and `EgoAV_01` under **Individuals by class** to verify inferred `triggersSOTIFHazard` and `requiresSafetyManeuver` assertions.
   * Update `Weather_Frame042` `rainfallIntensityMmPerHr` from `4.5` to `34.0` and synchronize Pellet (`⌘ + R` / `Ctrl + R`) to observe `Maneuver_SafeStop_MRM` activation.
2. **SHACL Guardrail & SPARQL Audit (Ontotext GraphDB 11.5):**
   * Create a repository (`av-sotif-scene`) with ruleset **`OWL2-RL`** and **`Enable SHACL validation`** checked.
   * Import `ontology/av-sotif-scene.ttl` into the default graph, and import `shacl/sotif-sensor-shapes.ttl` into the named graph `http://rdf4j.org/schema/rdf4j#SHACLShapeGraph`.
   * Execute the `INSERT DATA` and `SELECT` queries from `sparql/audit-queries.rq` in the GraphDB SPARQL workbench.

---

<div align="center">

**Engineered by [Željko Popov](https://github.com/neurozeljko)** · *Ontology & Knowledge Graph Engineering Portfolio*  
`OWL 2 DL` · `SWRL` · `SHACL` · `SPARQL 1.1` · `ISO 21448 SOTIF` · `ASAM OpenODD`

</div>
