File Access Policy Analyzer
===

# Introduction

## What is the File Access Policy Analyzer?

This application consists of several GUI tools that support configuration and management of fapolicyd...

---

# Trust Administration

## System Trust

## File Trust

## Trust.d support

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
