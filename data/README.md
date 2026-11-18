# Data

## Sources

### Planets

- **Source:** [Planetary Fact Sheet - Metric](https://nssdc.gsfc.nasa.gov/planetary/factsheet/)
- **Publisher:** NASA Space Science Data Coordinated Archive (NSSDCA), Goddard Space Flight Center
- **Column definitions and units:** [Planetary Fact Sheet Notes](https://nssdc.gsfc.nasa.gov/planetary/factsheet/planetfact_notes.html)
- **Files:** `raw/planets-nasa-export.csv` (the fact sheet table as exported, with planets as columns), `csv/planets.csv`, `json/planets.json`, `sql/devstronomy.sql`
- **Notes:** The source table also includes the Moon; the cleaned `planets` datasets leave it out. A surface pressure of `Unknown*` (gas giants) is stored as `NULL` in SQL.

### Satellites

- **Source:** [Planetary Satellite Physical Parameters](https://ssd.jpl.nasa.gov/sats/phys_par/) (formerly `https://ssd.jpl.nasa.gov/?sat_phys_par`)
- **Publisher:** Solar System Dynamics group, Jet Propulsion Laboratory (NASA/JPL-Caltech)
- **Files:** `csv/satellites.csv`, `json/satellites.json`, `sql/devstronomy.sql`
- **Notes:** `csv/satellites.csv` keeps the source's `±` uncertainty (e.g. `1737.5±0.1`). The SQL and JSON files keep only the nominal value, and `?` (unknown) becomes `NULL`.

## Retrieval

The data was taken from the pages above in 2019 and was not scraped automatically. The source pages are updated over time, so values here may differ from the current versions.

## Attribution and terms

- Planetary Fact Sheet data: courtesy of NASA/NSSDCA. NASA allows free reuse of its data.
- Satellite data: courtesy of NASA/JPL-Caltech. JPL is operated by Caltech.

Please keep these credits when you reuse the data.

The datasets are factual measurements. The MIT license in this repository applies to the code only and makes no claim over the source data.

This project is not affiliated with or endorsed by NASA, JPL or Caltech.
