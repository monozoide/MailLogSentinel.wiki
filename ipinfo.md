### IP Information Utility (`ipinfo.py`)

`ipinfo.py` is a command-line tool and library to look up IP address information, such as country, ASN (Autonomous System Number), and ASO (Autonomous System Organization), using local databases. It also includes functionality to download and update these databases. The default IP geolocation databases used by this utility are sourced from the `sapics/ip-location-db` project on GitHub by user 'sapics' and are licensed under Creative Commons Zero (CC0). You can find the repository at [https://github.com/sapics/ip-location-db](https://github.com/sapics/ip-location-db).

Basic CLI usage examples:
```bash
# Update databases
bin/ipinfo.py --update

# Lookup an IP address
bin/ipinfo.py 8.8.8.8
```
The script can be configured via `maillogsentinel.conf` to specify paths for the databases, or it will use default paths if not configured.

### Geolocation Update Script (`update_csv_geolocation.py`)

`update_csv_geolocation.py` is a script designed to retroactively add geolocation data (country, ASN, ASO) to an existing `maillogsentinel.csv` file. This allows you to enrich previously collected intrusion data with location information.

Basic usage:
```bash
bin/update_csv_geolocation.py <path_to_maillogsentinel.csv> --config <path_to_maillogsentinel.conf>
```
This script depends on the database files used by `ipinfo.py`. The `maillogsentinel.conf` file is used to locate these databases, ensuring consistency in data sources.

