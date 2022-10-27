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

The GUI contains a text based rule editor that provides text highlighting and rules.d flattening to improve the rule editing experience.



## Rule Viewer

The tree view of rules bridges some gaps in rendering of rules within the text editor.  The ability to provide the flattened rule id and perform mouse operations on specific rules is currently limited to this view.

## Flattening of rules.d

Within the rules.d directory there may be many files each of which can contain many rules.  Determining the order of rules while editing from one of these files can be difficult due to the limited context while viewing a single file.

The editor provides a convenience of flattening all files within rules.d into a single editing view.  Delimiters are inserted to the text view to allow identification and manipulation of multiple file content from the single text view.

## File markers

The file delimeters in the editor are referred to as file markers.  These annotate the content of the editor to inform it where to break files when writing to disk.


File markers consist of the file name wrapped in square braces

`[01-my.rules]`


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
