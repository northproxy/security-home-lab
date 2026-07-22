# 13 -- GitHub Project Structure

# Security Home Lab GitHub Repository Design

## Overview

This document defines the recommended final structure of the Security
Home Lab GitHub repository.

The goal is to present the project as a professional Blue Team /
Detection Engineering portfolio.

Repository principles:

-   Clear documentation
-   Reproducible setup
-   Separation of public and private data
-   Traceable security evidence
-   Professional naming conventions

------------------------------------------------------------------------

# Recommended Repository Structure

    SECURITY-HOME-LAB

    │
    ├── README.md
    │
    ├── docs/
    │   │
    │   ├── 01-plan.md
    │   ├── 02-architecture.md
    │   ├── 03-setup-guide.md
    │   ├── 03_2-setup-guide-detailed.md
    │   ├── 04-lessons-learned.md
    │   ├── 05-logbook.md
    │   ├── 06-mitre-attack-mapping.md
    │   ├── 07-detection-use-cases.md
    │   ├── 08-incident-response-workflow.md
    │   ├── 09-threat-hunting-queries.md
    │   ├── 10-security-dashboard-design.md
    │   ├── 11-security-control-matrix.md
    │   └── 12-project-evidence-index.md
    │
    ├── detections/
    │   │
    │   ├── spl-queries.md
    │   └── sigma/
    │
    ├── sysmon/
    │   │
    │   └── sysmon-config.xml
    │
    ├── splunk/
    │   │
    │   ├── inputs.conf
    │   ├── props.conf
    │   └── saved-searches.md
    │
    ├── screenshots/
    │   │
    │   ├── architecture/
    │   ├── sysmon/
    │   ├── splunk/
    │   └── alerts/
    │
    ├── threat-hunting/
    │   │
    │   └── hunt-queries.md
    │
    ├── reports/
    │   │
    │   └── validation-results.md
    │
    ├── .gitignore
    │
    └── LICENSE

------------------------------------------------------------------------

# Public Repository Content

The following content should be published:

## Documentation

    docs/

Contains:

-   Architecture
-   Installation guides
-   Detection documentation
-   MITRE mapping
-   Incident workflow

------------------------------------------------------------------------

## Detection Content

Publish:

    detections/

Contains:

-   SPL queries
-   Sigma rules
-   Detection logic

------------------------------------------------------------------------

## Configuration Examples

Publish:

    sysmon/
    splunk/

Only include:

-   sanitized configuration
-   example settings
-   no credentials

------------------------------------------------------------------------

## Screenshots

Publish:

    screenshots/

Recommended:

-   architecture diagrams
-   Splunk searches
-   alert results
-   validation evidence

------------------------------------------------------------------------

# Private Content

Do NOT publish:

    local/

    passwords/
    credentials/
    *.key
    *.pem
    *.conf with secrets
    VM snapshots

------------------------------------------------------------------------

# .gitignore Recommendation

Example:

    # Private notes
    local/

    # Credentials
    *.password
    *.secret
    *.key
    *.pem

    # Virtual machines
    *.vdi
    *.vmdk
    *.ova

    # Temporary files
    *.tmp
    *.log

    # Splunk internal files
    splunk/var/

------------------------------------------------------------------------

# Documentation Naming Convention

Recommended:

    NN-document-name.md

Examples:

    01-plan.md
    02-architecture.md
    03-setup-guide.md

Benefits:

-   Easy navigation
-   Clear project phases
-   Professional appearance

------------------------------------------------------------------------

# README Structure

The root README should contain:

    1. Overview

    2. Architecture

    3. Tools Used

    4. Implemented Detections

    5. MITRE ATT&CK Coverage

    6. Validation Results

    7. Screenshots

    8. Future Improvements

Detailed information should remain in:

    docs/

------------------------------------------------------------------------

# Evidence Organization

Recommended:

    screenshots/

    architecture/
        lab-topology.png

    sysmon/
        event-id-1.png
        event-id-13.png

    splunk/
        index-windows.png
        search-results.png

    alerts/
        whoami-alert.png
        registry-alert.png

------------------------------------------------------------------------

# Git Workflow

Recommended workflow:

    main
     |
     |
    documentation updates
     |
     |
    feature branches
     |
     |
    pull request
     |
     |
    merge

Example:

    feature/add-sysmon-detection
    feature/update-dashboard
    feature/add-sigma-rule

------------------------------------------------------------------------

# Portfolio Presentation Checklist

Before publishing:

## Documentation

\[x\] README completed

\[x\] Architecture documented

\[x\] Setup guide available

\[x\] Detection use cases documented

\[x\] MITRE mapping included

## Technical Evidence

\[x\] Sysmon events validated

\[x\] Splunk ingestion verified

\[x\] Alerts tested

\[x\] Screenshots collected

## Security Quality

\[x\] No credentials exposed

\[x\] No private data uploaded

\[x\] Configurations sanitized

------------------------------------------------------------------------

# Final Repository Goal

The final repository should demonstrate:

    Security Engineering Knowledge
                +
    SIEM Experience
                +
    Detection Development
                +
    MITRE ATT&CK Understanding
                +
    Documentation Skills

This structure represents a complete Blue Team Detection Engineering
portfolio project.
