# Bank Cyberattacks × MITRE ATT&CK (Alteryx + Tableau)

BI project that turns a messy catalogue of bank-targeted cyberattack scenarios into a clean dataset, maps each attack to the MITRE ATT&CK framework, and measures detection and mitigation coverage.

**[Live dashboard on Tableau Public](https://public.tableau.com/views/bank-attacks-mitre-analysis/CyberAttackLandscape)**

![Attacks dashboard](Screenshots/dashboard.png)

## Overview

Questions the dashboard answers:

- Which attack types and categories are most common?
- How many attacks map to a known MITRE technique, and which techniques appear most?
- How many attacks have a documented detection method and a solution?

## Data

A public cyberattack scenarios dataset, combined with additional scenario files (`attack_part1–3.csv`) and modified for this project to focus on attacks targeting banks.

Key fields: Attack Type, Category, Impact, Target Type, Vulnerability, Tools Used, Detection Method, Solution, MITRE Technique, Tags.

The raw CSVs are not stored in the repo. The cleaned data is included in `attack_clean.hyper` and the packaged `.twbx` workbook.

## Data preparation (Alteryx)

- Combined the four source files and standardised the fields
- Extracted MITRE technique IDs (`T` + four digits) from free text with regex, flagging rows with no valid technique as unmapped
- Created `has_detection` and `has_solution` flags
- Counted the number of tools involved in each attack

![Alteryx workflow](Screenshots/alteryx_flow.png)

## Dashboard (Tableau)

| View | Shows |
|---|---|
| Attack types | Most frequent attack types |
| By category | Attack volume per category |
| Top MITRE techniques | Most common mapped techniques |
| MITRE mapped % | Share of attacks with a valid technique ID |
| Detection rate | Share of attacks with a documented detection method |
| Solution rate | Share of attacks with a documented mitigation |

## Files

| File | Description |
|---|---|
| `bank-attacks.yxmd` | Alteryx workflow |
| `bank-attacks.twb` | Tableau workbook |
| `bank-attacks-mitre-analysis.twbx` | Packaged workbook with data bundled (opens directly in Tableau) |
| `attack_clean.hyper` | Cleaned data extract |
| `Screenshots/` | Dashboard and workflow images |

## Tech

Alteryx Designer · Tableau · Regex
