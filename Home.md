# Firmware Test Suite (FWTS)

## About

Firmware Test Suite (FWTS) is a test suite that performs sanity checks on firmware. It is intended to identify BIOS, UEFI, ACPI and many other errors and if appropriate it will try to explain the errors and give advice to help workaround or fix firmware bugs. It is primarily intended to be a Linux-centric firmware troubleshooting tool.

## News

* UEFI Forum Board of Directors announces Firmware Test Suite (FWTS) has been recommended as the **ACPI 6.5 Self-Certification Test (SCT)**!
* UEFI Forum Board of Directors announces Firmware Test Suite (FWTS) has been recommended as the **ACPI 6.3 Self-Certification Test (SCT)**!
* UEFI Forum Board of Directors announces Firmware Test Suite (FWTS) has been recommended as the **ACPI 6.1 Self-Certification Test (SCT)** on 11 July 2017!
* UEFI Forum Board of Directors announces Firmware Test Suite (FWTS) has been recommended as the **ACPI 5.1 Self-Certification Test (SCT)** on 1 Dec 2015!

## Source

* Git tree: [https://github.com/fwts/fwts](https://github.com/fwts/fwts) or [lp:fwts](https://code.launchpad.net/~firmware-testing-team/fwts/+git/fwts)

## Download

The latest version is **26.03.00**, which can be downloaded at:
* [https://github.com/fwts/fwts/releases/download/V26.03.00/fwts-V26.03.00.tar.gz](https://github.com/fwts/fwts/releases/download/V26.03.00/fwts-V26.03.00.tar.gz) or [http://fwts.ubuntu.com/release/fwts-V26.03.00.tar.gz](http://fwts.ubuntu.com/release/fwts-V26.03.00.tar.gz)
* Release notes: [26.03.00 Release Notes](https://github.com/fwts/fwts/releases or https://wiki.ubuntu.com/FirmwareTestSuite/ReleaseNotes/26.03.00)

Past releases can be downloaded from [http://fwts.ubuntu.com/release/](http://fwts.ubuntu.com/release/), and their release notes can be found on the [GitHub Releases](https://github.com/fwts/fwts/releases) page.

### PPA

#### Stable Release

We are continually finding new ways that firmware can be broken, and hence fwts is continually being improved to detect firmware issues. Every release cycle a stable version of fwts is uploaded into Universe and occasional updates appear as bug fix releases. However, a PPA is provided containing more up-to-date version of fwts.

The [stable PPA](https://launchpad.net/~firmware-testing-team/+archive/ubuntu/ppa-fwts-stable) contains more stable updates, generally code that has been tested for quite a while and is thus less likely to contain new features that cause breakage. To install from this PPA use:

```bash
sudo add-apt-repository ppa:firmware-testing-team/ppa-fwts-stable
sudo apt-get update
sudo apt-get install fwts
```

## Documentation

* [FWTS Reference](Reference) - Complete reference guide for all FWTS tests and options

## Firmware Test Suite Live Image (fwts-live)

fwts-live is a bootable USB image that will automatically boot and run the Firmware Test Suite on both legacy BIOS as well as native UEFI Firmware. The test results are stored on the USB device and can be analysed on the fly or later on another computer.

For more details, please visit the [fwts-live wiki](https://github.com/fwts/fwts-live/wiki) page.

## Snap for FWTS

fwts snap is also supported: [https://snapcraft.io/fwts/releases](https://snapcraft.io/fwts/releases)

FWTS snap needs full access to system resources, such as ACPI tables, so it should be installed with devmode confinement as below:

```bash
sudo snap install --beta --devmode fwts
sudo su
/snap/bin/fwts
```

## Community

### Mailing Lists

* [fwts-announce](https://lists.ubuntu.com/mailman/listinfo/fwts-announce): Formal announcements for the FWTS and the FWTS-Live projects
* [fwts-devel](https://lists.ubuntu.com/mailman/listinfo/fwts-devel): Patches, discussions about the FWTS and the FWTS-Live projects

### Bug Reporting & Tracking

* [How to report a bug to fwts team](Reporting-Bugs)
* [FWTS Bug Prefix Guideline](Bug-Prefix-Guideline)

### Release Process

* [Release Schedule / Cadence / Versioning](Release-Process)