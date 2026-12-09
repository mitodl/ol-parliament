# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

<!-- scriv-insert-here -->

<a id='changelog-1.8.0'></a>
## [1.8.0] - 2026-12-09

### Removed

- Support for Python 3.10–3.12. ol-parliament now requires Python 3.13 or later and supports up to 3.15; older Pythons keep getting 1.7.x from PyPI.

### Changed

- Most string formatting uses f-strings (ruff's pyupgrade rules). Output is unchanged.
