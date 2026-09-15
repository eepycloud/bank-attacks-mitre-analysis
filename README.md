[bank-attacks-README.md](https://github.com/user-attachments/files/32240302/bank-attacks-README.md)
# Bank Cyberattacks Analysis with MITRE ATT&CK (Alteryx + Tableau)

Business intelligence project analysing cyberattack scenarios targeting banks, mapping them to the MITRE ATT&CK framework and measuring detection and mitigation coverage.

## Live dashboard
Interactive version on Tableau Public: https://public.tableau.com/views/bank-attacks-mitre-analysis/CyberAttackLandscape

## Overview
The aim was to turn a messy catalogue of attack scenarios into a clean, analysable dataset and a dashboard that shows which attack types are most common, how many map to a known MITRE technique, and how well they are covered by detection and solutions.

## Data
Public cyberattack scenarios dataset (attacks targeting banks). Combined `Attack_Dataset.csv` with `attack_part1.csv`, `attack_part2.csv`, and `attack_part3.csv` into `attack_clean.csv`.
Source: <paste the dataset link you downloaded it from>
> The raw CSVs are not stored in this repo. Download them from the source and place them in a local `Datasets/` folder.

Key fields: Attack Type, Category, Impact, Target Type, Vulnerability, Tools Used, Detection Method, Solution, MITRE Technique, Tags.

## Data preparation (Alteryx)
- Combined the source files into one dataset and standardised the fields.
- Extracted the MITRE technique ID (pattern T followed by four digits) from the free text `MITRE Technique` field using regex, and flagged rows with no valid technique as unmapped.
- Created flags for whether a detection method and a solution were present (`has_detection`, `has_solution`).
- Counted how many tools were involved in each attack from the `Tools Used` field.

## Dashboard (Tableau)
- Attack Types
- Attacks by Category
- Top MITRE Techniques
- MITRE Mapped percentage
- Detection Rate and Detection coverage
- Solution Rate

## Screenshots
![Alteryx workflow](Screenshots/alteryx_flow.png)
![Attacks dashboard](Screenshots/dashboard.png)

## Tech stack
Alteryx Designer, Tableau

## Files
- `task 2.yxmd` Alteryx workflow
- `task 2.twb` Tableau workbook, and `bank-attacks-mitre-analysis.twbx` (packaged version that opens with the data bundled in)
- `Screenshots/` dashboard and workflow images
