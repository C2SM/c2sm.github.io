---
date:
  created: 2026-12-01
categories:
  - ICON
  - Alps
---

# runhealth v1.0.0: health reports for HPC runs

The first stable release of [runhealth](../tools/runhealth.md) is now available and part of the C2SM tools. It reads
the batch logs of HPC jobs and reports on the outcome and the performance of each run.

<!-- more -->

## What it does

runhealth detects whether a job completed, hung or slowed down, how evenly the work was distributed across ranks, and
whether the machine was healthy. Optionally, it also checks the NetCDF model output. Code-specific patterns live in
YAML profiles; profiles for ICON and Cray MPICH are included. With version 1.0.0, the command line options, the
profile format and the `summary.json` output are stable interfaces.

## Getting started

```shell
uv tool install runhealth
runhealth santis:/path/to/logs -o report/ --open
```

## Related links

- [runhealth page](../tools/runhealth.md)
- [Documentation :material-open-in-new:](https://c2sm.github.io/runhealth/){:target="_blank"}
- [Repository at C2SM :material-open-in-new:](https://github.com/C2SM/runhealth){:target="_blank"}
- [Changelog :material-open-in-new:](https://github.com/C2SM/runhealth/blob/main/CHANGELOG.md){:target="_blank"}
