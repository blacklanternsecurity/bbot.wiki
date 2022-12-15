## v1.0.3.777
October 12, 2022

**Changes**:

- Tag URL events with their corresponding IP address
- Automatic docker hub publishing
- Added `retries` option for httpx module
- Added `asset_inventory` output module
- Improvements to nuclei module
- Avoid unnecessary failed sudo attempts during dependency install
- Improved Python API
- Added AnubisDB module
- Various bugfixes
- Add examples to `--help` output
- Reduce annoying warnings on free API modules
- Update iis_shortnames .jar dependency

## v1.0.3.696
September 27, 2022

**Changes**:

- Updated documentation to explain targets, whitelists, blacklists
- Added help for module-specific options
- Added warning if unable to validate public DNS servers (for massdns)
- Various performance optimizations
- Various bugfixes
- Fix Pypi auto-publishing
- Added bug report template
- Added examples in README
- Improved wildcard detection
- Added DNS retry functionality
- Improved excavate hostname extraction
- Added command-line option for installing all dependencies
- Improved gowitness dependency install, improved tests

## v1.0.4.922
December 15, 2022

**Changes**:

New Modules:
    - badsecrets (! stay tuned for blog post !)
    - Storage buckets:
        - Azure
        - GCP
        - AWS
        - DigitalOcean
    - ipstack (geolocation)
    - BeVigil
    - ASN (rewrite)
New Features:
    - Colored vulnerabilities on CLI
    - Log full nuclei output
    - Various bugfixes
    - Better handling of:
        - DNS wildcards
        - Infinite DNS-record chains
        - Infinite HTTP redirects
    - Improved module tests
