# User Guide Template

This file defines the reusable output structure for user guide documents. It keeps only template-oriented content such as document sections, headings, expected content blocks, and the fields that must be filled for each section.

## 1. Template purpose

- Create user guide documents using one consistent structure.
- Keep document sections consistent across projects and modules.
- Make required headings and fill-in fields explicit.
- Support repeatable drafting, review, and maintenance of user guide documents.

## 2. Naming and scope conventions

- Suggested document naming:
  - `ProjectName_User_Guide_vX.Y.docx`
  - `ProjectName_[PortalName]_User_Guide_vX.Y.docx`
- The document scope should be clearly defined:
  - by user role
  - by portal or module
  - by release version
- If the system supports multiple roles, the guide may be split into separate files per role when needed.

## 3. Recommended document structure

Use the following structure for a complete user guide:

1. `Cover / Title Page`
2. `Document Information`
3. `Table of Contents`
4. `Introduction`
5. `Main Functional Sections`
6. `Additional Information`
7. `Appendix` when needed

## 4. Full document template

Copy the framework below when creating a new user guide.

```md
# [SYSTEM / PORTAL NAME]
## USER GUIDE - [ROLE / AUDIENCE]

[Module or portal name]
Version [X.Y] - [DD Month YYYY]

Add screenshots that match the approved production interface.

---

# Document Information

## Revision History

| Version | Date | Author | Summary of Changes |
|---|---|---|---|
| [X.Y] | [DD Month YYYY] | [Name] | [Initial draft / Updated feature scope / Revised screenshots] |

## Document Owner

| Item | Value |
|---|---|
| Project / Product | [Project name] |
| Portal / Module | [Portal or module name] |
| Primary Audience | [Customer / Admin / Staff / Vendor / Driver / etc.] |
| Prepared by | [Name / Team] |
| Reviewed by | [Name / Team] |
| Approved by | [Name / Team] |

---

# Table of Contents

1. Introduction
2. [Section name]
3. [Section name]
4. Additional Information

---

# Introduction

## Purpose

This guide explains how [target user] uses [system / portal name] to [main business goal].

## Scope and Conventions

- Interface menus, buttons, fields, tabs, and links are shown in bold.
- Text in [brackets] must be replaced with project-specific content.
- Screenshots must match the approved environment and current UI.
- If a flow differs by role, state the role-specific behavior clearly.
- Do not include implementation details unless they directly affect the user action.

## Prerequisites

- [Device / browser / internet requirement]
- [Account / access requirement]
- [Business data or setup requirement]

---

# [Main Section 1]

## [Sub-section / Feature / Screen name]

Purpose: [Explain why the user performs this task.]

Precondition: [Optional. State what must already exist before the user can start.]

Steps:
- [Step 1]
- [Step 2]
- [Step 3]
- [Step 4]

Expected Result: [Explain the successful outcome visible to the user.]

Notes:
- [Optional business note]
- [Optional validation note]
- [Optional warning or limitation]

Screen Reference: [FIG-XXX or screenshot name]

Screen Description:
- [Component name]: [Business meaning / what the user sees or uses]
- [Component name]: [Business meaning / what the user sees or uses]
- [Component name]: [Business meaning / what the user sees or uses]

---

## [Sub-section / Child flow name]

Purpose: [Explain why this sub-flow exists.]

Precondition: [Optional]

Steps:
- [Step 1]
- [Step 2]
- [Step 3]

Expected Result: [Outcome]

Screen Reference: [FIG-XXX]

Screen Description:
- [Component name]: [Description]
- [Component name]: [Description]

---

# [Main Section 2]

## [Feature / Process name]

Purpose: [Purpose]

Precondition: [Optional]

Steps:
- [Step 1]
- [Step 2]
- [Step 3]

Expected Result: [Outcome]

Notes:
- [Business rule / exception / caution]

Screen Reference: [FIG-XXX]

Screen Description:
- [Field / button / section]: [Description]
- [Field / button / section]: [Description]

---

# Additional Information

## [Topic]

Purpose: [Optional summary]

Details:
- [Reference information]
- [Business explanation]
- [Support or escalation note]

---

# Appendix

## Glossary

| Term | Meaning |
|---|---|
| [Term] | [Definition] |

## Related Documents

| Document | Purpose |
|---|---|
| [SRS / Wireframe / Policy / SOP] | [How it supports this guide] |
```

## 5. Required content blocks for each functional section

Use this template for each screen or each user task.

```md
## [X.Y Feature or screen name]

Purpose: [State why this task or screen exists.]

Precondition: [If applicable. Example: The user is already signed in; The order already exists; At least one product is already in the cart.]

Steps:
- Open **[Menu / Module / Page]**.
- Select **[Button / Link / Tab]**.
- Enter or update **[Field / Information]**.
- Confirm **[Action]**.

Expected Result: [State the visible outcome after the user completes the steps.]

Notes:
- [Business rule]
- [Validation rule]
- [Exception / fallback behavior]
- [Security or privacy reminder]

Screen Reference: [FIG-XXX: screen title]

Screen Image:
- [Insert the mapped screenshot or figure for this exact screen, state, or flow immediately before the description block.]

Screen Description:
- **[Component name]**: [State what this component is and what content should be described here.]
- **[Component name]**: [State what this component is and what content should be described here.]
- **[Component name]**: [State what this component is and what content should be described here.]
```

## 6. Templates for common content types

### 6.1. Overview screen / dashboard / homepage

```md
## [Screen name]

Purpose: [Summarize the purpose of this overview screen.]

Steps:
- Open **[System URL / Menu]**.
- Review the main navigation areas.
- Select the required section, widget, banner, tab, or shortcut.

Expected Result: [State the navigation or information outcome the user reaches.]

Screen Reference: [FIG-XXX]

Screen Image:
- [Insert the screenshot for this overview screen here.]

Screen Description:
- **Header / Top Bar**: [Description]
- **Navigation Menu**: [Description]
- **Banner / Shortcut / Widget**: [Description]
- **Footer / Support Area**: [Description]
```

### 6.2. Create / registration / update form

```md
## [Form name]

Purpose: [State what record or information the user can create or update.]

Precondition: [State the required access or prerequisite data if applicable.]

Steps:
- Open the **[Form name]** screen.
- Enter the required information.
- Enter optional information if needed.
- Select **[Save / Submit / Continue]**.

Expected Result: [State the save outcome and destination view.]

Notes:
- [State required field rules if relevant.]
- [State validation behavior if relevant.]
- [State file upload constraints if relevant.]

Screen Reference: [FIG-XXX]

Screen Image:
- [Insert the screenshot for this form here.]

Screen Description:
- **[Required field]**: [Description]
- **[Optional field]**: [Description]
- **[Save / Submit button]**: [Description]
```

### 6.3. List, search, filter, and sort

```md
## [List screen name]

Purpose: [State what type of records the user can find or review here.]

Steps:
- Open the **[List name]** screen.
- Enter a search keyword if needed.
- Select filters or a sort option.
- Review the returned results.
- Select a row to view details if needed.

Expected Result: [State the result returned after search, filter, or sort.]

Screen Reference: [FIG-XXX]

Screen Image:
- [Insert the screenshot for this list screen here.]

Screen Description:
- **Search Bar**: [Description]
- **Filter Panel**: [Description]
- **Sort Control**: [Description]
- **Result List / Table**: [Description]
- **Pagination**: [Description]
```

### 6.4. Detail view and status tracking

```md
## [Detail screen name]

Purpose: [State what detailed information or status the user can review.]

Steps:
- Open the related list.
- Select **[View Details / Detail link / ID]**.
- Review the summary information, detailed information, and history if available.
- Perform any allowed actions for the record.

Expected Result: [State what the user can review or do after opening the detail view.]

Notes:
- [List visible status states if applicable.]
- [Describe action lock or unlock conditions if applicable.]

Screen Reference: [FIG-XXX]

Screen Image:
- [Insert the screenshot for this detail or status-tracking screen here.]

Screen Description:
- **Status Timeline / Status Badge**: [Description]
- **General Information**: [Description]
- **Action Buttons**: [Description]
- **History / Audit / Related Info**: [Description]
```

## 7. Template completion checklist

- The target audience and document scope have been filled in.
- The version and revision history have been updated.
- The table of contents matches the heading structure actually used.
- Every important function includes a `Purpose`.
- Any section that needs prior conditions includes a `Precondition`.
- Every major flow includes an `Expected Result`.
- Screen references and screenshot placeholders have been filled where needed.
- Screen description blocks have been completed for screens that need them.
- Unused optional sections have been removed or intentionally left out.

## 8. Suggested application for Union Chemist

When using this template for Union Chemist, the guide can be split into the following groups if the scope is large:

- Customer storefront user guide
- Backend staff user guide
- Prescription management user guide
- Order and quotation operations guide
- Admin configuration guide

If the guide is written only for a small module, keep the same overall structure but remove sections that are not needed.
