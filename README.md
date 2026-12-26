# ECHCF-Research-Data
ECHCF research data and reproducibility package for authenticated congestion control in IoHT networks, including 1,050 Contiki-NG/Cooja simulations, source code, statistical analyses, parameter sensitivity results, and validation artifacts.
# ECHCF Research Data and Reproducibility Package

## Associated Manuscript

**An Edge-enabled Congestion-aware Healthcare Framework with Lightweight Authentication for Real-Time IoHT Monitoring**

### Authors

Rahul Kumar&#x20;

## Overview

This repository provides research data, source code, simulation configurations, statistical analysis scripts, and validation artifacts for the proposed ECHCF framework in resource-constrained Internet of Healthcare Things (IoHT) networks.

## Experimental Dataset

| Experimental Group                    | Simulation Executions |
| ------------------------------------- | --------------------: |
| Primary congestion-control evaluation |                   180 |
| GTCCF-inspired evaluation             |                    90 |
| EHCMS-inspired evaluation             |                    90 |
| Feedback-security evaluation          |                   210 |
| Parameter sensitivity analysis        |                   480 |
| Total                                 |                 1,050 |

The total includes 30 reference reruns used for reproducibility assessment rather than independent statistical samples.

## Research Artifacts

- ECHCF implementation source code
- Contiki-NG/Cooja simulation configurations
- Baseline implementations
- Raw simulation logs and processed datasets
- Parameter sensitivity analysis
- Statistical analysis scripts
- AVISPA security verification artifacts
- Firmware memory and cryptographic benchmarks
- Radio-energy and scalability evaluation results
- Reproducibility documentation and SHA-256 checksums

## Data Ethics

The datasets were generated through controlled network simulations. No real patient records or personally identifiable healthcare data were used.

## Reproducibility

The research package includes experimental configurations, random seeds, validation records, analysis scripts, and source-code evidence to support independent examination and reproduction of the reported findings.

## Release Status

Release candidate: v1.0.0-rc2.

Public distribution and licensing are subject to final author approval and third-party license compliance
