# NetworkMonitor
Monitor Network Services and Status, Send Alerts, and Log Data to a DB. Neat and Easy.
Comes in three sections:

-   A monitor
-   A report generator (that can also be scheduled externally).
-   A database TUI front end (for configuring monitoring lists)

## Setup
-   Configure a PostgreSQL Server with remote DB access (if you just want to use localhost, then skip this). 
-   Setup each application via command line (look at email and db arg groups).
-   For ease of use (on a secure network), you should use the root postgreSQL account (postgres).
-   Also don't forget to configure e-mail for the report generator.
-   Add hosts to the monitoring list via the TUI.

## Installation
1. Clone the repository
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the application:
   ```bash
   python3 Network_Monitor.py --help
   ```

## Usage
-   Setup first
-   Run with -m for monitoring mode
-   Feel sad when services go down.
-   Feel happy when they go back up.
-   For help just run with -h or --help

## Version Information
**Current Version: 1.5**
- **Python 3 Compatible**: Migrated from Python 2.7 to Python 3.12+
- **Updated Dependencies**: All imports and syntax updated for Python 3 compatibility

## Requirements
### System Requirements
-   Python 3.8+ (tested with Python 3.12)
-   N-map (http://nmap.org)
-   PostgreSQL (for database storage)

### Python Dependencies
-   keyring (for secure password storage)
-   pg8000 (PostgreSQL adapter)
-   python-nmap (network scanning)
-   gmail (email functionality)

See `requirements.txt` for a complete list of dependencies.

## Licence
See Licence file

## Dependencies
### Applications
-   Python 3.8+ (migrated from Python 2.7)
-   N-map (http://nmap.org)

### Libs
-   Keyring (https://bitbucket.org/kang/python-keyring-lib) (included)
-   pg8000 (http://pybrary.net/pg8000/) (included)
-   python-nmap (http://xael.org/norman/python/python-nmap/) (included)
-   gmail (https://pypi.python.org/pypi/gmail/0.5) (included)

## Recent Changes
See CHANGELOG.md for detailed version history and migration notes.

# Credits
-   SimpleMonitor (http://jamesoff.net/site/code/simplemonitor) for framework and inspiration