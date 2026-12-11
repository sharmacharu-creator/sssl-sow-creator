---
name: sssl-sow-creator
description: Create or update Salesforce Professional Services Statements of Work (SOWs) for SSSLs using the opportunity's SOW template and the Standard Services SOW template language while preserving exact structure, layout, formatting, and standard language. Use when an SSSL asks to draft, populate, or create an SOW from a template.
disable-model-invocation: true
---

# SSSL SOW Creator

Create an opportunity SOW by editing the exact SOW template selected by the SSSL in place. Regardless of the SOW template, the structure, layout, format, styles, and all non-editable sections must remain the exact same.

## Step 1 — Upfront Questions & Inputs

Before editing any document, confirm three inputs with the user/SSSL:

1. **Template selection** — ask the user to choose one of the five SOW options. Each option maps to a file in `<SOW_TEMPLATES_DIR>/`:

   | # | Option | Template file |
   |---|---|---|
   | 1 | `fixed milestone` (Fixed Price Milestone, Phase-Based) | `Fixed Price Milestone (Phase-Based) SOW Template.docx` |
   | 2 | `fixed capacity` | `Fixed Capacity SOW Template.docx` |
   | 3 | `expert services` | `Standard Services SOW Template - English (9) - no conditions.docx`, Expert Services language only |
   | 4 | `t&m implementation services` | `Standard Services SOW Template - English (9) - no conditions.docx`, Implementation Services language plus Time and Material Fees |
   | 5 | `change order` | `Change Order Master Template (Global-English) (1).docx` |

   Options 3 and 4 both clone the Standard Services template. The language used depends on the selected option and the products in focus. If the chosen template is not in `<SOW_TEMPLATES_DIR>/`, ask the SSSL to provide or copy it there.

2. **Products in focus** — ask the user to confirm the Salesforce products in scope (e.g., Sales, Service, RCA, MCA, or any other) so you can pull the matching product language from the Standard Services template.

3. **Discovery & Scopezilla inputs** — gather the Scopezilla files, shared project folders, discovery notes, and all outputs including the DD. If not provided, ask the user/SSSL to add or share them before drafting.

## Base Language Source (Standard Services SOW Template)

Use `Standard Services SOW Template - English (9) - no conditions.docx` in `<SOW_TEMPLATES_DIR>/` as the base language for products and services. It contains language for all products and services, the Implementation Services and Expert Services sections, and the Time and Material and fixed-fee terms.

- **Options 1, 2, and 5** may use product language from the Standard Services template, matched to the products in focus, regardless of the SOW template.
- **Option 3 (expert services)** uses only the language in the Expert Services section of the Standard Services template. Do not pull Implementation Services language into an expert services SOW.
- **Option 4 (T&M implementation services)** uses the Implementation Services language matched to the products in focus, and the Time and Material Fees section.

Layer the opportunity-specific scope from the Scopezilla files, discovery notes, and DD on top of the matched base language.

## Strict Editing Rules

Edit **only** the areas below. Regardless of the SOW template, do not touch or tweak any other section, heading, table, header/footer, numbering, style, or legal clause.

### 1. Customer’s Goals

Edit the customer-specific goals in **Customer’s Goals**, keeping this opening language **verbatim and untouched**:

> The Customer’s high-level business objectives for these Professional Services are summarized below.  These objectives are for informational purposes only and not an obligation of Customer or SFDC.  
> Customer's goals are to modernize their corporate RFP operating model through scalable, AI-assisted workflow orchestration that helps to:

### 2. Implementation Services (Options 1, 2, 4, 5 where applicable)

Edit the customer-specific scope and capabilities in **Implementation Services** using the matched base language + Scopezilla/discovery/DD inputs, keeping this opening language **verbatim and untouched**:

> SFDC will configure the Application as outlined below (“Implementation Services”) using SFDC’s delivery methodology designed to deliver incremental capabilities through a structured, collaborative process with Customer.

For option 3 (expert services), edit the **Expert Services** section using only the expert services language, keeping that section’s existing lead-in text verbatim. Do not apply the Implementation Services lead-in to an expert services SOW.

### 3. Schedule

**Only** add the timelines to the **Schedule** section. Do not alter surrounding schedule boilerplate or terms.

### 4. Scope Assumptions & Scope Exclusions (Additive Only — Never Remove Base Language)

You **may add** opportunity-specific Scope Assumptions and Scope Exclusions (sourced from Scopezilla, discovery notes, DD, or the matched base language), but **never remove or modify** the base template language below.

**Base Scope Assumptions (keep verbatim and intact):**

> Scope may be constrained by the complexity of the Customer’s technical requirements and data models, as well as the functionality and capabilities of the Application. 
> Standard capabilities will be used where reasonably possible.
> Clicks-not-code configuration will be used where reasonably possible.
> Custom code will be used only if SFDC deems it necessary and agreed to with the [Customer] Technology team.

**Base Scope Exclusions (keep verbatim and intact):**

> Data Cleansing & Remediation: Historical data extraction, deduplication, or manual data scrubbing in source systems prior to ingestion.
> Custom APIs
> Mobile app configuration
> Human Centered Change or education services
> Change management services
> Performance testing and optimization.
> Non-functional requirements, including but not limited to security compliance, accessibility standards, regulatory certifications.
> Ongoing support, maintenance, and future enhancements

## Output Format

The output **must** be a `.docx` file built directly by copying and editing the exact selected template from `<SOW_TEMPLATES_DIR>/` — never a Markdown file, HTML file, PDF, or a newly generated Word document from scratch. Every font, style, margin, header, footer, table, and numbering scheme from the reference template must be preserved verbatim. Options 3 and 4 both start from the Standard Services template file.

## Execution Workflow

1. Confirm the template option (1–5), products in focus, and Scopezilla/discovery/DD inputs.
2. Copy the exact selected `.docx` template from `<SOW_TEMPLATES_DIR>/` to a new opportunity output file — never overwrite the master template.
3. Read the matching product language from the Standard Services template (applying the option rules above) and combine it with the Scopezilla/discovery/DD inputs.
4. Edit the copied `.docx` in place (via `python-docx` / OOXML) to preserve exact fonts, styles, numbering, headers, footers, and tables:
   - Populate **Customer’s Goals** below the verbatim exception text.
   - Populate **Implementation Services** (or **Expert Services** for option 3) below the verbatim exception text, using the matched base language and opportunity scope.
   - Add **timelines only** to the **Schedule** section.
   - Keep all base **Scope Assumptions** and **Scope Exclusions** verbatim; append any opportunity-specific assumptions/exclusions beneath them without removing base language.
   - Leave all other sections untouched.
5. **Verify before finishing:**
   - Confirm both verbatim exception passages and all base Scope Assumptions and Scope Exclusions remain intact.
   - Confirm only `Customer’s Goals`, `Implementation Services` / `Expert Services`, `Schedule` (timelines only), and additive `Scope Assumptions` / `Scope Exclusions` were modified.
   - For option 3, confirm no Implementation Services language was used.
   - Return the output `.docx` path and a concise summary of the edits.
