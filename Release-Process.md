# FWTS Release Process

## Release Cadence

FWTS is released every two months when there are no critical issues, with two exceptions: **April** and **October**, when features are locked for Ubuntu release.

## Goals

This document outlines the FWTS release cadence and versioning scheme. The aim is to make FWTS more aligned to the Ubuntu release schedule and offer a simpler versioning.

## Benefits

* **Simple versioning**
  * Good for advertisement and promotion to ODMs
  * Indication of maturity
* **Time-based Release**
  * Clear milestones from the perspective of project management
  * Bugs can be assigned to a milestone; clear and open to people outside of FWTS team
  * If the schedule is aligned to Ubuntu, it is possible for the distro QA to test FWTS
    * Certification checkbox already uses FWTS, we should think of the possibility if the distro checkbox will use FWTS too in the future

## FWTS-test Verification Stage

* As we are all not full-time on FWTS, it is good to spread the workload over the 6-month development cycle
* It is a hope that the team can focus on new feature developing on the first 3 releases, and focus on the QA on the last two, so:
  * On the first 3 releases, there will be the fwts-test report with each, but it is not required to pass all of them for a qualified release
  * On the last 2 releases, there will be the fwts-test verification stage before the release (as there is now). And it is required to pass all of them for a qualified release

## Versioning

* The versioning is aligned with the Ubuntu release
* The versioning scheme is **year.month.minor** (e.g., 26.01.00)
  * **year** - Two-digit year
  * **month** - Two-digit month
  * **minor** - Minor version number (typically 00 for initial release)

## Time-based Release

* A time-based release cadence is adopted
* All releases are outlined in [Launchpad FWTS series](https://launchpad.net/fwts/+series)

## Release Notes

Each release provides release notes with at least the following 3 sections:

1. **New features** - New functionality added in this release
2. **Fixed bugs** - Bug fixes and improvements
3. **Known issues** - Outstanding issues and workarounds

## Release Schedule Example

The typical 6-month Ubuntu development cycle includes:

Release Month | Focus | Verification Required
--------------|-------|---------------------
Month 1 (e.g., Nov) | Feature development | No
Month 2 (e.g., Dec) | Feature development | No
Month 3 (e.g., Jan) | Feature development | No
Month 4 (e.g., Feb) | QA & stabilization | Yes
Month 5 (e.g., Mar) | QA & stabilization | Yes
Month 6 (Apr/Oct) | Feature freeze for Ubuntu | Yes

**Note:** April and October are exceptions when features are locked for Ubuntu release.
