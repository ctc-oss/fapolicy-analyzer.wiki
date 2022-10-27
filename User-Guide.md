File Access Policy Analyzer
===

# Introduction

## What is the File Access Policy Analyzer?

This application consists of several GUI tools that support configuration and management of fapolicyd.

---

# Trust Administration

## System Trust

System trust is sourced from the RPM database on the host machine.  The file locations are checked for size and sha256 hash to check for trust status as fapolicyd would.  The GUI highlights the untrusted files in red while trusted are in green.

Known issue:  large RPM databases can take some time to load on single core machines.  The system trust code does utilize additional cores so there will be a linear drop in loading time as more cores are available.

From this view you are able to resolve trust issues by adding files with discrepancies to the ancillary trust.

## Ancillary Trust

In addition to the RPM database, fapolicyd can source trust from a text file or collection of text files.  In the GUI we call this trust Ancillary trust.

From this view you are able to add additional files or directories of files that will add to system trust when the files are not know, or override it if the file was already in the rpm db.


## Trust.d support

Ancillary trust currently only supports the single file configuration.  Near term improvements are planned to add support for the trust.d backend.

---

# Rules Administration

## Rule Editor

## Rule Viewer

## Flattening of rules.d

## File markers

---

# Policy Profiler

## How the Profiler works

Take fapolicyd offline
Restart fapolicyd service in debug mode, redirecting logs
Execute an application
Take profiling fapolicyd offline
Restart standard fapolicyd service
Send the logs to the Policy Analyzer

## Configuring a profiler session

## Profiling an application

## Analyzing after profiling



---

# Policy Analyzer

## Debug logs

## Syslog

## Audit log

## Reconciling trust

---

# Deployment

## What happens during deployment

## Rolling back a deployment

---

# Fapolicyd service control

## Start and Stop

## Fapolicyd-proof control

DBUS, no disk access, functions even against deny+any+all+all

---

# Session management

## Saving edits that have not been deployed

## Restoring edits saved to a file
