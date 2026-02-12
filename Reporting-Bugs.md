# Reporting Bugs and Feature Requests

## Reporting Bugs

If you want to report a bug about FWTS or FWTS-Live, please follow these steps:

1. **File the bug** against the [FWTS Project](https://launchpad.net/fwts) in Launchpad

2. **Provide version information** - Specify which version of FWTS or FWTS-Live this bug was identified in

3. **Provide reproduction steps** - Include the steps to reproduce the bug and attach the **results.log** file

4. **For ACPI-related bugs** - Please also provide the **acpidump**:
   ```bash
   sudo acpidump > acpidump.log
   ```
   or
   ```bash
   sudo fwts --dump
   ```

5. **For FWTS-Live bugs** - Add the prefix **[FWTS-Live]** to the bug's subject line

## Feature Requests

If you want to request a new feature in FWTS or FWTS-Live, please do the following:

1. **File a bug** against the [FWTS Project](https://launchpad.net/fwts) in Launchpad

2. **Add the prefix** **[FEAT]** to the bug's subject line

3. **Provide detailed description** about the feature you're requesting in the bug description

4. **For FWTS-Live features** - Add the prefix **[FWTS-Live]** to the bug's subject line

## See Also

* [Bug Prefix Guideline](Bug-Prefix-Guideline) - Understanding bug prefixes used by the FWTS team
