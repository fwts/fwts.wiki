# FWTS Reference Guide

## Contents

1. [Firmware Test Suite (fwts)](#firmware-test-suite-fwts)
   - [ACPI tests](#acpi-tests)
   - [Batch tests](#batch-tests)
   - [Batch Experimental tests](#batch-experimental-tests)
   - [EBBR tests](#ebbr-tests)
   - [Interactive tests](#interactive-tests)
   - [Power States tests](#power-states-tests)
   - [SBBR tests](#sbbr-tests)
   - [Utilities](#utilities)
   - [Unsafe tests](#unsafe-tests)
   - [UEFI tests](#uefi-tests)
   - [ACPI Spec Compliance tests](#acpi-spec-compliance-tests)
2. [Getting Help](#getting-help)
3. [S3 and S4 Test Specific Options](#s3-and-s4-test-specific-options)
4. [Logging](#logging)
   - [Log formatting controls](#log-formatting-controls)
   - [Log Width](#log-width)
5. [Progress Indicators](#progress-indicators)
6. [Extra Tools](#extra-tools)
7. [Processing pre-dumped data](#processing-pre-dumped-data)
8. [Miscellaneous Options](#miscellaneous-options)
9. [Which Test to Run?](#which-test-to-run)

## Firmware Test Suite (fwts)

The tool fwts comprises of over fifty tests that are designed to exercise and test different aspects of a machine's firmware. Many of these tests need super user access to read BIOS data and ACPI tables, so the tool requires running with super user privileges (e.g. with sudo).

Running fwts with no options will run through all the batch tests that require no user interaction and by default append test results into a log file called "results.log". However, if required, one can specify specific tests to run rather than the default set.

There are 6 classes of tests in fwts:

* **Batch**
  * These run automatically by default and require no user intervention. However, one can select these with the `-b` or `--batch` option.
* **Batch Experimental**
  * These tests require no user intervention and contain code that may give false positive results - much akin to beta quality code. One can select these tests with the `--batch-experimental` option.
* **Interactive**
  * These tests require user interaction, such as pressing keys, closing laptop lids, disconnecting/connecting power supplies etc. Selected with the `--interactive` option.
* **Interactive Experimental**
  * These are beta quality interactive tests. Selected with the `--interactive-experimental` option.
* **Power Management**
  * These run suspend (S3) and hibernate (S4) power management tests and may hang the machine, hence they are not in the default batch test category. Select these tests using `-P` or `--power-states` options.
* **Utilities**
  * These are not strictly tests, but will gather system information useful for kernel developers to debug a system. So if a test fails, it is useful to run these and append the data to the results log to help diagnose and debug issues with the firmware. These tests can be selected with the `-u` or `--utils` options.

One can mix and match these tests to run the different classes of tests in one go, e.g.:

```bash
sudo fwts --batch --interactive --power-states
```

To run just one or a few tests rather than the default set of batch tests, one can specify the test name too. To see the names of the available tests use the `--show-tests` or `--show-tests-full` options.

### ACPI tests

Test | Description
-----|------------
acpi_ac | AC adapter device test
acpi_als | Ambient light sensor device test
acpi_battery | ACPI battery device test
acpi_ec | ACPI embedded controller device test
acpi_lid | Lid device test
acpi_nvdimm | NVDIMM device test
acpi_pwrb | Power button device test
acpi_slpb | Sleep button device test
acpi_time | Time and alarm device test
acpi_wpc | Wireless power calibration device test
acpiinfo | General ACPI information test
acpitables | ACPI table headers sanity tests
apicinstance | Test for single instance of APIC/MADT table
asf | ASF! Alert Standard Format Table test
aspt | ASPT Table test
bert | BERT Boot Error Record Table test
bgrt | BGRT Boot Graphics Resource Table test
boot | BOOT Table test
checksum | ACPI table checksum test
cpep | CPEP Corrected Platform Error Polling Table test
csrt | CSRT Core System Resource Table test
cstates | Processor C state support test
dbg2 | DBG2 (Debug Port Table 2) test
dbgp | DBGP (Debug Port) Table test
dmar | DMA Remapping (VT-d) test
dppt | DPPT DMA Protection Policy Table test
drtm | DRTM D-RTM Resources Table test
ecdt | ECDT Embedded Controller Boot Resources Table test
einj | EINJ Error Injection Table test
erst | ERST Error Record Serialization Table test
facs | FACS Firmware ACPI Control Structure test
fadt | FADT Fixed ACPI Description Table tests
fpdt | FPDT Firmware Performance Data Table test
gtdt | GTDT Generic Timer Description Table test
hest | HEST Hardware Error Source Table test
hmat | HMAT Heterogeneous Memory Attribute Table test
hpet | HPET IA-PC High Precision Event Timer Table tests
iort | IORT IO Remapping Table test
lpit | LPIT Low Power Idle Table test
madt | MADT Multiple APIC Description Table (spec compliant)
mcfg | MCFG PCI Express* memory mapped config space test
mchi | MCHI Management Controller Host Interface Table test
method | ACPI DSDT Method Semantic tests
mpst | MPST Memory Power State Table test
msct | MSCT Maximum System Characteristics Table test
msdm | MSDM Microsoft Data Management Table test
nfit | NFIT NVDIMM Firmware Interface Table test
pcc | Processor Clocking Control (PCC) test
pcct | PCCT Platform Communications Channel test
pdtt | PDTT Platform Debug Trigger Table test
phat | PHAT Platform Health Assessment Table test
pmtt | PMTT Memory Topology Table test
pptt | PPTT Processor Properties Topology Table test
rasf | RASF RAS Feature Table test
rsdp | RSDP Root System Description Pointer test
rsdt | RSDT Root System Description Table test
sbst | SBST Smart Battery Specification Table test
sdei | SDEI Software Delegated Exception Interface Table test
sdev | SDEV Secure Devices Table test
slic | SLIC Software Licensing Description Table test
slit | SLIT System Locality Distance Information test
smart_battery | ACPI smart battery device test
s3pt | S3 Performance Table test
spcr | SPCR Serial Port Console Redirection Table test
spmi | SPMI Service Processor Management Interface Description Table test
srat | SRAT System Resource Affinity Table test
stao | STAO Status Override Table test
tcpa | TCPA Trusted Computing Platform Alliance Capabilities Table test
tpm2 | TPM2 Trusted Platform Module 2 test
uefi | UEFI Data Table test
waet | WAET Windows ACPI Emulated Devices Table test
wdat | WDAT Microsoft Hardware Watchdog Action Table test
wmi | Extract and analyse Windows Management Instrumentation (WMI)
wpbt | WPBT Windows Platform Binary Table test
wsmt | WSMT Windows SMM Security Mitigations Table test
xenv | XENV Xen Environment Table tests
xsdt | XSDT Extended System Description Table test

### Batch tests

All ACPI tests listed above, plus:

Test | Description
-----|------------
apicedge | APIC edge/level test
aspm | PCIe ASPM test
autobrightness | Automated LCD brightness test
bios32 | BIOS32 Service Directory test
bios_info | Gather BIOS DMI information
bmc_info | BMC Info
clog | Scan coreboot log for errors and warnings
cpu_info | OPAL CPU Info
cpufreq | CPU frequency scaling tests
crs | Test PCI host bridge configuration using _CRS
csm | UEFI Compatibility Support Module test
dmicheck | DMI/SMBIOS table tests
dt_base | Base device tree validity check
dt_sysinfo | Device tree system information test
ebda | Test EBDA region is mapped and reserved in memory map table
fan | Simple fan tests
hda_audio | HDA Audio Pin Configuration test
interrupt | Interrupt tests
klog | Scan kernel log for errors and warnings
maxfreq | Test max CPU frequencies against max scaling frequency
maxreadreq | Test firmware has set PCI Express MaxReadReq to a higher value on non-motherboard devices
mem_info | OPAL MEM Info
microcode | Test if system is using latest microcode
mpcheck | MultiProcessor Tables tests
msr | MSR register tests
mtd_info | OPAL MTD Info
mtrr | MTRR tests
nx | Test if CPU NX is disabled by the BIOS
olog | Run OLOG scan and analysis checks
oops | Scan kernel log for Oopses
osilinux | Disassemble DSDT to check for _OSI("Linux")
pciirq | PCI IRQ Routing Table test
pnp | BIOS Support Installation structure test
power_mgmt | OPAL Processor Power Management DT Validation Tests
prd_info | OPAL Processor Recovery Diagnostics Info
reserv_mem | OPAL Reserved memory DT Validation Test
smm | SMM tests
uefibootpath | Sanity check for UEFI Boot Path Boot####
uniqueid | ACPI Unique IDs test
version | Gather kernel system information
virt | CPU Virtualisation Configuration test
wakealarm | ACPI Wakealarm tests

### Batch Experimental tests

Test | Description
-----|------------
syntaxcheck | Re-assemble DSDT and SSDTs to find syntax errors and warnings

### EBBR tests

Test | Description
-----|------------
dt_base | Base device tree validity check
esrt | Sanity check UEFI ESRT Table
uefibootpath | Sanity check for UEFI Boot Path Boot####
uefirtmisc | UEFI miscellaneous runtime service interface tests
uefirttime | UEFI Runtime service time interface tests
uefirtvariable | UEFI Runtime service variable interface tests
uefivarinfo | UEFI variable info query

### Interactive tests

Test | Description
-----|------------
ac_adapter | Interactive ac_adapter power test
battery | Battery tests
brightness | Interactive LCD brightness test
hotkey | Hotkey scan code tests
lid | Interactive lid button test
power_button | Interactive power_button button test

### Power States tests

Test | Description
-----|------------
s3 | Sleep suspend/resume test
s3power | S3 power loss during suspend test (takes minimum of 10 minutes to run)
s4 | S4 hibernate/resume test

### SBBR tests

Test | Description
-----|------------
acpitables | ACPI table headers sanity tests
dbg2 | DBG2 (Debug Port Table 2) test
dmicheck | DMI/SMBIOS table tests
gtdt | GTDT Generic Timer Description Table test
madt | MADT Multiple APIC Description Table (spec compliant)
method | ACPI DSDT Method Semantic tests
spcr | SPCR Serial Port Console Redirection Table test
uefirtmisc | UEFI miscellaneous runtime service interface tests
uefirttime | UEFI Runtime service time interface tests
uefirtvariable | UEFI Runtime service variable interface tests
xsdt | XSDT Extended System Description Table test

### Utilities

Test | Description
-----|------------
acpidump | Dump ACPI tables
cmosdump | Dump CMOS Memory
crsdump | Dump ACPI _CRS resources
dsddump | Dump ACPI _DSD (Device Specific Data)
ebdadump | Dump EBDA region
esrtdump | Dump ESRT table
gpedump | Dump GPEs
memmapdump | Dump system memory map
mpdump | Dump MultiProcessor Data
plddump | Dump ACPI _PLD (Physical Device Location)
prsdump | Dump ACPI _PRS resources
romdump | Dump ROM data
s0idle | S0IDLE FADT Low Power S0 Idle tests
tpmevlogdump | Dump Tpm2 Event Log
uefidump | Dump UEFI variables
uefivarinfo | UEFI variable info query

### Unsafe tests

Test | Description
-----|------------
securebootcert | UEFI secure boot test
uefirtauthvar | Authenticated variable tests
uefirtmisc | UEFI miscellaneous runtime service interface tests
uefirttime | UEFI Runtime service time interface tests
uefirtvariable | UEFI Runtime service variable interface tests
uefivarinfo | UEFI variable info query

### UEFI tests

Test | Description
-----|------------
csm | UEFI Compatibility Support Module test
esrt | Sanity check UEFI ESRT Table
securebootcert | UEFI secure boot test
uefibootpath | Sanity check for UEFI Boot Path Boot####
uefirtauthvar | Authenticated variable tests
uefirtmisc | UEFI miscellaneous runtime service interface tests
uefirttime | UEFI Runtime service time interface tests
uefirtvariable | UEFI Runtime service variable interface tests

### ACPI Spec Compliance tests

Test | Description
-----|------------
fadt | FADT Fixed ACPI Description Table tests
madt | MADT Multiple APIC Description Table (spec compliant)
rsdp | RSDP Root System Description Pointer test

## Test Execution Examples

One can specify one or more of these tests, for example:

```bash
sudo fwts klog checksum wakealarm s3
```

...and even mix and match with classes of tests, e.g.:

```bash
sudo fwts klog --power-states --batch-experimental
```

One can exclude tests from being run with the `-S` and `--skip-test` options. List the names of the tests in a comma separated list and fwts will skip over and ignore these tests. For example:

```bash
sudo fwts --batch --skip-test=nx,oops,smbios
```

or

```bash
sudo fwts --interactive -S lid,power_button
```

Finally, the `-a` and `--all` options allow one to run *all* the tests.

## Getting Help

fwts has two methods of getting help. Use `-?`, `-h` or `--help` options to display a short summary of available options. Alternatively, a manual is available using:

```bash
man fwts
```

## S3 and S4 Test Specific Options

While most tests have default modes of operation that cater for most use cases, some tests can be driven in different modes to perform intensive soak testing. The S3 and S4 tests have a range of options to allow one to do multiple repeats and to configure the delay times when awake and the sleep times when suspended or hibernated.

### Quirks Options

* `--s3-quirks` - Comma separated list of quirk arguments to pass to pm-suspend
* `--s4-quirks` - Comma separated list of quirk arguments to pass to pm-hibernate

Example:

```bash
sudo fwts s3 --s3-quirks=--quirk-s3-bios,--quirk-dpms-suspend
```

See `man pm-utils` for a list of available quirks.

### Multiple Test Iterations

* `--s3-multiple=N` - Run S3 tests multiple times, e.g. `--s3-multiple=250`
* `--s4-multiple=N` - Run S4 tests multiple times, e.g. `--s4-multiple=30`

By default the multiple tests is set to 1, i.e. just one cycle. These options are designed for repeated S3/S4 soak testing.

### Sleep Delay Options

* `--s3-sleep-delay=N` - Sleep N seconds between start of suspend and wakeup
* `--s4-sleep-delay=N` - Sleep N seconds between start of hibernate and wakeup

By default, fwts allows plenty of time for a suspend and a hibernate to occur before triggering a wakeup alarm.

### Device Check Options

* `--s3-device-check` - Check differences between device configurations over a suspend cycle
* `--s4-device-check` - Check differences between device configurations over a hibernate cycle

These options enable a simple device status check. Note we add a default of 15 seconds to allow wifi to re-associate. Cannot be used with `--s3-min-delay`, `--s3-max-delay` and `--s3-delay-delta`.

### Delay Range Options

* `--s3-min-delay=N` - Minimum time in seconds between suspend iterations
* `--s4-min-delay=N` - Minimum time in seconds between hibernate iterations
* `--s3-max-delay=N` - Maximum time in seconds between suspend iterations
* `--s4-max-delay=N` - Maximum time in seconds between hibernate iterations
* `--s3-delay-delta=N` - Time to be added to delay between suspend iterations
* `--s4-delay-delta=N` - Time to be added to delay between hibernate iterations

Example:

```bash
sudo fwts s4 --s3-min-delay=1 --s4-max-delay=20 --s4-delay-delta=0.25
```

## Logging

fwts has a fairly complex logging mechanism designed to capture and summarise test pass/fail status messages. By default, fwts will append its output to the log file "results.log". 

### Basic Logging Options

* `-f`, `--force-clean` - Start the log from fresh, clearing any previous log messages
* `-r`, `--results-output` - Redirect the log data to a different file
* `-` - Write output to stdout

Examples:

```bash
sudo fwts -f -r mylog.log
```

Write a new log file to mylog.log, clearing out any previous results.

```bash
sudo fwts --results-output=stderr
```

Write output to stderr.

```bash
sudo fwts -
```

Write log to stdout (can be piped or redirected).

### Log formatting controls

By default, the log file displays several columns of information:

```
line-num test-name log-data
```

One can re-configure the log output using the `--log-format` option. The available field operators are:

* `%date` - date
* `%time` - time
* `%field` - log-filter fields
* `%owner` - name of the test routine
* `%level` - test failure level
* `%line` - log line

Example:

```bash
sudo fwts --log-format="%date %time %line %owner: "
```

### Log Filtering

Use the `--log-filter` option to specify which fields you want. Available fields (use `--log-fields` to list):

* **RES** - results, end of test pass/fail/warning/aborted/skipped/info
* **ERR** - report any errors when trying to run a test
* **WRN** - report any warnings
* **INF** - information feedback from the test
* **SUM** - summary data
* **SEP** - separator fields between tests
* **NLN** - new line fields
* **ADV** - advice output
* **HED** - headings
* **TAG** - bug tags

Examples:

```bash
sudo fwts --log-filter=RES,SUM
```

To just get the results and summary.

```bash
sudo fwts --log-filter=INF,RES,ADV
```

To get results, test information, and advice.

### Log Width

* `-W`, `--log-width` - Override the log width (minimum 80 characters)

Example:

```bash
sudo fwts -W 100
```

## Progress Indicators

When fwts is writing results to a log file it will also display a test by test progress summary to stderr.

Options:

* `-q`, `--quiet` - Run silently
* `--stdout-summary` - Dump a simple PASSED/FAILED message at the end of every test
* `-D`, `--show-progress-dialog` - Pipe progress into the dialog tool

Example:

```bash
sudo fwts -D | dialog --gauge "Firmware Test Suite" 10 80
```

## Extra Tools

### Disassemble AML

The `--disassemble-aml` option will find ACPI DSDT and SSDT tables and disassemble them:

```bash
sudo fwts --disassemble-aml
```

This will produce files DSDT.dsl and SSDTx.dsl files.

### Dump System Information

The `-d`, `--dump` option will dump out several files:

* README.txt - explanation of the files
* dmesg.log - kernel message log
* dmidecode.log - SMBIOS DMI tables
* lspci.log - PCI configuration data
* acpidump.log - ACPI tables
* cpuinfo.log - CPU configuration

Example:

```bash
sudo fwts --dump
```

## Processing pre-dumped data

Some tests can take previously dumped data and process them on a different machine.

### Process Kernel Logs

The `-k` and `--klog` options allow you to specify a previously dumped log file:

```bash
fwts klog acpiinfo dmesg_common oops --klog=dmesg.log
```

### Process ACPI Tables

Use the `--dumpfile` option to process previously dumped ACPI tables:

```bash
fwts --dumpfile=acpidump.log acpitables apicinstance checksum method osilinux syntaxcheck acpidump
```

## Miscellaneous Options

* `--lspci` - Override the default path to lspci
* `-j`, `--json-data-path` - Override the path to fwts databases (default: /usr/share/fwts/)
* `-v`, `--version` - Display version and build date

Examples:

```bash
sudo fwts --lspci=/usr/bin/lspci
```

```bash
sudo fwts --json-data-path=/usr/share/fwts
```

```bash
fwts -v
```

## Which Test to Run?

Scenario | Test to run
---------|------------
Power Management | s3 s4
Gather System Information | acpidump cmosdump memmapdump romdump uefidump
Check kernel log errors | dmesg_common klog oops acpiinfo
Check BIOS tables | smbios bios32 bios_info dmi_decode
Check ACPI tables | acpitables apicinstance checksum fadt method osilinux syntaxcheck wmi
CPU + config in firmware | nx virt maxfreq microcode cpufreq cstates
Thermal + Fan | thermal_trip fan
Memory configuration | ebda mcfg mtrr os2gap dmar crs maxreadreq
Buttons, keys, events | brightness hotkey lid power_button
Power | ac_adapter battery
ACPI alarm | wakealarm
Timers + Interrupts | apicedge hpet_check
Audio Pin configuration | hda_audio
UEFI testing | uefirtmisc uefirttime uefirtvariable
