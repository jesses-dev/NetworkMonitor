# Python 2 to 3 Migration Guide

## Overview
This document outlines the migration of NetworkMonitor from Python 2.7 to Python 3.8+.

## Quick Start
1. Ensure Python 3.8+ is installed
2. Run: `python3 Network_Monitor.py --help`
3. All existing configurations should work without changes

## What Changed

### Runtime Requirements
- **Before**: Python 2.7
- **After**: Python 3.8+

### Command Usage
- **Before**: `python Network_Monitor.py` or `python2 Network_Monitor.py`
- **After**: `python3 Network_Monitor.py`

## Migration Details

### Automatic Fixes Applied
All the following changes were automatically applied during migration:

1. **Import Updates**:
   - `urllib2` → `urllib.request` + `urllib.error`
   - `collections.Callable` → `collections.abc.Callable`
   - Fixed relative imports in Database modules

2. **Syntax Updates**:
   - `print "text"` → `print("text")`
   - `raw_input()` → `input()`
   - Fixed class inheritance issues

3. **Compatibility**:
   - Replaced deprecated `distutils.util.strtobool`
   - Updated ArgumentParser usage
   - Fixed bundled library compatibility

### Files Modified
- `Network_Monitor.py` - Main script updates
- `Database/db_controller.py` - Import and syntax fixes
- `Database/db_monitor_list.py` - Print statements and imports
- `Monitors/network.py` - urllib2 replacement
- `Alerters/email_controller.py` - Multiple compatibility fixes
- `keyring/keyring/util/properties.py` - Collections import fix

### What Stays the Same
- All command-line arguments and options
- Database schema and configurations
- Email and monitoring settings
- Core functionality and features
- Configuration file formats

## Troubleshooting

### Common Issues
1. **"python command not found"**: Use `python3` instead of `python`
2. **Import errors**: Ensure you're using Python 3.8 or higher
3. **Permission errors**: Check file permissions on the script

### Testing Your Installation
```bash
# Check Python version
python3 --version

# Test the application
python3 Network_Monitor.py --version
python3 Network_Monitor.py --help

# Test database configuration (if needed)
python3 Network_Monitor.py -config_db

# Test email configuration (if needed)  
python3 Network_Monitor.py -config_email
```

## Support
If you encounter any issues after migration, ensure:
1. You're using Python 3.8 or higher
2. All dependencies are installed: `pip install -r requirements.txt`
3. The script has appropriate permissions

## Benefits of Python 3
- Better Unicode support
- Improved performance
- Enhanced security features
- Active development and security updates
- Modern Python ecosystem compatibility
