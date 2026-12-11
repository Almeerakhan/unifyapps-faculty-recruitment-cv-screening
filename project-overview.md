# Ajman University -- Faculty Recruitment CV Screening POC

> **Project:** Faculty Recruitment CV Screening Proof of Concept (POC)\
> **Platform:** UnifyApps\
> **Document:** Project Overview\
> **Reference scope:** *Ajman University Faculty Recruitment CV
> Screening POC -- Process Flow, Scope Architecture and Draft
> Wireframes*, Draft v1.0, 10 September 2026

## 1. Project Overview

The Ajman University (AU) Faculty Recruitment CV Screening POC is
designed to streamline the preparation and review of candidate
applications for a selected academic vacancy. It demonstrates how a
recruitment team can use a centralized application workspace and
AI-assisted automation to process CVs, extract candidate information,
identify missing details, validate research and university-ranking
information, and prepare a shortlist of verified candidates.

The proposed POC starts after CVs have been collected for a selected
vacancy. It focuses on the CV screening and preparation activities
rather than the complete recruitment lifecycle.

The scope document describes an initial demonstration using
approximately 100 CVs from a previous vacancy, together with one or two
dummy candidate CVs that have real email addresses for controlled email
demonstrations.

## 2. Business Problem

The existing screening process involves several manual activities that
become difficult to manage when a vacancy receives a large number of
applications. The scope document identifies the following challenges:

-   **High application volume:** A single vacancy may receive
    approximately 400--500 CVs.
-   **Manual CV data extraction:** Recruitment staff manually review CVs
    and transfer candidate information into spreadsheets.
-   **Limited download tracking:** Downloaded CV batches may not be
    clearly distinguished from newly received applications.
-   **Manual research verification:** Research profiles, H-index values
    and citation counts require repeated external lookups and identity
    matching.
-   **Manual university ranking checks:** The ranking of a candidate's
    terminal-degree university is checked separately using QS and Times
    Higher Education (THE) sources.
-   **Incomplete candidate information:** Details such as date of birth,
    nationality, language information, university and graduation year
    may be missing.
-   **Manual communication:** Requests for missing information and
    interview invitations are prepared and sent manually.

These activities create repetitive work for the recruitment team and
make it harder to maintain a consistent, traceable screening process.

## 3. POC Objectives

The POC aims to automate and organize the CV screening preparation cycle
for one selected AU academic vacancy.

Its objectives are to:

1.  Load candidate CVs against a selected vacancy.
2.  Detect duplicate CV files before importing candidate records.
3.  Extract candidate and academic metadata from CVs.
4.  Identify records with missing mandatory information.
5.  Demonstrate a controlled missing-information email and reply flow
    through Gmail.
6.  Validate candidate research metrics and the ranking of the
    terminal-degree university.
7.  Make verified candidate records available for filtering and
    shortlisting.
8.  Provide an Excel export containing candidate information and
    traceability notes.
9.  Prepare and send a controlled interview email to a dummy shortlisted
    candidate.
10. Maintain an audit trail of user and system actions.

## 4. Solution Overview

The proposed solution is organized around a selected job workspace. CVs
are loaded into that workspace through a shared folder or batch upload.
An extraction process creates candidate application records, after which
the recruitment team can review missing information, initiate
validation, apply shortlist filters and prepare interview
communications.

The solution uses **one Candidate Applications table per job**. The
different screens---such as All CVs, New, Missing Metadata, Awaiting
Validation, Validation Complete, Shortlisted and Interview---are
filtered views of the same underlying candidate records, rather than
separate physical candidate tables.

The conceptual solution flow is:

1.  **Job workspace:** The operator opens the selected vacancy.
2.  **CV intake:** CVs are loaded from a shared folder or through batch
    upload.
3.  **Duplicate handling:** Duplicate files are detected and can be
    reviewed or removed before the upload is finalized.
4.  **Candidate extraction:** Candidate metadata is extracted and
    application records are created.
5.  **Missing-information handling:** Records with incomplete mandatory
    metadata are identified. A reviewed Gmail request/reply flow is
    demonstrated using a dummy applicant.
6.  **Research and ranking validation:** Candidate research information
    and terminal-degree university ranking are checked.
7.  **Shortlisting:** The operator applies the agreed filters to
    verified candidate records.
8.  **Interview preparation:** Selected candidates appear in the
    interview workspace. A reviewed interview email is sent to the dummy
    candidate for demonstration.
9.  **Reporting and audit:** Candidate data can be exported, and
    user/system actions are recorded.

## 5. Key Capabilities

### 5.1 Job-Centered CV Intake

-   Open the selected POC vacancy from a recruitment jobs dashboard.
-   Load CVs from a shared folder or through batch upload.
-   Detect duplicate CV files before candidate records are imported.
-   Review duplicate files and remove them where required.
-   Associate imported CVs with the selected job.

### 5.2 Candidate Metadata Extraction

The POC defines a standard candidate record containing information
across the following groups:

  -----------------------------------------------------------------------
  Category                            Fields
  ----------------------------------- -----------------------------------
  Identity                            Status, first name, last name,
                                      email

  Personal and administrative         Date of birth, age at application
                                      opening date, nationality, first
                                      language, second language

  Academic                            Terminal degree, terminal-degree
                                      university, graduation year

  Research and ranking                H-index, citations, terminal-degree
                                      university rank

  Traceability                        Source summary, validation notes
  -----------------------------------------------------------------------

Age is calculated from the candidate's date of birth as of the
application opening date.

The scope document treats email, date of birth, nationality, first
language, second language, terminal degree, terminal-degree university
and graduation year as mandatory completion fields for the POC. A record
with missing mandatory personal/administrative or academic metadata is
placed in **Missing Metadata**, unless AU confirms a different rule.

Nationality and language fields are mandatory completion fields in the
draft scope, but they are **not shortlist criteria** unless AU formally
confirms such a rule.

### 5.3 Missing-Information Follow-Up

-   Identify candidate records with missing mandatory metadata.
-   Display the missing fields so the recruitment operator can review
    them.
-   Prepare a missing-information request for the candidate.
-   Demonstrate the reviewed Gmail send/reply process using a dummy
    applicant.
-   Use the reply to complete the relevant candidate record.

The POC scope limits the real missing-information email demonstration to
a dummy applicant.

### 5.4 Research and University-Ranking Validation

The proposed validation checks include:

-   Candidate research profile and identity matching.
-   H-index.
-   Citation count.
-   Ranking of the university where the candidate obtained their
    terminal degree.

The proposed research source is **Scopus if its availability is
confirmed before the POC**. Otherwise, the scope proposes Google Scholar
through an AU-approved approach. QS and THE are identified as sources
for terminal-degree university ranking.

Unresolved or unverifiable information is not treated as successfully
verified. Such records remain **Not Verified** and do not proceed to
shortlisting.

The exact lookup approach, source availability and handling of ambiguous
research identity matches require confirmation with AU.

### 5.5 Candidate Shortlisting

Shortlisting is performed on verified candidate records only. The draft
scope identifies these filters:

-   H-index above 10.
-   Citations above 500.
-   Terminal-degree university ranked in the Top 200.

The operator can select the filters to apply. Unselected filters are
ignored, and selected filters are combined automatically.

These are the shortlist filters stated in the POC scope; they should not
be interpreted as a complete or final AU recruitment policy.

### 5.6 Interview Preparation

-   Display candidates selected from the shortlist in an interview
    workspace.
-   Allow the operator to review the candidate and interview email
    details.
-   Prepare and review the interview email before sending.
-   Demonstrate one real Gmail interview email to a dummy shortlisted
    applicant.

The draft scope explicitly limits the real interview-email demonstration
to the dummy candidate. Other candidates are for demonstration purposes.

### 5.7 Dashboard, Export and Audit

The proposed solution includes:

-   A recruitment jobs dashboard.
-   A selected-job workspace with filtered candidate views.
-   Candidate search and review screens.
-   An Excel export of the candidate table.
-   Source summaries and validation notes in the exported data.
-   An audit log of user and system actions.

The All CVs view is described as read-only and export-oriented in the
screen map.

### 5.8 Informational AI Assistant

The proposed interface includes an **Ask AI Assistant** panel for
informational questions about the current POC data.

The assistant may: - Answer questions about jobs and applicants. -
Search within the available POC data. - Explain values in candidate
tables. - Summarize missing metadata and validation status. - Answer
questions about candidate records and source summaries.

The assistant is not intended to execute workflow actions. In the draft
scope, it must not draft or send emails, execute validation, delete CVs,
move candidates between stages or change shortlist logic.

## 6. Candidate Status Lifecycle

Candidate records move through the following stages:

  -----------------------------------------------------------------------
  Status                              Meaning
  ----------------------------------- -----------------------------------
  **New**                             The CV has been uploaded and a
                                      basic candidate record has been
                                      created.

  **Missing Metadata**                One or more mandatory fields are
                                      missing and candidate follow-up may
                                      be required.

  **Awaiting Validation**             Mandatory metadata is complete and
                                      the record is ready for
                                      research/ranking validation.

  **Validation Complete**             Research and ranking validation has
                                      been completed successfully.

  **Shortlisted**                     The candidate has been selected
                                      from verified records using the
                                      active shortlist filters.

  **Interview**                       The selected candidate has moved to
                                      the interview preparation/email
                                      workflow.
  -----------------------------------------------------------------------

The validation workspace also distinguishes records that are **Not
Verified** because information is incomplete or could not be verified.
These records are not eligible for shortlisting.

## 7. Conceptual Data Model

The draft architecture proposes the following data organization:

-   **Candidate Applications:** One row per applicant per job. Candidate
    status, source summary, validation notes and shortlist/interview
    state are maintained against this record.
-   **Jobs:** Stores the selected vacancy and its job context.
-   **CV Files:** Supports the association and tracking of uploaded CV
    files.
-   **Validation Results:** Stores research and ranking validation
    information.
-   **Email Actions:** Tracks missing-information and interview email
    actions.
-   **Audit Log:** Records user and system actions.

The tabs in the job workspace are filtered views of Candidate
Applications, not separate candidate tables.

## 8. Scope Boundaries

### Included in the POC

-   One selected AU academic vacancy.
-   Approximately 100 CVs from an old vacancy.
-   One or two dummy CVs with real email addresses.
-   Shared-folder or batch CV upload.
-   CV metadata extraction.
-   Duplicate CV file detection and removal during upload.
-   Missing-metadata follow-up through Gmail.
-   Research and terminal-degree university ranking validation.
-   Shortlist filters for verified records.
-   Excel export and audit trail.
-   Controlled missing-information and interview email demonstrations.

### Excluded from the POC

-   Live Oracle Fusion HCM integration.
-   Job requisition creation in Oracle.
-   Automated job publishing.
-   Offer letters and hiring approvals.
-   Candidate portal.
-   Security permits and PRO workflow.
-   Onboarding agent handover.
-   Automated rejection or ranking based on nationality, language, date
    of birth or age.

**Important integration boundary:** Oracle Fusion HCM is mentioned in
the document to describe the existing ("as-is") recruitment process. The
POC itself starts with CVs already provided for the selected job and
does not integrate with Oracle.

## 9. User-Controlled Actions

The POC keeps key actions under operator control. These include:

-   Finalizing the CV upload after reviewing duplicates.
-   Reviewing and sending missing-information emails.
-   Starting validation for all or selected candidates.
-   Applying shortlist filters and selecting candidates.
-   Reviewing and sending interview emails.

Automation supports the process by preparing records, identifying
missing information, checking research/ranking data and recording
actions. It does not remove the operator's responsibility for the
controlled decisions described in the scope.

## 10. Dependencies and Items Requiring Confirmation

The draft scope identifies the following dependencies and open
questions:

-   AU must provide approximately 100 CVs from an old vacancy and one or
    two dummy CVs with real email addresses.
-   The final POC job title, college/department and application opening
    date must be confirmed.
-   A Gmail account must be available for the controlled send/receive
    demonstration.
-   Scopus API/account availability must be checked before the POC.
-   If Scopus is unavailable, the Google Scholar approach must be
    approved by AU.
-   The lookup method for QS and THE rankings, including the best-rank
    logic, must be confirmed.
-   AU must confirm whether nationality, first language and second
    language remain mandatory fields.
-   AU must confirm how unresolved research identity matches should be
    handled.

## 11. POC Success Criteria

The scope document defines the following acceptance checks:

1.  CVs are loaded against the selected POC job.
2.  Duplicate CV files are detected and can be removed during upload.
3.  Candidate records are created from CVs.
4.  Missing metadata is detected and completed through the dummy
    applicant Gmail reply demonstration.
5.  Research metrics and terminal-degree university ranking are
    validated or marked Not Verified.
6.  Candidate information can be exported to Excel with source summaries
    and validation notes.
7.  Only verified records are available for shortlist filtering.
8.  A reviewed interview email is sent through Gmail to the dummy
    shortlisted applicant.
9.  User and system actions are recorded in the audit log.
10. The AI assistant answers informational questions without executing
    actions.

## 12. Repository Guide

This repository is organized to document the POC at a high level and
provide supporting technical and visual references.

  -----------------------------------------------------------------------
  Path                                Purpose
  ----------------------------------- -----------------------------------
  `README.md`                         Repository landing page and
                                      navigation

  `docs/project-overview.md`          Project context, objectives,
                                      capabilities and scope

  `docs/system-architecture.md`       Architecture and component
                                      interactions

  `docs/workflow-documentation.md`    End-to-end process and
                                      operator/system responsibilities

  `docs/data-model.md`                Candidate and supporting data
                                      structures

  `docs/evaluation-logic.md`          Metadata, research validation and
                                      shortlist criteria

  `docs/testing-and-validation.md`    POC acceptance criteria and
                                      validation scenarios

  `docs/my-contributions.md`          Individual responsibilities and
                                      contributions

  `screenshots/`                      Approved application screenshots

  `architecture/`                     Architecture diagram
  -----------------------------------------------------------------------


