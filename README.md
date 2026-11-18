# nasa-data-scraper

Takes Solar System planet and satellite data published by NASA and converts it into CSV, JSON and SQL (MySQL) datasets.

## Data sources

| Dataset                            | Source                                                                                                                                                    | Publisher                                                                         |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Planets (`data/*/planets.*`)       | [Planetary Fact Sheet](https://nssdc.gsfc.nasa.gov/planetary/factsheet/) ([notes](https://nssdc.gsfc.nasa.gov/planetary/factsheet/planetfact_notes.html)) | NASA Space Science Data Coordinated Archive (NSSDCA), Goddard Space Flight Center |
| Satellites (`data/*/satellites.*`) | [Planetary Satellite Physical Parameters](https://ssd.jpl.nasa.gov/sats/phys_par/)                                                                        | JPL Solar System Dynamics group (NASA/JPL-Caltech)                                |

See [`data/README.md`](data/README.md) for details about each file and how it was produced.

## Layout

- `data/raw/`: the original export from the Planetary Fact Sheet, plus a helper script that transposes it
- `data/csv/`, `data/json/`: the cleaned datasets
- `data/sql/`: the MySQL schema and data dump
- `src/`: Java converter that loads the CSV files into MySQL

## License

- **Code**: [MIT](LICENSE-MIT).
- **Data**: the numbers come from NASA and NASA/JPL-Caltech; see [`data/README.md`](data/README.md) for attribution and terms.

This project is not affiliated with or endorsed by NASA, JPL or Caltech.
