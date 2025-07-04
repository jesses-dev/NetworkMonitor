# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.5.1] - 2025-07-04

### ⚠️ BREAKING CHANGES
- **Python 2 to Python 3 Migration**: This version requires Python 3.8 or higher
- Dropped support for Python 2.7

### Added
- `requirements.txt` file for easy dependency management
- Python 3.8+ compatibility
- Improved error handling and import management

### Changed
- **Shebang updated**: Changed from `#!/usr/bin/env python2.7` to `#!/usr/bin/env python3`
- **Import statements**: Updated all Python 2 specific imports to Python 3 equivalents
  - `urllib2` → `urllib.request` and `urllib.error`
  - `raw_input` → `input`
  - `collections.Callable` → `collections.abc.Callable`
- **Print statements**: Converted all `print` statements to `print()` function calls
- **ArgumentParser**: Removed deprecated `version` parameter, now uses `add_argument('--version', action='version')`
- **Class inheritance**: Fixed multiple inheritance issues in `send_gmail` class
- **Relative imports**: Updated to explicit relative imports in Database modules

### Fixed
- **Import errors**: Fixed all Python 3 compatibility import errors
  - Fixed `keyring.util.properties` import issue
  - Fixed `pg8000.errors` import paths
  - Fixed `urllib2` module not found errors
  - Fixed `distutils.util` deprecation by implementing custom `strtobool` function
- **Syntax errors**: Fixed all Python 2 to 3 syntax issues
  - Print statement parentheses
  - Input function calls
  - Class inheritance order
- **Module resolution**: Fixed relative import issues in Database package

### Removed
- Python 2.7 support
- `distutils.util` dependency (replaced with custom implementation)

### Technical Details

#### Files Modified:
1. **Network_Monitor.py**
   - Updated shebang to Python 3
   - Fixed `generate_report()` function call
   - Updated ArgumentParser version handling

2. **keyring/keyring/util/properties.py**
   - Fixed `Callable` import from `collections.abc`

3. **Database/db_controller.py**
   - Fixed `pg8000.errors` import paths
   - Converted `raw_input` to `input`
   - Updated all error handling references

4. **Database/db_monitor_list.py**
   - Fixed print statement syntax
   - Updated relative imports
   - Converted `raw_input` to `input`

5. **Monitors/network.py**
   - Updated `urllib2` imports to `urllib.request` and `urllib.error`

6. **Alerters/email_controller.py**
   - Fixed `urllib2` imports
   - Resolved class inheritance issues
   - Replaced `distutils.util.strtobool` with custom implementation
   - Converted `raw_input` to `input`

#### Migration Notes:
- All bundled libraries (keyring, pg8000, python-nmap, gmail) are included and updated for compatibility
- The application maintains the same functionality and command-line interface
- Configuration files and database schemas remain unchanged
- All existing monitoring configurations will continue to work

## [1.5.0] - Previous Version
### Features
- Multi-server monitoring capability
- Email alert system with Gmail integration
- PostgreSQL database logging
- Network service monitoring (HTTP/HTTPS, TCP, ICMP ping)
- Configurable monitoring intervals and alert timeouts
- Keyring integration for secure password storage

---

### Upgrade Instructions

#### From Python 2.7 to Python 3.8+:

1. **Update Python**: Ensure you have Python 3.8 or higher installed
2. **Install dependencies**: Run `pip install -r requirements.txt`
3. **Update system path**: If you have any scripts calling the old version, update them to use `python3`
4. **Test configuration**: Run `python3 Network_Monitor.py --help` to verify installation

#### Compatibility Notes:
- All existing database configurations will work without changes
- Email and monitoring configurations remain compatible
- Command-line arguments and usage remain the same
