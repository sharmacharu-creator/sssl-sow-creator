# sssl-sow-creator

Cursor skill for creating Salesforce Professional Services SOWs from the opportunity's SOW template.

## Template options
1. Fixed Price Milestone (Phase-Based)
2. Fixed Capacity
3. Expert Services (uses the Standard Services template, Expert Services language only)
4. T&M Implementation Services (uses the Standard Services template, Implementation Services language and Time and Material Fees)
5. Change Order

## Setup
1. Copy the skill folder to `~/.cursor/skills/sssl-sow-creator/`.
2. Copy the five SOW template files into a local folder. The Standard Services template is the base language source for options 3 and 4.
3. Replace `<SOW_TEMPLATES_DIR>` in `SKILL.md` with that folder's path, and `<WORKSPACE_DIR>` with your working folder.

Templates are not included in this repo.
