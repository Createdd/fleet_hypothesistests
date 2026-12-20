# 🚌 FLIP-FLOP × FleetPy — Plausibilitäts- und Konsistenzprüfung der KI-Nachfrageprognose für Klagenfurt

[![FleetPy](https://img.shields.io/badge/Framework-FleetPy-blue)](https://github.com/TUM-VT/FleetPy)
[![Python 3.10](https://img.shields.io/badge/Python-3.10-green.svg)](https://www.python.org/downloads/)

**Konsortium:** AIT Austrian Institute of Technology, DatenVorsprung, KMG Klagenfurt Mobil, pdcp/SURAAA, Stadt Klagenfurt, Tech Meets Legal (FFG-gefördert).

**Die Frage:** FlipFlop (AIT) sagt per KI-Modell voraus, welche Wege, die heute mit Auto, Rad oder zu Fuß zurückgelegt werden, bei einem On-Demand-Angebot (DRT, bedarfsgesteuerter Ridepooling-Verkehr) auf ÖV/DRT wechseln würden. Ist diese prognostizierte Nachfrage realistisch — und lässt sie sich mit einer Fahrzeugflotte überhaupt sinnvoll bedienen?

**Die Methode:** Das [FleetPy](https://github.com/TUM-VT/FleetPy)-Simulationsframework (TUM) dient als **unabhängiges Prüfinstrument** in drei Dimensionen: räumliche und mengenmäßige Plausibilität der Prognose gegenüber echten KMG/MOIA-Fahrten, betriebliche Umsetzbarkeit (Flottenbedarf) und innere Konsistenz — liefert eine realistische Flotte die Bedienqualität, die FlipFlop bei der Prognose vorausgesetzt hat? Ob tatsächlich so umgestiegen wird, kann nur der reale Betrieb zeigen; die Simulation prüft die Voraussetzungen dafür.

## Ergebnisse (Kurzfassung)

| Prüfung | Befund | Was sich daraus ableiten lässt |
|---|---|---|
| **Räumlich** — Entsteht die prognostizierte Nachfrage dort, wo heute echte Fahrten stattfinden? | Die Verteilung der prognostizierten Fahrtstarts über <!--kf:zones:de0-->8<!--/kf--> Zonen ähnelt der der echten KMG/MOIA-Fahrten (Korrelation <!--kf:zone_corr:de2-->0,87<!--/kf-->). Größte Abweichung im Stadtzentrum (Zone <!--kf:zone_max_divergence_id:de0-->4<!--/kf-->: <!--kf:zone_max_divergence_ff_pct:de0-->39<!--/kf--> % vs. <!--kf:zone_max_divergence_moia_pct:de0-->24<!--/kf--> %). | Die Grundstruktur ist ähnlich. Getragen wird der Zusammenhang vor allem von der Zentrumszone, die in beiden Quellen die meisten Fahrtstarts hat (ohne Zone <!--kf:zone_max_divergence_id:de0-->4<!--/kf-->: Korrelation <!--kf:zone_corr_without_max_divergence:de2-->0,19<!--/kf-->). Die Prognose gewichtet das Zentrum stärker als die echten Fahrten; in <!--kf:zones_ff_below_half_moia:de0-->4<!--/kf--> von <!--kf:zones:de0-->8<!--/kf--> Zonen liegt der prognostizierte Anteil unter der Hälfte des echten. |
| **Mengenmäßig** — Ist die prognostizierte Menge plausibel? | FlipFlop prognostiziert rund **<!--kf:ff_switchers_per_day_mean:de0~100-->2.600<!--/kf--> Wege pro Tag, die auf ÖV/DRT umsteigen,** im Bediengebiet; der heutige MOIA-Betrieb realisiert **<!--kf:moia_trips_per_day_min:de0~10-->100<!--/kf-->–<!--kf:moia_trips_per_day_max:de0~10-->260<!--/kf--> Fahrten pro Tag**. | Die Prognose beschreibt das Potenzial eines flächendeckenden Angebots zum ÖV-Tarif, nicht den heutigen Betrieb. Dass sie deutlich über der heute realisierten Nachfrage liegt, ist bei einem kleinen bestehenden Angebot zu erwarten; läge sie darunter, wäre das Modell unplausibel. |
| **Operativ** — Welche Flotte setzt die Prognose voraus? | Wird die vom Modell unterstellte Zugangszeit (ca. <!--kf:assumed_wait_min:de0-->6<!--/kf--> min) als maximale Wartezeit vorgegeben, wird die heutige echte Nachfrage mit **<!--kf:moia_w6_largest_fleet_below_90:de0-->15<!--/kf-->–<!--kf:moia_w6_fleet_reaching_90:de0-->20<!--/kf--> Fahrzeugen** zu rund 90 % bedient (<!--kf:moia_w6_f15_served_pct:de0-->89<!--/kf-->–<!--kf:moia_w6_f20_served_pct:de0-->92<!--/kf--> %), die prognostizierte erst mit **rund <!--kf:ff_w6_fleet_closest_90:de0-->150<!--/kf--> Fahrzeugen** (<!--kf:ff_w6_closest_90_served_pct:de0-->90<!--/kf--> %; <!--kf:ff_w6_fleet_max:de0-->200<!--/kf--> Fahrzeuge: <!--kf:ff_w6_f200_served_pct:de0-->96<!--/kf--> %). Mit 20 Fahrzeugen werden nur <!--kf:ff_w6_f20_served_pct:de0-->37<!--/kf--> % bedient, mit 40 Fahrzeugen <!--kf:ff_w6_f40_served_pct:de0-->56<!--/kf--> %. Rechnet man die angenommene Fahrzeit hinzu (höchstens <!--kf:assumed_detour:de1-->1,4<!--/kf--> × direkt; der simulierte Betrieb erzwingt diese Grenze nicht je Fahrt), erhalten mit 150 Fahrzeugen <!--kf:ff_w6_f150_within_los_pct:de0-->79<!--/kf--> % der prognostizierten Umsteiger die angenommene Qualität, mit 200 Fahrzeugen <!--kf:ff_w6_f200_within_los_pct:de0-->85<!--/kf--> %. (Bei üblichen Betriebsregeln, max. 8 min Wartezeit, reichen für die echte Nachfrage je nach Tag <!--kf:moia_implied_fleet_min:de0-->8<!--/kf-->–<!--kf:moia_implied_fleet_max:de0-->20<!--/kf--> Fahrzeuge.) Im Standardbetrieb (max. 8 min Wartezeit) wird bei gleicher Last je Fahrzeug die prognostizierte Nachfrage zu einem höheren Anteil bedient als die heutige (<!--kf:equal_load_ff_served_pct:de0-->86<!--/kf--> % vs. <!--kf:equal_load_moia_served_pct:de0-->69<!--/kf--> %), allerdings in Läufen mit deutlich größeren Flotten (<!--kf:equal_load_ff_fleet_min:de0-->60<!--/kf-->–<!--kf:equal_load_ff_fleet_max:de0-->100<!--/kf--> statt <!--kf:equal_load_moia_fleet_min:de0-->4<!--/kf-->–<!--kf:equal_load_moia_fleet_max:de0-->8<!--/kf--> Fahrzeuge). | Die Prognose gilt nur zusammen mit einer entsprechend großen Flotte. Mit einer Flotte in der Größenordnung, die die heutige Nachfrage braucht, erhält ein großer Teil der prognostizierten Umsteiger nicht die unterstellte Qualität. Fließt das in das Wahlmodell zurück, ist eine niedrigere Nachfrage als prognostiziert zu erwarten. Wie viel niedriger, lässt sich nur durch diese Rückkopplung bestimmen (Ausblick). |

**Kurz:** Die Prognose verteilt sich räumlich ähnlich wie die echten Fahrten, mit stärkerem Gewicht im Zentrum. Ihre Menge ist als Potenzial zu lesen. Bei gleicher Last je Fahrzeug wird sie im Standardbetrieb zu einem höheren Anteil bedient als die echte Nachfrage, in den Vergleichsläufen allerdings mit deutlich größeren Flotten. Die Flottenzahl hängt an der angenommenen Bedienqualität: Mit der üblichen maximalen Wartezeit von 8 min bedienen 100 Fahrzeuge bereits <!--kf:ff_std_f100_served_pct:de0-->91<!--/kf--> % der prognostizierten Nachfrage, innerhalb der angenommenen Qualität allerdings nur <!--kf:ff_std_f100_within_los_pct:de0-->55<!--/kf--> %. Für die Dimensionierung eines realen Angebots sind Flottengröße und Nachfrage gemeinsam zu bestimmen; die simulierten Kennzahlen (Flotte, Bedienungsgrad, Wartezeiten je Szenario) liefern dafür die Grundlage. Annahmen: Bedienqualität aus der Modelldokumentation abgeleitet (Zugang = <!--kf:drt_access_share_pct:de0-->30<!--/kf--> % der ÖV-Zugangszeit; die Ø <!--kf:pt_access_min:de0-->21<!--/kf--> min ÖV-Zugangszeit sind für die Neubau-Stichprobe dokumentiert und werden auf alle Wege übertragen; die Zugangszeit wird als Wartezeit umgesetzt; dazu Fahrzeit höchstens <!--kf:assumed_detour:de1-->1,4<!--/kf--> × direkt als Annahme dieser Studie), Bediengebiet = Rechteck um alle echten MOIA-Fahrten (rund <!--kf:frame_area_km2:de0-->199<!--/kf--> km², <!--kf:inside_trips_share_pct:de0-->41<!--/kf--> % der Modellwege; außerhalb wirkt DRT im Modell deutlich stärker, siehe [Studien-README](studies/flipflop_drt_integration_pilot/README.md#service-area-why-these-figures-differ-from-aits-region-wide-results)), Flotte und Betriebszeitraum des MOIA-Betriebs waren nicht Teil der Daten. Datenbasis: die von AIT bereitgestellten Sample-Draws des FlipFlop-Modells (zur Zuordnung der Szenariodatei siehe Datenquellen); spätere Modellstände mit anderen DRT-Szenarien wurden nicht simuliert (siehe [Studien-README](studies/flipflop_drt_integration_pilot/README.md#data-basis)).

Die 8 Vergleichszonen wurden per Clustering direkt aus den echten MOIA-Fahrten gebildet (keine Verwaltungsgrenzen). Zone <!--kf:zone_max_divergence_id:de0-->4<!--/kf--> ist das Stadtzentrum — dort weicht die Prognose am stärksten ab (<!--kf:zone_max_divergence_ff_pct:de0-->39<!--/kf--> % vs. <!--kf:zone_max_divergence_moia_pct:de0-->24<!--/kf--> % der Fahrtstarts):

![FlipFlop vs. MOIA: Anteil der Fahrtstarts je Zone](studies/flipflop_drt_integration_pilot/results/flipflop_vs_moia_zone_map.png)

Gut die Hälfte der echten Fahrten liegt abends und nachts (<!--kf:moia_night_pct:de0-->54<!--/kf--> % zwischen 18 und 6 Uhr), die prognostizierten Umsteiger liegen zu <!--kf:ff_daytime_pct_min:de0-->85<!--/kf-->–<!--kf:ff_daytime_pct_max:de0-->86<!--/kf--> % tagsüber (6 bis 18 Uhr). Der räumliche, der mengenmäßige und der betriebliche Vergleich beziehen sich damit auf Nachfrage zu unterschiedlichen Tageszeiten.

Die geringe Umsteigequote (ÖV-Anteil im Bediengebiet <!--kf:pt_share_baseline_pct:de1-->11,6<!--/kf--> % → <!--kf:pt_share_drt_pct:de1-->13,0<!--/kf--> % im DRT-Szenario zum ÖV-Tarif, Mittel über <!--kf:ff_draws:de0-->5<!--/kf--> Ziehungen) ist eine Eigenschaft der Modellausgabe; sie entsteht nicht erst in der Simulation.

## 📌 Einstieg

1. **Konsistenzprüfung (operativ):** [`flipflop_consistency_test.ipynb`](studies/flipflop_drt_integration_pilot/analysis/flipflop_consistency_test.ipynb) — implizite MOIA-Flotte, Flottenbedarf der FlipFlop-Nachfrage, Verhalten bei gleicher Last
2. **Präsentationsfassung (kurz, alle drei Prüfungen):** [`consortium_presentation_flipflop_validation.ipynb`](studies/flipflop_drt_integration_pilot/analysis/consortium_presentation_flipflop_validation.ipynb)
3. **Räumliche und mengenmäßige Prüfung im Detail:** [`flipflop_demand_model_validity.ipynb`](studies/flipflop_drt_integration_pilot/analysis/flipflop_demand_model_validity.ipynb)
4. **Methodik, Skripte, Reproduktion, offene Punkte:** [`studies/flipflop_drt_integration_pilot/README.md`](studies/flipflop_drt_integration_pilot/README.md)

## Setup

```bash
git clone https://github.com/Createdd/fleet_hypothesistests.git
cd fleet_hypothesistests
conda env create -f environment.yml
conda activate fleetpy
(cd src/routing/cpp_router && python setup.py build_ext --inplace)   # C++-Router, einmalig; von den Simulationen benötigt
```

Die FlipFlop-Eingangsdaten (`data/SampleFiles_recovered/`, Modell-Draws von AIT) und die MOIA-Fahrtdaten (`data/demand/trips_klagenfurt.csv`, dazu die daraus abgeleiteten Zonenpolygone `data/zones/klagenfurt_h1_spitzenzeiten/adapted_to_moia_data/moia_zone_polygons.geojson`) sind nicht Teil des Repos und müssen separat abgelegt werden. Alle Befehle zum Netzbau, zur Nachfrageaufbereitung und zu den Simulationsläufen stehen im [Studien-README](studies/flipflop_drt_integration_pilot/README.md).

## Validierung der Ergebnisse

Zuerst wird geprüft, ob das Repository lesbar ist: Jede versionierte Markdown-Datei und jedes Notebook wird wie auf GitHub gerendert, ohne sichtbare Markup-Reste und mit gültigen Links und Bildern. Danach wird jede Ergebniszahl in diesem README, im Studien-README, in den Notebook-Texten und im Endbericht-Beitrag (Abschnitt 4.2) automatisch gegen die Simulation geprüft. Die Kette lautet: Rohdaten → Netz und Nachfrage → <!--kf:sweep_runs_defined:de0-->135<!--/kf--> Simulationsläufe → Auswertung → [`key_figures.json`](studies/flipflop_drt_integration_pilot/results/key_figures.json) → zitierte Zahlen. In Markdown steht jede Zahl zwischen unsichtbaren HTML-Kommentar-Markierungen (Schema siehe [`check_claims.py`](studies/flipflop_drt_integration_pilot/check_claims.py)), die der Prüfer mit der berechneten Kennzahl vergleicht.

```bash
python studies/flipflop_drt_integration_pilot/validate_e2e.py                # schnell (~1 min): Lesbarkeit, Tests, Auswertung, Kennzahlen, Dokumente, Ergebnis-Manifest
python studies/flipflop_drt_integration_pilot/validate_e2e.py --level full   # vollständig (1,5–3 h): baut Netz und Nachfrage neu, simuliert alle Läufe neu, führt die Notebooks aus
git config core.hooksPath .githooks                                          # einmalig: schnelle Prüfung vor jedem Commit, der die Studie, src/ oder eine Markdown-Datei/ein Notebook betrifft
```

Ändern sich Daten, Code oder Szenarien gewollt, sind die Schritte im Kopf von [`validate_e2e.py`](studies/flipflop_drt_integration_pilot/validate_e2e.py) beschrieben. Zahlen werden nie von Hand nachgetragen, sondern mit `check_claims.py --update` aus den Kennzahlen übernommen; den umgebenden Text prüft man danach selbst.

## Weitere Inhalte

- **Berichtsunterlagen:** Beitrag zum Endbericht, Abschnitt 4.2 (englisch, eine Seite, Word): [FlipFlop_Endbericht_4.2_TML_2026-12-20.docx](studies/flipflop_drt_integration_pilot/report/FlipFlop_Endbericht_4.2_TML_2026-12-20.docx). Der frühere deutsche Einseiter liegt in [archive/docs/report_superseded/](archive/docs/report_superseded/).
- **Framework:** `src/`, `run_examples.py` und die Beispielstudien in `studies/` (example_study, munich, manhattan, chicago, module_tests) stammen aus dem TUM-FleetPy-Upstream; Parameterreferenz in [Input_Parameters.md](Input_Parameters.md). Lokale Änderungen am Framework: CLI-Fix in `run_examples.py` (`sys.argv[1:]`), die Solver-Option HiGHS in `src/fleetctrl/pooling/batch/AlonsoMora/AlonsoMoraAssignment.py` und die Platzzahl der Fahrzeugdateien in `data/vehicles/`: `default_vehtype.csv`, mit dem diese Studie rechnet, hat 8 statt 4 Plätze, `veh_20.csv` 8 statt 20.
- **Archiv:** abgelöste Skripte, Notebooks und README-Versionen sowie die frühere 8-Sitzer-Studie (2025; Ergebnisse nicht belastbar, nicht mehr gepflegt) in [archive/](archive/).

## Glossar

- **DRT:** Demand-Responsive Transport — bedarfsgesteuerter On-Demand-Verkehr ohne festen Fahrplan, hier als Ridepooling
- **Umsteiger:** Weg, der laut FlipFlop im Ist-Zustand nicht mit ÖV zurückgelegt wird, im Szenario mit DRT zum ÖV-Tarif aber mit ÖV/DRT (das Modell unterscheidet beide dort nicht). Heutige ÖV-Wege, die auf DRT wechseln würden, sind nicht enthalten
- **Servicerate:** Anteil bedienter Anfragen an allen Anfragen
- **Wartezeit:** Zeit zwischen Anfrage und Abholung (Median über bediente Anfragen)

## Datenquellen

- **Nachfrageprognose:** FlipFlop Mixed-Logit-Choice-Modell (AIT), <!--kf:ff_trips_per_draw:de0-->471.140<!--/kf--> kalibrierte Wege (davon <!--kf:inside_trips_share_pct:de0-->41<!--/kf--> % im Bediengebiet dieser Studie), <!--kf:ff_draws:de0-->5<!--/kf--> stochastische Draws je Szenario; Stand der bereitgestellten Sample-Draws (Dokumentation von AIT: `README_Draws_for_scenarios.md`), Szenario DRT zum ÖV-Tarif als Ergänzung zum bestehenden ÖV (Datei `draws_DRT_Kostenx1.csv`; sie ist byte-identisch mit `draws_DRT_PT-Kosten.csv` derselben Lieferung, die Zuordnung zum Szenario ist daher offen, siehe [Studien-README](studies/flipflop_drt_integration_pilot/README.md#data-basis))
- **Betriebsdaten:** MOIA-Fahrten Klagenfurt (<!--kf:moia_days:de0-->7<!--/kf--> Kalendertage), bereitgestellt über das Konsortium
- **Netzwerkdaten:** Graphenintegrations-Plattform (GIP, `data/gip_network_ogd.gpkg`) für die Konsistenzprüfung: Paket B „Netzmodell“ von [open.gip.gv.at](https://open.gip.gv.at/ogd/B_gip_network_ogd.zip), Ausgabe GIPOGD2504 vom 30.04.2025 (Paket C „Referenz“ enthält den benötigten Layer `GIP_LINKNETZ_OGD` nicht; neuere Ausgaben können leicht abweichende Netzzahlen ergeben); OpenStreetMap für Karten früherer Arbeitsstände
- **Algorithmus:** Alonso-Mora et al. (2017), PNAS 114(3): 462-467
- **Optimierer:** HiGHS (Open Source, über scipy, keine Lizenz nötig); bis 21.11.2026 Gurobi. Wechsel und Vergleich beider Solver: [Studien-README, Abschnitt „Solver“](studies/flipflop_drt_integration_pilot/README.md#solver-highs-instead-of-gurobi-since-2026-11-26)
- **Framework:** [FleetPy](https://github.com/TUM-VT/FleetPy) (TUM München)

## Lizenz
Dieses Projekt verwendet das FleetPy-Framework unter dessen Lizenz.
© Technische Universität München, Lehrstuhl für Verkehrstechnik

---

**Repository:** [github.com/Createdd/fleet_hypothesistests](https://github.com/Createdd/fleet_hypothesistests)
**Hinweis:** Diese Dokumentation wurde mithilfe von KI-Tools erstellt und unterstützt.
