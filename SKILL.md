---
name: sssl-sow-creator
description: Create or update Salesforce Professional Services Statements of Work (SOWs) for SSSLs using the opportunity's SOW template and the CSG ProServ Standard Language Library (SLL) while preserving exact structure, layout, formatting, and standard language. Use when an SSSL asks to draft, populate, or create an SOW from a template.
disable-model-invocation: true
---

# SSSL SOW Creator

Create an opportunity SOW by editing the exact SOW template selected by the SSSL in place. Regardless of the SOW template, the structure, layout, format, styles, and all non-editable sections must remain the exact same.

## Step 1 — Upfront Questions & Inputs

Before editing any document, confirm three inputs with the user/SSSL:

1. **Template selection** — ask the user to choose one of the five template options from `<SOW_TEMPLATES_DIR>/`:
   - `fixed milestone`
   - `fixed capacity`
   - `expert services`
   - `implementation services`
   - `change order`
   Use the exact template file copied into `<SOW_TEMPLATES_DIR>/` for the chosen option. (If the chosen template is not yet in that folder, ask the SSSL to provide or copy it there.)
2. **Products in focus** — ask the user to confirm the Salesforce products in scope (e.g., Sales, Service, RCA, MCA, or any other) so you can pull the right base language from the **SLL (Scope Language Library)**.
3. **Discovery & Scopezilla inputs** — gather the Scopezilla files, shared project folders, discovery notes, and all outputs including the DD. If not provided, ask the user/SSSL to add or share them before drafting.

## Base Language Source (SLL)

Use `<SOW_TEMPLATES_DIR>/CSG ProServ Standard Language Library (for SOWs).docx` (SLL) as the **base scope language** matched to the confirmed products in focus (Sales, Service, RCA, MCA, etc.), then layer the opportunity-specific scope from the Scopezilla files, discovery notes, and DD on top of that base language.

## Strict Editing Rules

Edit **only** the three areas below. Regardless of the SOW template, do not touch or tweak any other section, heading, table, header/footer, numbering, style, or legal clause.

### 1. Customer’s Goals

Edit the customer-specific goals in **Customer’s Goals**, keeping this opening language **verbatim and untouched**:

> The Customer’s high-level business objectives for these Professional Services are summarized below.  These objectives are for informational purposes only and not an obligation of Customer or SFDC.  
> Customer's goals are to modernize their corporate RFP operating model through scalable, AI-assisted workflow orchestration that helps to:

### 2. Implementation Services

Edit the customer-specific scope and capabilities in **Implementation Services** using the SLL base language + Scopezilla/discovery/DD inputs, keeping this opening language **verbatim and untouched**:

> SFDC will configure the Application as outlined below (“Implementation Services”) using SFDC’s delivery methodology designed to deliver incremental capabilities through a structured, collaborative process with Customer.

### 3. Schedule

**Only** add the timelines to the **Schedule** section. Do not alter surrounding schedule boilerplate or terms.

### 4. Scope Assumptions & Scope Exclusions (Additive Only — Never Remove Base Language)

You **may add** opportunity-specific Scope Assumptions and Scope Exclusions (sourced from Scopezilla, discovery notes, DD, or SLL), but **never remove or modify** the base template language below.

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

The output **must** be a `.docx` file built directly by copying and editing the exact selected template from `<SOW_TEMPLATES_DIR>/` — never a Markdown file, HTML file, PDF, or a newly generated Word document from scratch. Every font, style, margin, header, footer, table, and numbering scheme from the reference template must be preserved verbatim.

## Execution Workflow

1. Confirm template choice (`fixed milestone`, `fixed capacity`, `expert services`, `implementation services`, or `change order`), products in focus, and Scopezilla/discovery/DD inputs.
2. Copy the exact selected `.docx` template from `<SOW_TEMPLATES_DIR>/` to a new opportunity output file — never overwrite the master template.
3. Read the matching product sections from the SLL (`CSG ProServ Standard Language Library (for SOWs).docx`) and combine with the Scopezilla/discovery/DD inputs.
4. Edit the copied `.docx` in place (via `python-docx` / OOXML) to preserve exact fonts, styles, numbering, headers, footers, and tables:
   - Populate **Customer’s Goals** below the verbatim exception text.
   - Populate **Implementation Services** below the verbatim exception text using SLL base language + opportunity scope.
   - Add **timelines only** to the **Schedule** section.
   - Keep all base **Scope Assumptions** and **Scope Exclusions** verbatim; append any opportunity-specific assumptions/exclusions beneath them without removing base language.
   - Leave all other sections untouched.
5. **Verify before finishing:**
   - Confirm both verbatim exception passages and all base Scope Assumptions and Scope Exclusions remain intact.
   - Confirm only `Customer’s Goals`, `Implementation Services`, `Schedule` (timelines only), and additive `Scope Assumptions` / `Scope Exclusions` were modified.
   - Return the output `.docx` path and a concise summary of the edits.
