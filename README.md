# Hourly renewable matching for the Jeonnam semiconductor cluster: data

Data accompanying the article *Annual versus Hourly Renewable Matching for a Semiconductor
Cluster in Jeonnam, Korea* (D.K. Kim, N. Choi, Y. Kim; *Energies*, 2026).

## Contents

| Path | Description |
|---|---|
| `configs/` | One YAML file per scenario with every model assumption (capacities, sites, solar and wind model parameters, storage) |
| `hourly/<scenario>_hourly.csv.gz` | Hourly series for weather years 1991-2025, local time (KST, UTC+9), hour-ending: solar and wind capacity factors (`cf_solar`, `cf_wind`, 0-1), total renewable supply `G_gw` and load `L_gw` (GW) |
| `results/<scenario>/` | Result tables behind the figures and tables of the article |
| `SHA256SUMS.txt` | SHA-256 checksums of every file above (also Supplementary Table S2 of the article) |

Scenarios: `S2` = 51.4 GW renewable capacity (base case of the article); `S1` = official
37.8 GW target; `S2_physical_cf` = S2 with the capacity factors given by the weather models
instead of the rescaled 16% (solar) and 26% (wind).

Main result files (`results/S2/`):

- `summary.csv`, `summary_by_year.csv`: coverage C(k) for each block length, coverage with the
  planned storage, storage energy needed for 90% and 95% hourly coverage (GWh), median/min/max
  over the 35 weather years and per year.
- `sensitivity_mix.csv`, `sensitivity_duration.csv`: solar-wind mix and storage duration.
- `robustness.json`: split battery/pumped-hydro storage, single scaling for all years, wind
  and solar checks (MERRA-2, single points, timing shifts), KPX timing, non-flat loads, costs,
  extreme-value fit.
- `long_record_all.csv`: per-year results for 1941-2025.
- `validation.json`: comparison with Korea Power Exchange solar generation, 2025.

The coverage metrics can be recomputed from `hourly/` with the definitions in Section 3.3 of
the article (C(k) = sum over blocks of min(sum G, sum L) / sum L) and the storage rule in
Section 3.4.

## Inputs (not redistributed)

- ERA5 hourly reanalysis (Hersbach et al., 2020) via the Open-Meteo historical weather API,
  https://open-meteo.com/ (sites in `configs/`).
- MERRA-2 (Gelaro et al., 2017) 50 m wind speed via NASA POWER, https://power.larc.nasa.gov/.
- Korea Power Exchange regional market-traded generation, 2025, https://www.data.go.kr/.

## Code

The simulation code is available from the corresponding author on reasonable request.

## Licence

Data: Creative Commons Attribution 4.0 International (CC BY 4.0). Contains modified
Copernicus Climate Change Service information (ERA5).

## Citation

Kim, D.K.; Choi, N.; Kim, Y. Annual versus Hourly Renewable Matching for a Semiconductor
Cluster in Jeonnam, Korea. Manuscript submitted to *Energies*, 2026.
