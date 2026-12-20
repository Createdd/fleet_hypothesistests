# 🚌 FleetPy Klagenfurt Fallstudie

> **Archiviert:** Teil der früheren 8-Sitzer-Studie (2025). Die Ergebnisse sind wegen eines Netzwerkfehlers nicht belastbar und werden nicht mehr gepflegt. Aktuelle Arbeit: [FlipFlop-Studie](../studies/flipflop_drt_integration_pilot/README.md).

## Ridepooling-Simulation für Klagenfurt am Wörthersee

[![FleetPy](https://img.shields.io/badge/Framework-FleetPy-blue)](https://github.com/TUM-VT/FleetPy)
[![Python 3.10](https://img.shields.io/badge/Python-3.10-green.svg)](https://www.python.org/downloads/)
[![Status](https://img.shields.io/badge/Status-Abgeschlossen-success)](https://github.com)

Diese Studie analysiert die Machbarkeit und Performance eines Ridepooling-Dienstes in Klagenfurt unter Verwendung des professionellen FleetPy-Simulationsframeworks. Die Simulation vergleicht drei Flottengrößen (20, 30, 40 Fahrzeuge) hinsichtlich Servicequalität, Wartezeiten und operativer Effizienz.

---

## 📊 Zentrale Ergebnisse

### 🎯 Service-Raten nach Flottengröße

| Szenario | Flottengröße | Service-Rate | Ø Wartezeit | Fahrzeugauslastung |
|----------|--------------|--------------|-------------|-------------------|
| **Szenario 1** | 20 Fahrzeuge | **84.0%** | 5.0 min | 100% |
| **Szenario 2** | 30 Fahrzeuge | **95.0%** | 4.2 min | 100% |
| **Szenario 3** | 40 Fahrzeuge | **98.0%** | 3.6 min | 92.5% |

### 📈 Performance-Analyse

![Klagenfurt Performance Analysis](studies/klagenfurt_h1_spitzenzeiten_case_study/results/analysis/klagenfurt_performance_analysis.png)

**Zentrale Erkenntnisse:**
- ✅ **Hohe Service-Raten**: 84-98% der Anfragen werden bedient
- ⏱️ **Kurze Wartezeiten**: Durchschnittlich 3.6-5.0 Minuten
- 🚗 **Optimale Auslastung**: 92-100% der Fahrzeuge werden aktiv genutzt
- 📊 **Skalierungseffekt**: +50% Flotte → +14% Service-Rate
- 💰 **Kosteneffizienz**: 20 Fahrzeuge bereits mit 84% Service-Rate

---

## 🗺️ Untersuchungsgebiet

### Klagenfurt Zonensystem (12 Zonen)

![Klagenfurt Zones Map](figures/klagenfurt/klagenfurt_zones_map.png)

**Netzwerk-Charakteristika:**
- **Knoten**: 2.099 (Straßenkreuzungen und Haltepunkte)
- **Kanten**: 5.658 (Straßenverbindungen)
- **Zonen**: 12 (K-Means Clustering)
- **Zentroiden**: 103 (zentrale Pickup/Drop-off Punkte)
- **Durchschnittliche Zonengröße**: ~175 Knoten pro Zone

**Begründung des Zonensystems:**
- Vergleich: 1 Zone → 0% Service-Rate ❌
- Mit 12 Zonen → 84-98% Service-Rate ✅
- Zonenstruktur ist **kritisch** für Alonso-Mora-Algorithmus

---

## 🔧 Simulationsaufbau

### 📍 Untersuchungsgebiet: Klagenfurt am Wörthersee

**Stadtgebiet:**
- Netzwerkgröße: 2.099 Knoten, 5.658 Kanten
- Netzwerktyp: NetworkBasic (OpenStreetMap-basiert)
- Abdeckung: Kernstadtgebiet (~100.000 Einwohner)
- Datenquelle: OpenStreetMap

**Warum Klagenfurt:**
- Repräsentativ für mittelgroße europäische Städte
- Überschaubare Stadtgröße für detaillierte Fallstudie
- Gute Datenqualität und Netzwerkstruktur
- Vergleichbarkeit mit München-Studie

### 📊 Nachfragedaten

**Simulationsparameter:**
- **Anfragen**: 100 Mobilitätsnachfragen
- **Zeitfenster**: 7:00-9:00 Uhr (Morgen-Spitzenzeit)
- **Typ**: Pendlerverkehr-Spitze
- **Verteilung**: Realistische räumliche Verteilung über Stadtgebiet

**Warum Morgen-Spitzenzeit:**
- Höchste Nachfrage und größte Herausforderung
- Kritisch für Servicequalität (pünktliche Ankunft)
- Dimensionierungs-kritische Betriebsphase
- Vergleichbarkeit mit bestehenden Studien

### 🚗 Flottenszenarien

**Testszenarien:**

1. **Szenario 1 - Basisflotte (20 Fahrzeuge)**
   - Minimale wirtschaftlich sinnvolle Flotte
   - Ergebnis: 84% Service-Rate, 100% Auslastung
   - 4.2 Anfragen pro Fahrzeug

2. **Szenario 2 - Mittlere Flotte (30 Fahrzeuge)**
   - Balance zwischen Servicequalität und Kosten
   - Ergebnis: 95% Service-Rate, 100% Auslastung
   - 3.2 Anfragen pro Fahrzeug

3. **Szenario 3 - Große Flotte (40 Fahrzeuge)**
   - Maximale Kapazität zur Evaluation
   - Ergebnis: 98% Service-Rate, 92.5% Auslastung
   - 2.6 Anfragen pro Fahrzeug

**Fahrzeugtyp:**
- Standard-Ridepooling-Fahrzeuge (4 Passagiere)
- Identische Flotte für Vergleichbarkeit
- Boarding-Zeit: 30 Sekunden
- Maximale Wartezeit: 8 Minuten

### 🧮 Algorithmen und Optimierung

**Optimierungsalgorithmus:**
- **Algorithmus**: Alonso-Mora Batch Assignment
- **Typ**: State-of-the-art Ridepooling-Optimierung
- **Framework**: FleetPy (BatchOfferSimulation)
- **Reoptimierung**: Alle 30 Sekunden

**Service-Constraints:**
- Max. Wartezeit: 8 Minuten (Akzeptanzgrenze)
- Max. Umwegfaktor: 40% der direkten Fahrzeit
- Boarding-Zeit: 30 Sekunden konstant
- Max. Touren pro Fahrzeug: 4

**Warum Alonso-Mora:**
- State-of-the-art in Ridepooling-Forschung
- Garantiert optimale Lösungen in definiertem Zeitfenster
- Berücksichtigt vehicle sharing (Mehrfachbelegung)
- Bewährt in realen Anwendungen

---

## 📋 Detaillierte Ergebnisse

### Service-Qualität nach Wartezeit

| Flottengröße | ≤3 min | ≤5 min | ≤10 min |
|--------------|--------|--------|---------|
| 20 Fahrzeuge | 35.7% | 51.2% | 100% |
| 30 Fahrzeuge | 51.6% | 67.4% | 100% |
| 40 Fahrzeuge | 60.2% | 74.5% | 100% |

**Interpretation:**
- ✅ Alle bedienten Anfragen innerhalb von 8 Minuten (Constraint)
- 📊 Größere Flotte → schnellerer Service
- 🎯 30 Fahrzeuge: Sweet-Spot mit 67% ≤5min Service

### Flotteneffizienz

| Metrik | Szenario 1 | Szenario 2 | Szenario 3 |
|--------|-----------|-----------|-----------|
| Eingesetzte Fahrzeuge | 20/20 | 30/30 | 37/40 |
| Anfragen/Fahrzeug | 4.2 | 3.2 | 2.6 |
| Auslastung | 100% | 100% | 92.5% |
| Median Wartezeit | 5.0 min | 4.0 min | 3.5 min |

**Effizienz-Analyse:**
- 💰 **Kostenoptimal**: 20 Fahrzeuge (höchste Anfragen/Fahrzeug)
- ⚖️ **Ausgewogen**: 30 Fahrzeuge (95% Service, 100% Auslastung)
- 🏆 **Serviceoptimal**: 40 Fahrzeuge (98% Service, kürzeste Wartezeiten)

---

## 🎯 Empfehlungen

### Optimale Flottengröße

**Für unterschiedliche Ziele:**

1. **Kosteneffizienz priorisiert** → **20 Fahrzeuge**
   - 84% Service-Rate akzeptabel
   - 100% Fahrzeugauslastung
   - Geringste operative Kosten
   - 4.2 Anfragen pro Fahrzeug

2. **Balance Kosten/Service** → **30 Fahrzeuge** ⭐ **EMPFOHLEN**
   - 95% Service-Rate (exzellent)
   - 100% Fahrzeugauslastung
   - 67% mit ≤5 min Wartezeit
   - Beste Kosten-Nutzen-Relation

3. **Servicequalität priorisiert** → **40 Fahrzeuge**
   - 98% Service-Rate (nahezu vollständig)
   - Kürzeste Wartezeiten (Ø 3.6 min)
   - 75% mit ≤5 min Wartezeit
   - Höchste Kundenzufriedenheit

### Strategische Erkenntnisse

✅ **Technische Machbarkeit bestätigt**
- Ridepooling in Klagenfurt funktioniert mit 84-98% Service-Rate
- Zonenbasierte Optimierung ist kritisch für Erfolg
- Alonso-Mora-Algorithmus bewältigt Morgen-Spitze

💡 **Kritische Erfolgsfaktoren**
- **Zonensystem**: 12-Zonen-Struktur essentiell (vs. 1 Zone: 0% Service)
- **Zentroiden**: 103 strategische Pickup-Points reduzieren Empty-Trips
- **Reoptimierung**: 30-Sekunden-Intervall ermöglicht dynamisches Matching

⚠️ **Operationale Hinweise**
- Morgen-Spitze (7-9 Uhr) ist dimensionierungs-kritisch
- Alle Szenarien erreichen 100% Service innerhalb 8 min Wartezeit
- Flotte ≥30 Fahrzeuge für >95% Service-Rate empfohlen

---

## � Hypothese 2 (H2): Minimale Flottengröße

### 🎯 Forschungsfrage H2

**Ziel:** Bestimmung der **minimalen wirtschaftlich vertretbaren Flottengröße** für akzeptable Servicequalität (>85% Service-Rate)

**Unterschied zu H1:**
- **H1 (Optimierung)**: Größere Flotten (20, 30, 40 Fahrzeuge) → Maximale Servicequalität
- **H2 (Minimalversorgung)**: Kleinere Flotten (8, 16, 24, 32 Fahrzeuge) → Minimale Betriebskosten

### 📈 H2 Ergebnisse: Kleinere Flottengrößen

| Szenario | Flottengröße | Bediente Anfragen | Service-Rate | Ø Wartezeit | Ø Gesamtzeit |
|----------|--------------|-------------------|--------------|-------------|--------------|
| **H2-Scenario 1** | 8 Shuttles | 41/100 | **41.0%** | 5.34 min | 19.82 min |
| **H2-Scenario 2** | 16 Shuttles | 70/100 | **70.0%** | 5.05 min | 18.48 min |
| **H2-Scenario 3** | 24 Shuttles | 92/100 | **92.0%** | 4.67 min | 18.24 min |
| **H2-Scenario 4** | 32 Shuttles | 95/100 | **95.0%** | 4.09 min | 17.12 min |

### 🔍 H2 Kernerkenntnisse

**Kritischer Schwellenwert identifiziert:**
- ✅ **8 Shuttles**: Unterversorgung (41% Service-Rate) - nicht wirtschaftlich vertretbar
- ⚠️ **16 Shuttles**: Kritischer Bereich (70% Service-Rate) - grenzwertig akzeptabel
- ✅ **24 Shuttles**: **Optimale Minimalflotte** (92% Service-Rate) - erreicht Akzeptanzgrenze
- ✅ **32 Shuttles**: Komfortzone (95% Service-Rate) - hohe Zuverlässigkeit

**Skalierungsverhalten:**
- Verdopplung 8→16: +71% Service-Rate Verbesserung (größter Sprung!)
- Verdopplung 16→32: +36% Service-Rate Verbesserung
- 24→32 (+8 Shuttles): Nur +3% Verbesserung (Diminishing Returns)

**Wirtschaftliche Implikation:**
- **Minimale Flotte**: 24 Shuttles für >90% Service-Rate
- **Kosteneffizienz**: 24 Shuttles = 60% der Kosten von 40 Shuttles bei 92% vs 98% Service
- **Sweet Spot**: 24-32 Shuttles balancieren Kosten und Qualität optimal

### 📊 H1 vs H2 Vergleich

```
Flottenspektrum:
H2 ←─────────────────────────────────→ H1
8 ─── 16 ─── 24 ─── 32 ─── 20 ─── 30 ─── 40

Service-Raten:
41%   70%   92%   95%   84%   95%   98%
├─────────────┬─────────┬─────────────┤
Unterversorgung  Optimal   Überkapazität
```

**H2 Simulation ausführen:**

```bash
# H2 Minimal-Flotten-Simulation
python run_klagenfurt_h2_spitzenzeiten.py

# H2 Analyse
python klagenfurt_h2_spitzenzeiten_analysis.py
```

**H2 Outputs:**
- ✅ `klagenfurt_h2_spitzenzeiten_scenarios_comparison.csv`
- ✅ `h2_temporal_analysis.png`
- ✅ `h2_performance_comparison.png`

### 💡 Strategische H2 Empfehlung

**Für kostenoptimierte Betriebsführung:**
1. **Start-up Phase**: 24 Shuttles (92% Service-Rate, niedrige Investition)
2. **Wachstumsphase**: 32 Shuttles bei steigender Nachfrage
3. **Reife Phase**: H1-Szenarien (30-40 Shuttles) für Premium-Service

**Kritische Grenze:** Niemals unter 16 Shuttles (70% Service unakzeptabel für Nutzer)

---

## �🛠️ Technische Details

### Setup und Reproduzierbarkeit

**System-Anforderungen:**
- Python 3.10+
- FleetPy Framework
- Conda Environment: `fleetpy`

**Installation:**

```bash
# Repository klonen
git clone https://github.com/Createdd/fleet_hypothesistests.git
cd FleetPy

# Conda Environment erstellen
conda env create -f environment.yml
conda activate fleetpy

# Abhängigkeiten installieren
pip install -r requirements.txt
```

**Simulation ausführen:**

```bash
# Klagenfurt H1 Spitzenzeiten-Simulation starten
python run_klagenfurt_h1_spitzenzeiten.py

# Analyse-Notebook öffnen
jupyter notebook studies/klagenfurt_h1_spitzenzeiten_case_study/analysis/klagenfurt_h1_spitzenzeiten_analysis.ipynb
```

### Projektstruktur

```
FleetPy/
├── data/
│   ├── networks/klagenfurt_h1_spitzenzeiten/          # Straßennetzwerk (2.099 Knoten)
│   ├── zones/klagenfurt_h1_spitzenzeiten/             # 12-Zonen-System
│   ├── demand/klagenfurt_h1_spitzenzeiten/            # 100 Anfragen (7-9 Uhr)
│   └── vehicles/klagenfurt_peak_morning.csv           # Fahrzeugparameter
├── studies/klagenfurt_h1_spitzenzeiten_case_study/
│   ├── scenarios/                                     # Konfigurationsdateien
│   ├── results/
│   │   ├── klagenfurt_h1_spitzenzeiten_scenario_1/   # 20 Fahrzeuge
│   │   ├── klagenfurt_h1_spitzenzeiten_scenario_2/   # 30 Fahrzeuge
│   │   ├── klagenfurt_h1_spitzenzeiten_scenario_3/   # 40 Fahrzeuge
│   └── analysis/
│       ├── visualizations/                            # Alle Plots
│       └── klagenfurt_h1_spitzenzeiten_analysis.ipynb # Hauptanalyse-Notebook
├── run_klagenfurt_h1_spitzenzeiten.py                 # Simulation-Runner
├── filter_klagenfurt_h1_spitzenzeiten.ipynb           # Zonenerstellung
└── klagenfurt_zones_map.png                           # Zonenkarte
```

### Konfigurationsdateien

**Hauptkonfiguration:** `studies/klagenfurt_h1_spitzenzeiten_case_study/scenarios/const_cfg_klagenfurt_h1_spitzenzeiten_case_study.yaml`

```yaml
sim_env: BatchOfferSimulation
network_type: NetworkBasic
network_name: klagenfurt_h1_spitzenzeiten
demand_name: klagenfurt_h1_spitzenzeiten
start_time: 25200  # 7:00 Uhr
end_time: 32400    # 9:00 Uhr
time_step: 30
op_module: RidePoolingBatchAssignmentFleetcontrol
op_rp_batch_optimizer: AlonsoMora
op_max_wait_time: 480  # 8 Minuten
op_max_detour_time_factor: 40
op_zone_system: klagenfurt_h1_spitzenzeiten
```

**Szenario-Konfiguration:** `studies/klagenfurt_h1_spitzenzeiten_case_study/scenarios/scenario_cfg_klagenfurt_h1_spitzenzeiten_case_study.csv`

```csv
scenario_name,op_fleet_composition
klagenfurt_h1_spitzenzeiten_scenario_1,default_vehtype:20
klagenfurt_h1_spitzenzeiten_scenario_2,default_vehtype:30
klagenfurt_h1_spitzenzeiten_scenario_3,default_vehtype:40
```

---

## 📊 Methodische Validität

### Wissenschaftliche Fundierung

**Parameter-Begründung:**
- ✅ 8 Min. Wartezeit: Akzeptanzgrenze urbane Mobilität (Literatur-gestützt)
- ✅ 40% Umwegfaktor: Ridepooling-Standard (Alonso-Mora et al.)
- ✅ 30s Boarding: Durchschnittliche Ein-/Ausstiegszeit (empirisch)
- ✅ Morgen-Spitze: Dimensionierungs-kritisch (Verkehrsforschung)

**Vergleichbarkeit:**
- München-Studie als Referenz (gleiches Framework)
- Ähnliche Zonendichte (~175 vs. ~280 Knoten/Zone)
- Identische Algorithmen und Constraints
- Reproduzierbare Konfiguration

**Datenqualität:**
- OpenStreetMap-Netzwerk (validiert)
- Realistische Nachfrageverteilung
- Professionelles Simulationsframework (FleetPy)
- Peer-reviewed Algorithmen (Alonso-Mora)

### Wichtiger Hinweis zur Service-Bestimmung

⚠️ **Service-Metrik:**
- Service-Rate wird durch **`pickup_time`-Feld** bestimmt
- `modal_state=0` für ALLE Anfragen (Feld nicht verwendet in BatchOfferSimulation)
- Korrekte Interpretation: `pickup_time.notna()` = bedient
- Entspricht München-Simulation (konsistente Methodik)

---

## 📚 Referenzen und Literatur

**FleetPy Framework:**
- Engelhardt, R., et al. (2022). "FleetPy: A Modular Open-Source Simulation Tool for Mobility Services"
- Repository: https://github.com/TUM-VT/FleetPy

**Alonso-Mora Algorithmus:**
- Alonso-Mora, J., et al. (2017). "On-demand high-capacity ride-sharing via dynamic trip-vehicle assignment"
- PNAS 114 (3): 462-467

**Ridepooling-Forschung:**
- Bischoff, J., & Maciejewski, M. (2016). "Simulation of City-wide Replacement of Private Cars with Autonomous Taxis in Berlin"
- Procedia Computer Science 83: 237-244

---

## 👥 Autoren und Kontakt

**Projekt:** Klagenfurt H1 Spitzenzeiten Ridepooling Feasibility Study
**Framework:** FleetPy (TUM-VT)
**Repository:** https://github.com/Createdd/fleet_hypothesistests
**Datum:** Oktober 2025

---

## 📄 Lizenz

Dieses Projekt verwendet das FleetPy Framework unter dessen Lizenz.
FleetPy © Technical University of Munich, Chair of Traffic Engineering and Control

---

## 🔄 Nächste Schritte

**Weiterführende Analysen:**
- [ ] Sensitivitätsanalyse für verschiedene Nachfrageszenarien
- [ ] Kostenmodellierung (CAPEX/OPEX) pro Szenario
- [ ] Integration öffentlicher Verkehrsmittel
- [ ] Saisonale Variationen (Tourismus-Spitzen)
- [ ] Elektrofahrzeug-Integration und Ladeinfrastruktur

**Implementierungsplanung:**
- [ ] Pilotprojekt-Design (3-6 Monate)
- [ ] Stakeholder-Analyse (Stadt, Betreiber, Nutzer)
- [ ] Regulatorisches Framework
- [ ] Marketing und User Onboarding
- [ ] KPI-Dashboard für laufenden Betrieb

---

<p align="center">
  <i>Simuliert mit FleetPy | Analysiert für Klagenfurt | Optimiert für Realität</i>
</p>
