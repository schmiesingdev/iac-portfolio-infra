# iac-portfolio-infra

Infrastructure-as-Code definitions for the schmiesing.dev portfolio deployment — every cloud resource defined in version-controlled code, provisionable with a single command.

## Purpose

Deploying a web application by clicking through a cloud dashboard is not reproducible, auditable, or recoverable in a disaster. This project defines the entire infrastructure for schmiesing.dev as code: the hosting platform, database, DNS records, and environment configuration are all declared explicitly and can be stood up from scratch without manual steps.

The goal is an IaC setup where:

- Every cloud resource (hosting project, database, domain, environment variables) is declared in code
- A single command provisions or updates the full stack
- State is tracked so the tool knows what exists and what needs to change
- Destroying and recreating the environment is a deliberate, reversible operation
- Changes to infrastructure go through the same review process as application code

## Scope

This covers the infrastructure layer only — not the application code. It is intended to complement the portfolio application repository, not replace it.

## What This Project Is Meant to Demonstrate

- Infrastructure-as-Code as an engineering discipline
- Cloud resource management through code rather than manual configuration
- Reproducible environment setup and disaster recovery readiness
- Treating infrastructure changes with the same rigor as application changes
- Cloud operations skills beyond deploying from a UI

## Status

Work in progress. See issues and project board for planned milestones.
