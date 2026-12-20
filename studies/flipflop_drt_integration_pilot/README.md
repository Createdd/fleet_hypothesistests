# FlipFlop DRT Integration Pilot

This study uses FleetPy's operational ridepooling simulation as an independent check of the mode-choice demand model of the FLIP-FLOP project (AIT, final report T3.2) for Klagenfurt, benchmarked against real MOIA trips (an additional data set). It tests the sample draws of an older model state that TML received, not the forecast published in the final report (Endbericht); see [Data basis](#data-basis).

> ## 📌 Start here
>
> **[`analysis/flipflop_consistency_test.ipynb`](analysis/flipflop_consistency_test.ipynb)** is the primary result of this study: the operational consistency test — implied MOIA fleet, fleet needed for the predicted switchers of the sample draws at the level of service assumed for them, and behaviour at equal load. See "Current result" below for how to reproduce it.
>
> **[`analysis/consortium_presentation_flipflop_validation.ipynb`](analysis/consortium_presentation_flipflop_validation.ipynb)** is the short consortium-facing summary; sections 1–2 (spatial, volume) in detail, section 3 summarises the consistency test. It condenses **[`analysis/flipflop_demand_model_validity.ipynb`](analysis/flipflop_demand_model_validity.ipynb)**, which carries the detail for checks 1–2. Everything else in `analysis/` is earlier or supporting work kept for traceability — see the table below and "Earlier work" at the end of this file.

| Notebook | Status |
|---|---|
| `flipflop_consistency_test.ipynb` | **Current — primary result (operational consistency test)** |
| `consortium_presentation_flipflop_validation.ipynb` | Current — consortium summary of all three checks |
| `flipflop_demand_model_validity.ipynb` | Current for checks 1–2 (spatial, volume); its part 3 is superseded by the consistency test |
| `flipflop_drt_demand_construction.ipynb` | Supporting — how the H-A switcher definition was derived (still the basis of `prepare_demand_v2.py`) |
| `flipflop_vs_moia_klagenfurt_bounded_comparison.ipynb` | Supporting — spatial-only comparison, pre-dates the simulated checks |
| `flipflop_drt_feasibility_results.ipynb` | Historical — early H-A results on the previous network build |
| `flipflop_vs_moia_bounded_comparison.ipynb` | Historical — Neubau-track version, kept for reference only |
| ~~`flipflop_vs_moia_simulation_comparison.ipynb`~~ | Moved to [`archive/legacy_flipflop_pilot/`](../../archive/legacy_flipflop_pilot/) — can no longer be re-run |

The contribution to Section 4.2 of the consortium final report (English, one page) is [`FlipFlop_Endbericht_4.2_TML_2026-12-20.docx`](report/FlipFlop_Endbericht_4.2_TML_2026-12-20.docx); its figures are checked like those in this README, and like this README it states that all forecast figures describe the sample draws. The earlier German one-pager is archived in [`archive/docs/report_superseded/`](../../archive/docs/report_superseded/).

## Data basis

All results are based on the sample draws of the demand model (AIT, Endbericht T3.2) delivered to TML, an older model state than the one in the published Endbericht (<!--kf:ff_draws:en0-->5<!--/kf--> stochastic draws, <!--kf:ff_trips_per_draw:en0-->471,140<!--/kf--> trips; documented in AIT's `README_Draws_for_scenarios.md`, which is not part of the repo). The simulated scenario file `draws_DRT_Kostenx1.csv` is labelled "DRT at PT fare". In the delivered sample it is byte-identical to `draws_DRT_PT-Kosten.csv`, "DRT at PT cost, season-ticket holders free" (likewise the two rain-day variants), and it raises the PT share across the model region by <!--kf:region_pt_shift_pp:en1-->2.6<!--/kf--> pp, the effect AIT documents for that scenario. As in AIT's guidance for the draws, trips that switch to PT/DRT are treated as DRT users; the model does not separate the two. The forecast published in the Endbericht (T3.2, Section 4.3) rests on newer data, a newer model state and other DRT scenarios, among them "DRT replacing PT", and was not simulated. All forecast figures in this study (predicted switchers, sample draws, and "FlipFlop" in file names and plot labels) describe the sample draws, not the published forecast. The results show whether a realistic fleet can deliver the level of service assumed for these draws; the method applies equally to the published forecast, the figures do not carry over.

## Current result: operational consistency test

**Question:** does a plausible fleet deliver the level of service the demand model *assumed* for the sample draws when predicting the switchers?

**Setup** (all scripts in this folder; results under `results/v2_*` and `results/v2w6_*`, local and not in git, their hashes in `results/simulation_manifest.json`; aggregated in `results/v2_evaluation.csv`):

| | earlier pipeline (see "Earlier work") | current |
|---|---|---|
| Network | 43k geometry vertices, 30 s floor | `build_gip_network.py`: official GIP link graph (`data/gip_network_ogd.gpkg`), package B "network model" from [open.gip.gv.at](https://open.gip.gv.at/ogd/B_gip_network_ogd.zip), release GIPOGD2504 of 30.04.2025 — package C "reference" lacks the link layer, newer releases may give slightly different counts; largest strongly connected component only: <!--kf:network_nodes:en0-->15,320<!--/kf--> nodes / <!--kf:network_edges:en0-->33,615<!--/kf--> directed edges, speeds and one-ways per direction from GIP; <!--kf:network_speed_kmh:en1-->34.5<!--/kf--> km/h edge speed, 5 km beeline ≈ <!--kf:network_5km_beeline_min:en0-->9<!--/kf--> min |
| Routing | NetworkBasic (pure Python) | `NetworkBasicWithStoreCpp` (build once: `cd src/routing/cpp_router && python setup.py build_ext --inplace`); a 2,700-request day takes ~2 min instead of hours |
| MOIA demand | 7 calendar days stacked, 06–22 h | `prepare_demand_v2.py`: one file per calendar day (<!--kf:moia_requests_per_day_min:en0-->102<!--/kf-->–<!--kf:moia_requests_per_day_max:en0-->249<!--/kf--> routable requests out of <!--kf:moia_trips_per_day_min:en0-->104<!--/kf-->–<!--kf:moia_trips_per_day_max:en0-->259<!--/kf--> raw trips, <!--kf:moia_routable_pct_min:en0-->90<!--/kf-->–<!--kf:moia_routable_pct_max:en0-->98<!--/kf--> % routable), full day |
| Predicted switchers (sample draws) | draw 1 | draws 1–5 (<!--kf:ff_switchers_per_day_min:en0~10-->2,550<!--/kf-->–<!--kf:ff_switchers_per_day_max:en0~10-->2,730<!--/kf--> switchers/day each; the per-trip switch is a random realisation of a ~<!--kf:pt_shift_pp:en1-->1.4<!--/kf--> pp shift in the PT share, so single draws are not meaningful) |
| Vehicle start | uniform over network | density of real MOIA origins (`moia_origin_density.csv`) |
| Runner | `run_examples.py` CLI / inline calls | `run_v2.py` (file-based entry point; inline `n_parallel_sim>1` silently loops forever on macOS) |

```bash
python studies/flipflop_drt_integration_pilot/build_gip_network.py
python studies/flipflop_drt_integration_pilot/prepare_demand_v2.py
python studies/flipflop_drt_integration_pilot/run_v2.py scenario_cfg_v2_sweep.csv --parallel 5 --skip-done        # 72 runs, ~20 min (both timings with HiGHS)
python studies/flipflop_drt_integration_pilot/run_v2.py scenario_cfg_v2_sweep_wait6.csv --parallel 5 --skip-done  # 63 runs, ~15 min
python studies/flipflop_drt_integration_pilot/evaluate_v2.py --pattern 'v2*'
```

**Results** (`analysis/flipflop_consistency_test.ipynb`; assumed level of service = wait ≤ <!--kf:assumed_wait_min:en1-->6.3<!--/kf--> min (AIT's documentation of the draws: DRT access = <!--kf:drt_access_share_pct:en0-->30<!--/kf--> % of the PT access time, DRT in-vehicle time halfway between car and PT; the Ø <!--kf:pt_access_min:en0-->21<!--/kf--> min PT access time is documented for the new-development sample and applied here to all trips, and access time is implemented as wait time) and in-vehicle time ≤ <!--kf:assumed_detour:en1-->1.4<!--/kf-->× direct — the wait is derived from that documentation, the in-vehicle threshold is set by this study because the draws contain no per-trip PT travel times). Two operating configurations are simulated, and the fleet numbers differ between them:

- **standard** (`scenario_cfg_v2_sweep.csv`): usual operating rule, max. 8 min wait
- **6.3-minute wait** (`scenario_cfg_v2_sweep_wait6.csv`, `op_max_wait_time` = <!--kf:assumed_wait_s:en0-->378<!--/kf--> s; all <!--kf:ff_w6_draws_or_days:en0-->5<!--/kf--> sample draws): the service only accepts requests it can pick up within the assumed access time. The in-vehicle criterion is not enforced per trip in either configuration: FleetPy's detour limit (40 %) counts from the latest possible pickup and includes boarding time, so a served request can still take longer than <!--kf:assumed_detour:en1-->1.4<!--/kf-->× the direct time. "Served" in this configuration is therefore not the same as "within the assumed level of service"; both are reported.

1. **Implied MOIA fleet (standard config):** <!--kf:moia_implied_fleet_min:en0-->8<!--/kf-->–<!--kf:moia_implied_fleet_max:en0-->20<!--/kf--> vehicles (median <!--kf:moia_implied_fleet_median:en0-->15<!--/kf--> across the <!--kf:moia_days:en0-->7<!--/kf--> calendar days) serve ≥ 90 % of each day's real trips. Comparing this with the fleet actually operated would be a first plausibility check; the data contain only served trips, so the real service level is unknown.
2. **Fleet for the predicted switchers:** in the standard config, <!--kf:ff_std_fleet_for_90:en0-->100<!--/kf--> vehicles serve <!--kf:ff_std_f100_served_pct:en0-->91<!--/kf--> % of the ~<!--kf:ff_switchers_per_day_mean:en0~100-->2,600<!--/kf--> predicted switchers, but only <!--kf:ff_std_f100_within_los_pct:en0-->55<!--/kf--> % within the assumed quality. In the 6.3-minute config, 20 / 30 / 40 / 60 / 100 / 150 / 200 vehicles serve **<!--kf:ff_w6_f20_served_pct:en0-->37<!--/kf--> / <!--kf:ff_w6_f30_served_pct:en0-->46<!--/kf--> / <!--kf:ff_w6_f40_served_pct:en0-->56<!--/kf--> / <!--kf:ff_w6_f60_served_pct:en0-->66<!--/kf--> / <!--kf:ff_w6_f100_served_pct:en0-->80<!--/kf--> / <!--kf:ff_w6_f150_served_pct:en0-->90<!--/kf--> / <!--kf:ff_w6_f200_served_pct:en0-->96<!--/kf--> %** of the predicted switchers; real MOIA demand in the same config: 8 / 10 / 15 / 20 vehicles → <!--kf:moia_w6_f8_served_pct:en0-->73<!--/kf--> / <!--kf:moia_w6_f10_served_pct:en0-->79<!--/kf--> / <!--kf:moia_w6_f15_served_pct:en0-->89<!--/kf--> / <!--kf:moia_w6_f20_served_pct:en0-->92<!--/kf--> %. **With a maximum wait of 6.3 min, ~90 % takes <!--kf:moia_w6_largest_fleet_below_90:en0-->15<!--/kf-->–<!--kf:moia_w6_fleet_reaching_90:en0-->20<!--/kf--> vehicles for real demand and ~<!--kf:ff_w6_fleet_closest_90:en0-->150<!--/kf--> for the predicted demand** (<!--kf:ff_w6_fleet_closest_90:en0-->150<!--/kf--> vehicles: <!--kf:ff_w6_closest_90_served_pct:en0-->90<!--/kf--> %, <!--kf:ff_w6_fleet_max:en0-->200<!--/kf--> vehicles: <!--kf:ff_w6_f200_served_pct:en0-->96<!--/kf--> %). Within the full assumed level of service (wait and in-vehicle time) the shares are lower for the predicted demand: <!--kf:ff_w6_f150_within_los_pct:en0-->79<!--/kf--> % at 150 and <!--kf:ff_w6_f200_within_los_pct:en0-->85<!--/kf--> % at 200 vehicles, so 90 % is not reached in the tested range (real demand: <!--kf:moia_w6_f15_within_los_pct:en0-->87<!--/kf--> % at 15, <!--kf:moia_w6_f20_within_los_pct:en0-->90<!--/kf--> % at 20 vehicles). With 20 vehicles, the upper end of what real demand needs, only <!--kf:ff_w6_f20_served_pct:en0-->37<!--/kf--> % of the predicted switchers are served within 6.3 min and <!--kf:ff_w6_f20_within_los_pct:en0-->30<!--/kf--> % within the full assumed level of service.
3. **Same load per vehicle (standard config):** at equal requests per vehicle and day (overlap <!--kf:equal_load_lo:en0-->25<!--/kf-->–<!--kf:equal_load_hi:en0-->62<!--/kf-->), predicted demand is served to a higher share than real MOIA demand (<!--kf:equal_load_ff_served_pct:en0-->86<!--/kf--> % vs. <!--kf:equal_load_moia_served_pct:en0-->69<!--/kf--> %) and pools more (shared rides <!--kf:equal_load_ff_shared_pct:en0-->72<!--/kf--> % vs. <!--kf:equal_load_moia_shared_pct:en0-->10<!--/kf--> %, detour <!--kf:equal_load_ff_detour:en2-->1.21<!--/kf--> vs. <!--kf:equal_load_moia_detour:en2-->1.07<!--/kf-->); the share within the assumed quality is practically identical (<!--kf:equal_load_ff_within_los_pct:en0-->49<!--/kf--> % vs. <!--kf:equal_load_moia_within_los_pct:en0-->48<!--/kf--> %). In this overlap, real demand runs with <!--kf:equal_load_moia_fleet_min:en0-->4<!--/kf-->–<!--kf:equal_load_moia_fleet_max:en0-->8<!--/kf--> vehicles and predicted demand with <!--kf:equal_load_ff_fleet_min:en0-->60<!--/kf-->–<!--kf:equal_load_ff_fleet_max:en0-->100<!--/kf-->, and the two differ in time of day; the comparison does not separate the spatial structure of the predicted switchers from fleet size. As on the earlier network build, predicted demand pools far more than real demand.

**Bottom line (sample draws):** even the assumed access time alone (max. 6.3 min wait) is met for ~90 % of the predicted switchers only with a fleet of ~<!--kf:ff_w6_fleet_closest_90:en0-->150<!--/kf--> vehicles for the service area; with the in-vehicle criterion as well, 200 vehicles reach <!--kf:ff_w6_f200_within_los_pct:en0-->85<!--/kf--> %. With a fleet of the size real demand needs (<!--kf:moia_implied_fleet_min:en0-->8<!--/kf-->–<!--kf:moia_implied_fleet_max:en0-->20<!--/kf--> vehicles, simulated; the fleet actually operated was not part of the data), most predicted switchers would not receive the assumed level of service: at 20 vehicles <!--kf:ff_w6_f20_unserved_pct:en0-->63<!--/kf--> % are not picked up within 6.3 min and <!--kf:ff_w6_f20_not_within_los_pct:en0-->70<!--/kf--> % do not get the full assumed level of service; at 40 vehicles still <!--kf:ff_w6_f40_unserved_pct:en0-->44<!--/kf--> % and <!--kf:ff_w6_f40_not_within_los_pct:en0-->54<!--/kf--> %. At these fleet sizes the realised demand is expected to be lower than predicted; how much lower requires feeding the achieved level of service back into the choice model (Outlook), provided its travel-time coefficients have the expected sign (Endbericht, Section 1). With large fleets the median wait of served requests is well below the assumed value, so the effect of that feedback depends on fleet size. The fleet figure depends on the assumed level of service: with the usual 8-minute maximum wait, 100 vehicles serve <!--kf:ff_std_f100_served_pct:en0-->91<!--/kf--> % of the predicted switchers. The same test can be run on the DRT users of the published forecast; the figures above do not carry over to it.

## Service area: why these figures differ from AIT's region-wide results

All sample-draw figures in this study are restricted to one **service area**: the rectangle spanned by all real MOIA origins and destinations (longitude <!--kf:frame_lon_min:en3-->14.219<!--/kf-->–<!--kf:frame_lon_max:en3-->14.413<!--/kf-->, latitude <!--kf:frame_lat_min:en3-->46.580<!--/kf-->–<!--kf:frame_lat_max:en3-->46.700<!--/kf-->, about <!--kf:frame_width_km:en1-->14.9<!--/kf--> × <!--kf:frame_height_km:en1-->13.4<!--/kf--> km = <!--kf:frame_area_km2:en0-->199<!--/kf--> km²). A model trip counts only if its origin **and** destination lie inside (`moia_frame()` in `prepare_demand_v2.py`). This makes the predicted switchers comparable with the real MOIA trips, which exist only there.

| Sample draws, file `DRT_Kostenx1` | trips per draw (share) | PT share today | PT share with DRT | DRT effect (pp) |
|---|---|---|---|---|
| whole model region (AIT draws as delivered) | <!--kf:region_trips_per_draw:en0-->471,140<!--/kf--> (<!--kf:region_trips_share_pct:en0-->100<!--/kf--> %) | <!--kf:region_pt_baseline_pct:en1-->9.5<!--/kf--> % | <!--kf:region_pt_drt_pct:en1-->12.2<!--/kf--> % | +<!--kf:region_pt_shift_pp:en1-->2.6<!--/kf--> |
| **inside the service area (this study)** | <!--kf:inside_trips_per_draw:en0-->191,666<!--/kf--> (<!--kf:inside_trips_share_pct:en0-->41<!--/kf--> %) | <!--kf:inside_pt_baseline_pct:en1-->11.6<!--/kf--> % | <!--kf:inside_pt_drt_pct:en1-->13.0<!--/kf--> % | +<!--kf:inside_pt_shift_pp:en1-->1.4<!--/kf--> |
| outside the service area | <!--kf:outside_trips_per_draw:en0-->279,474<!--/kf--> (<!--kf:outside_trips_share_pct:en0-->59<!--/kf--> %) | <!--kf:outside_pt_baseline_pct:en1-->8.1<!--/kf--> % | <!--kf:outside_pt_drt_pct:en1-->11.6<!--/kf--> % | +<!--kf:outside_pt_shift_pp:en1-->3.5<!--/kf--> |

What follows from this:

- **Not directly comparable with AIT's figures.** AIT reports region- or city-wide modal shares; the matching row here is "whole model region". The "whole model region" row reproduces the effect AIT documents for the scenario the delivered file is identical to (see [Data basis](#data-basis)); the figures of the Endbericht (T3.2, 4.3) rest on a newer model state and are not comparable with any of these rows. The service-area figures (PT <!--kf:inside_pt_baseline_pct:en1-->11.6<!--/kf--> % → <!--kf:inside_pt_drt_pct:en1-->13.0<!--/kf--> %) describe <!--kf:inside_trips_share_pct:en0-->41<!--/kf--> % of the model's trips.
- **The restriction cuts out where DRT matters most.** Outside the rectangle the modelled DRT effect is more than twice as large (+<!--kf:outside_pt_shift_pp:en1-->3.5<!--/kf--> vs. +<!--kf:inside_pt_shift_pp:en1-->1.4<!--/kf--> pp), where PT is weak today (<!--kf:outside_pt_baseline_pct:en1-->8.1<!--/kf--> %). For checks 1–2 (comparison with real MOIA demand) a common area is necessary. For the fleet sizing of the consistency test the rectangle is only a stand-in; it is not taken from the consortium's scenario definitions.
- **The rectangle is coarser than the area MOIA actually serves:** it is set by the outermost trips; in a 4 × 4 grid over the rectangle, <!--kf:frame_cells_below_1pct:en0-->4<!--/kf--> of 16 cells hold less than 1 % of all MOIA trip ends each, and the 8 MOIA-derived zones cover <!--kf:zones_area_km2:en0-->98<!--/kf--> of the <!--kf:frame_area_km2:en0-->199<!--/kf--> km². Inside it, <!--kf:ff_origins_outside_zones_pct:en0-->12<!--/kf--> % of the predicted switcher origins fall outside the MOIA-derived zones (MOIA: <!--kf:moia_origins_outside_zones_pct:en0-->5<!--/kf--> %). The actual service area and operating hours were not part of the data.

## Solver: HiGHS instead of Gurobi (since 2026-11-26)

FleetPy's Alonso-Mora assignment solves a small integer program in every optimisation step. Until 2026-11-21 all results of this study were computed with the commercial solver **Gurobi**. Its license expired on 2026-11-23, and FleetPy does not stop in that case: it retries for 300 s per step and then continues *without* optimising, which would silently produce wrong results. Two changes follow from this:

- **HiGHS** (open source, part of scipy, no license) was added as a third solver option next to Gurobi and CPLEX (`op_solver: HiGHS`, `src/fleetctrl/pooling/batch/AlonsoMora/AlonsoMoraAssignment.py`). It solves the identical model: same variables in the same order, same constraints, same MIP gap and time limit. The study configuration now uses it, so anyone can reproduce the results without a license.
- `run_v2.py` checks before starting that Gurobi works whenever a scenario uses it, and refuses to start otherwise (exit code 3).

**Gurobi vs. HiGHS on <!--kf:solver_cmp_runs:en0-->12<!--/kf--> identical scenarios** (`results/solver_comparison_gurobi_vs_highs.csv`): real MOIA demand gives byte-identical results (<!--kf:solver_cmp_moia_identical:en0-->5<!--/kf--> of <!--kf:solver_cmp_moia_runs:en0-->5<!--/kf--> scenarios, every single assignment the same). For the large days of predicted switchers (<!--kf:solver_cmp_ff_runs:en0-->7<!--/kf--> scenarios) the results are not identical: the served share differs by <!--kf:solver_cmp_ff_diff_min_pp:en1-->-0.5<!--/kf--> to +<!--kf:solver_cmp_ff_diff_max_pp:en1-->2.3<!--/kf--> percentage points (mean +<!--kf:solver_cmp_ff_diff_mean_pp:en1-->0.7<!--/kf-->). The likely cause is that many steps have several equally good assignments and the two solvers pick different ones, after which the day evolves differently; this could not be confirmed directly because Gurobi was no longer available. The differences are small against the spread between the five sample draws and do not change any conclusion, but individual figures moved by about 1–2 points. All <!--kf:sweep_runs_defined:en0-->135<!--/kf--> runs of the sweep were therefore recomputed with HiGHS; mixing solvers would make the runs incomparable. The Gurobi results are kept locally in `results/_gurobi_2026-11-21/` (not in git); commit `cfc41a3`, the last one before this change, documents them.

The sweep was also extended: the 6.3-minute runs now cover all five sample draws (previously draws 1–3) and fleets of 20, 30 and 200 vehicles (previously 40–150), so the fleet range that real demand needs is simulated directly instead of being inferred.

## Validation: results and their documentation

Every result figure in this README, the root README, the markdown of the three current notebooks and the report contribution (Section 4.2) is checked against the simulation, end to end:

| Step | Script | Checked by |
|---|---|---|
| network, demand | `build_gip_network.py`, `prepare_demand_v2.py` | full: rebuilt and byte-compared with `data/` |
| <!--kf:sweep_runs_defined:en0-->135<!--/kf--> simulation runs | `run_v2.py` | full: every run re-simulated, all per-request results must be identical; `results/simulation_manifest.json` records result, input and code hashes; quick: results, inputs and simulation code still match that manifest |
| evaluation | `evaluate_v2.py` → `results/v2_evaluation.csv` | quick: re-evaluation is byte-identical |
| key figures | `key_figures.py` → `results/key_figures.json` (every quoted figure + SHA-256 of all inputs) | quick: re-computed figures and input hashes are identical |
| quoted figures | `check_claims.py` (tags in .md/.ipynb, sentence templates for the .docx) | quick: every quoted figure equals its key figure; deleting tags is caught by a minimum count; each document is rendered like GitHub (pandoc, GFM) and must show no tag fragments and no broken links — without pandoc the step fails |
| notebooks | the three current notebooks in `analysis/` (consistency test, consortium presentation, demand-model validity; they use `key_figures.py` functions, so they share one demand definition) | full: re-executed, text outputs identical |
| readability of the whole repo | `check_readability.py`: every tracked .md/.ipynb rendered like GitHub (pandoc, GFM) | quick: no visible raw markup, every relative link and image points to a file tracked in git, notebooks valid without stored errors |
| unit and regression tests | `tests/` (stdlib `unittest`) | quick and full |

```bash
python studies/flipflop_drt_integration_pilot/validate_e2e.py                # quick, ~1 min (pre-commit hook)
python studies/flipflop_drt_integration_pilot/validate_e2e.py --level full   # 1.5-3 h
```

**After an intended change** (new data, code or scenarios): run the sweep → `evaluate_v2.py --pattern 'v2*'` → `key_figures.py --write` → `check_claims.py --update` → re-read every sentence around a changed figure → `validate_e2e.py --level full`. Figures are never typed by hand.

## Checks 1–2: spatial and volume plausibility

Detail in `analysis/flipflop_demand_model_validity.ipynb` (parts 1–2), summarised in the consortium notebook. Demand basis is the same as in the consistency test: switchers from all five draws, full day, service area = MOIA frame.

1. **Spatial validation (zone-level, not bounding-box).** The existing `node_zone_info.csv` zone lookup belongs to a different, 3,435-node network, so it was not reusable by node ID. Instead, both the predicted switcher origins and real MOIA origins are joined directly against the real-coordinate zone polygons (`data/zones/klagenfurt_h1_spitzenzeiten/adapted_to_moia_data/moia_zone_polygons.geojson`, <!--kf:zones:en0-->8<!--/kf--> zones built from MOIA's own trip clustering). Result: **correlation <!--kf:zone_corr:en2-->0.87<!--/kf-->** between the two zone-share distributions (<!--kf:zone_corr_draw_min:en2-->0.86<!--/kf-->–<!--kf:zone_corr_draw_max:en2-->0.88<!--/kf--> for the individual draws). The correlation rests mainly on Zone <!--kf:zone_max_divergence_id:en0-->4<!--/kf-->, the zone with the most trip starts in both sources (without it: <!--kf:zone_corr_without_max_divergence:en2-->0.19<!--/kf-->); in <!--kf:zones_ff_below_half_moia:en0-->4<!--/kf--> of the <!--kf:zones:en0-->8<!--/kf--> zones the predicted share is less than half of MOIA's. The largest divergence: Zone <!--kf:zone_max_divergence_id:en0-->4<!--/kf--> (city centre) gets <!--kf:zone_max_divergence_ff_pct:en1-->38.6<!--/kf--> % of the predicted switchers vs. <!--kf:zone_max_divergence_moia_pct:en1-->24.3<!--/kf--> % of MOIA's real trips. <!--kf:ff_origins_outside_zones_pct:en0-->12<!--/kf--> % of switcher origins (MOIA: <!--kf:moia_origins_outside_zones_pct:en0-->5<!--/kf--> %) fall outside the zones.
2. **Volume check, with explicit caveats.** `trips_klagenfurt.csv` spans **<!--kf:moia_days:en0-->7<!--/kf--> real calendar days** (<!--kf:moia_trips_per_day_min:en0-->104<!--/kf-->–<!--kf:moia_trips_per_day_max:en0-->259<!--/kf--> trips/day). The sample draws predict ~<!--kf:ff_switchers_per_day_mean:en0~100-->2,600<!--/kf--> switchers per day in the same area and operating day (draws 1–5), <!--kf:volume_ratio_ff_vs_moia_day_min:en0-->10<!--/kf-->–<!--kf:volume_ratio_ff_vs_moia_day_max:en0-->26<!--/kf--> times the routable real volume of a single day. This does not prove the model right or wrong: MOIA's volume is *realized* demand under MOIA's own operating constraints (fleet, operating hours and fares of the real service were not part of the data) — a lower bound on latent demand, not a ceiling. The red flag would be the draws predicting *less* than MOIA already realizes; that is not what happens here. The volume describes the sample draws and does not apply to the published forecast.
3. **Time of day.** <!--kf:moia_night_pct:en0-->54<!--/kf--> % of the real trips fall between 18:00 and 06:00, while <!--kf:ff_daytime_pct_min:en0-->85<!--/kf-->–<!--kf:ff_daytime_pct_max:en0-->86<!--/kf--> % of the predicted switchers fall between 06:00 and 18:00. The spatial, volume and operational comparisons therefore compare demand at different times of day.

The zone system with both sources' zone shares is mapped in `results/flipflop_vs_moia_zone_map.png` (written by the consortium presentation notebook):

![Sample draws vs. MOIA: zone shares on the 8 MOIA-derived zones](results/flipflop_vs_moia_zone_map.png)

## Outlook

Possible next steps that build on this study:

1. **Calibrate the simulator against the real operation:** compare fleet size, service hours, wait-time distribution and rejection rate of the real service in the data period with the implied fleet (<!--kf:moia_implied_fleet_min:en0-->8<!--/kf-->–<!--kf:moia_implied_fleet_max:en0-->20<!--/kf--> vehicles, standard config).
2. **Replace the assumed level of service with absolute per-trip values from the demand model** (access minutes, in-vehicle time in the DRT scenarios) and re-run `evaluate_v2.py` with these thresholds.
3. **Iterate once between simulation and choice model:** feed the level of service achieved at a given fleet size back into the choice model and re-run the sweep on the resulting demand — this yields the demand that is consistent with that fleet, provided the choice model's travel-time coefficients have the expected sign (Endbericht, Section 1); for fleets of the size today's demand needs, the consistency test suggests it is lower than the prediction.
4. **Apply the test to the published forecast (T3.2, 4.3):** simulate its DRT users with the same sweep and evaluation. Under "DRT replacing PT" these include today's PT users, so the switcher definition in `prepare_demand_v2.py` has to be extended.
5. **Price scenarios (H-B, sample draws):** `prepare_demand_v2.py --price-scenarios DRT_Kostenx0.5 DRT_Kostenx2` and the same sweep, reported as ranges over draws.
6. Investigate the Zone <!--kf:zone_max_divergence_id:en0-->4<!--/kf--> spatial divergence (<!--kf:zone_max_divergence_ff_pct:en1-->38.6<!--/kf--> % vs. <!--kf:zone_max_divergence_moia_pct:en1-->24.3<!--/kf--> % of trip starts) and the <!--kf:ff_origins_outside_zones_pct:en0-->12<!--/kf--> % of switcher origins outside the MOIA-derived zones.

---

## Earlier work (superseded, kept for traceability)

Everything below documents how the study got to the current pipeline. The numbers in this section come from the earlier network build (`flipflop_neubau_extended`, 43k geometry vertices) and partly from a 07:00–09:00 window; **do not cite them as results** — use the sections above.

### Demand tracks

- **Neubau pilot** (`neubau/draws_Baseline.csv`, ~5,377 trips, `prepare_neubau_baseline_draw1.py`): scoped to a small area, produced very few MOIA-frame-and-network-covered rows; abandoned in favour of the whole-region model.
- **Klagenfurt all-mode pilot** (`full_draws/draws_Baseline.csv`, 471,140 calibrated trips, `prepare_klagenfurt_baseline_draw1.py`): ~22.8k candidate requests after filtering, capped at the first 100 in 07:00–09:00; every sampled mode (`Car`, `PT`, `Bike`, `Foot`) treated as a DRT request. A stress test, not a demand forecast.
- **Real MOIA trips** (`data/demand/trips_klagenfurt.csv`, `prepare_moia_klagenfurt_baseline.py`): simulated the same way for comparison; originally 07:00–09:00, later the full 06:00–22:00 day with all 7 calendar days stacked.
- **Hypothesis H-A, realistic mode-switchers** (`prepare_drt_switcher_demand.py`): a trip counts only if it is `PT` under `draws_DRT_Kostenx1.csv` (labelled "DRT at PT fare", see [Data basis](#data-basis)) but not `PT` in `draws_Baseline.csv`; full day 06:00–22:00. This definition is what `prepare_demand_v2.py` uses today.

The two `*_baseline_draw1.py` scripts carry a deprecation note: they still have the connected-component defect described below, left unfixed so the historical numbers stay reproducible.

### Running the earlier pipeline

```bash
python studies/flipflop_drt_integration_pilot/build_flipflop_network.py

# Klagenfurt all-mode pilot and MOIA comparison (07:00-09:00)
python studies/flipflop_drt_integration_pilot/prepare_klagenfurt_baseline_draw1.py
python run_examples.py studies/flipflop_drt_integration_pilot/scenarios/const_cfg_flipflop_klagenfurt_pilot.yaml studies/flipflop_drt_integration_pilot/scenarios/scenario_cfg_flipflop_klagenfurt_pilot.csv
python studies/flipflop_drt_integration_pilot/prepare_moia_klagenfurt_baseline.py
python run_examples.py studies/flipflop_drt_integration_pilot/scenarios/const_cfg_moia_klagenfurt_pilot.yaml studies/flipflop_drt_integration_pilot/scenarios/scenario_cfg_moia_klagenfurt_pilot.csv

# H-A switchers on the earlier network
python studies/flipflop_drt_integration_pilot/prepare_drt_switcher_demand.py --price-scenario DRT_Kostenx1 --draw 1
python run_examples.py studies/flipflop_drt_integration_pilot/scenarios/const_cfg_flipflop_drt_feasibility.yaml studies/flipflop_drt_integration_pilot/scenarios/scenario_cfg_flipflop_drt_feasibility.csv
```

The Neubau configs (`const_cfg_flipflop_drt_integration_pilot.yaml`, `scenario_cfg_flipflop_drt_integration_pilot.csv`) still exist. All preparation scripts map coordinates to the nearest network node via a KD-tree (rejecting endpoints more than 0.005° away) and write to distinct demand names, so runs never overwrite each other. `python run_examples.py <const_cfg> <scenario_cfg>` requires this repo's CLI fix in `run_examples.py` (`sys.argv[1:]`).

### Spatial comparison maps

These plotting scripts still run and are independent of the simulation pipeline:

```bash
python studies/flipflop_drt_integration_pilot/plot_flipflop_vs_moia_origins_destinations.py              # results/flipflop_vs_moia_origins_destinations.png
python studies/flipflop_drt_integration_pilot/plot_flipflop_vs_moia_with_extended_street_network.py      # on klagenfurt_network_extended.gpkg
python studies/flipflop_drt_integration_pilot/plot_flipflop_vs_moia_with_openstreetmap.py                # results/flipflop_vs_moia_with_openstreetmap.png
```

Circles show origins, X markers destinations; blue is MOIA, orange is FlipFlop.

### All-mode stress test vs. MOIA (07:00–09:00)

Notebook archived at `archive/legacy_flipflop_pilot/flipflop_vs_moia_simulation_comparison.ipynb` (not re-runnable: the `moia_klagenfurt_baseline_30` result directory no longer exists). FlipFlop all-mode n=100 (~91 routable), MOIA n=49:

| Fleet | FlipFlop served | MOIA served |
|---|---|---|
| 20 | 5% | 2% |
| 30 | 10% | 2% |
| 40 | 11% | 4% |

Both sources landed in the same low service-rate range; absolute served counts were 1–11 requests, so the percentages were only indicative.

### H-A on the earlier network (`flipflop_drt_feasibility_results.ipynb`)

2,066 switcher requests (draw 1, MOIA frame, network-connected), full day:

| Fleet | Served | Service rate | Shared rides | Rides/vehicle |
|---|---|---|---|---|
| 20 | 76 | 3.7% | 74% | 3.80 |
| 40 | 148 | 7.2% | 76% | 3.70 |
| 60 | 226 | 10.9% | 75% | 3.77 |

Part 3 of `flipflop_demand_model_validity.ipynb` compared this with MOIA over the same full day (615 requests, all 7 days stacked): service rates 3.1–3.7 % / 7.2–7.3 % / 10.9–12.5 % at 20 / 40 / 60 vehicles, shared rides 74–76 % (H-A) vs. 13–21 % (MOIA). The low service rates were largely a property of that network build; the consistency test on the GIP network replaces this comparison. The pooling gap persists there: at equal load per vehicle, shared rides <!--kf:equal_load_ff_shared_pct:en0-->72<!--/kf--> % (predicted switchers) vs. <!--kf:equal_load_moia_shared_pct:en0-->10<!--/kf--> % (MOIA).

### A routing bug found while building the H-A demand

Snapping a trip's endpoints to the nearest network node is not enough on its own: a node can be geometrically close but sit in a small, disconnected fragment of the street graph extracted from `klagenfurt_network_extended.gpkg`, so FleetPy can never route to or from it regardless of fleet size. 6,316 of that network's 43,137 nodes were outside the largest connected component. `prepare_drt_switcher_demand.py` and `prepare_moia_klagenfurt_baseline.py` filter against `data/fleetctrl/initial_vehicle_distribution/flipflop_neubau_extended/largest_component_uniform.csv`; the two `*_baseline_draw1.py` scripts do not. The GIP network of the current pipeline is restricted to its largest strongly connected component at build time, so the issue does not arise there.
