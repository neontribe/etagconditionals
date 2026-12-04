# Changelog

All notable changes to `EtagConditionals` will be documented in this file.

## Unreleased
- Require PHP 8.3 or later and allow Laravel 13; verified Laravel 13.45 on PHP 8.3, 8.4 and 8.5.
- Update the development test stack and add integration and existing-behavior coverage.
- Retain older Illuminate constraints without claiming tested support for older Laravel versions.
- Document fork identity and existing conditional request limitations; HTTP behavior is unchanged.

## Version 1.1.0
Added support for weak comparisons, so W/ can be stripped from etags
- Added support for weak comparisons within IfMatch
- Added support for weak comparisons within IfNoneMatch
- Added configurations options for both so strong comparisons can be enabled optionally
- Added tests for both IfMatch and IfNoneMatch

## Version 1.0.3
Rework of IfMatch internals + tests updated


## Version 1.0.0
Initial release 
### Added
- IfMatch Middleware 
- IfNoneMatch Middleware 
- SetEtag Middleware 
- Tests
