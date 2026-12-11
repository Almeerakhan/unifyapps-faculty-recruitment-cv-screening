# Workflow Documentation -- Ajman University Faculty Recruitment CV Screening POC

> **Project:** Ajman University Faculty Recruitment CV Screening POC\
> **Platform:** UnifyApps\
> **Source:** *Ajman University -- Faculty Recruitment CV Screening POC:
> Process Flow, Scope Architecture and Draft Wireframes*, Draft v1.0, 10
> September 2026\
> **Document purpose:** Describe the proposed end-to-end POC workflow,
> operator responsibilities, system responsibilities, status progression
> and control points.

## 1. Workflow Overview

The POC automates and organizes the CV screening preparation cycle for
one selected Ajman University (AU) academic vacancy. It starts after CVs
have been provided for the selected job; it does not create
requisitions, publish jobs or integrate with Oracle Fusion HCM.

The workflow begins when a Recruiter opens the selected vacancy and
loads CVs. The system detects duplicate files, extracts candidate
metadata, creates candidate application records and compares each CV
against the job description to generate a suitability score. Records
with missing mandatory information are routed for follow-up. Complete
records proceed to research and university-ranking validation, including
a check for the candidate's Google Scholar profile. If a profile cannot
be confidently identified, the candidate is marked Not Verified and
routed to the Recruiter for a manual decision: accept the available
evidence, retain the Not Verified status, or request further review.
Further review triggers another Google Scholar search using mismatch
keywords such as the candidate's name and terminal-degree university.
Only verified records are eligible for shortlist filtering. Selected
candidates can then be moved to the interview workspace, where the
Recruiter reviews and sends the controlled interview email.

The POC scope describes approximately 100 CVs from an old vacancy and
one or two dummy CVs with real email addresses. The missing-information
and interview email demonstrations are limited to dummy applicants.

## 2. Workflow at a Glance

```mermaid
flowchart TD
    A[Open Recruitment Jobs Dashboard] --> B[Select POC Vacancy]
    B --> C[Load CVs from Shared Folder or Batch Upload]
    C --> D[Detect Duplicate CV Files]
    D --> E[Recruiter Reviews and Finalizes Upload]
    E --> F[Process New CVs]
    F --> G[Extract Candidate Metadata and Create Records]
    G --> H[Compare CV / Resume with Job Description]
    H --> I[Generate Candidate Suitability Score]
    I --> J{Mandatory Metadata Complete?}
    J -- No --> K[Missing Metadata]
    K --> L[Recruiter Reviews and Sends Gmail Request]
    L --> M[Read Dummy Applicant Reply and Update Record]
    M --> J
    J -- Yes --> N[Awaiting Validation]
    N --> O[Check Google Scholar Profile Presence]
    O --> P{Candidate Profile Found and Identity Matched?}
    P -- Yes --> Q[Validate Research Metrics and University Ranking]
    P -- No / Uncertain --> R[Mark Not Verified]
    R --> S[Recruiter Reviews Available Evidence]
    S --> T{Recruiter Decision}
    T -- Accept Evidence --> U[Record Accepted Evidence and Review Outcome]
    T -- Mark Not Verified --> V[Keep Candidate Not Verified]
    T -- Request Further Review --> W[Search Google Scholar Again]
    W --> X[Use Mismatch Keywords: Name, Terminal University, etc.]
    X --> Y{Profile Match Established?}
    Y -- Yes --> Q
    Y -- No / Uncertain --> R
    Q --> Z{Validation Successful?}
    Z -- Yes --> AA[Validation Complete / Verified]
    Z -- No / Unresolved --> V
    U --> AA
    AA --> AB[Apply Shortlist Filters to Verified Records]
    AB --> AC[Recruiter Selects Candidates]
    AC --> AD[Interview Workspace]
    AD --> AE[Recruiter Reviews and Sends Interview Email]
    AE --> AF[Audit Log and Reporting / Export]
    V --> AF
```

The diagram represents the process described in the draft scope. It is a
conceptual workflow, not a technical implementation or integration
specification.

## 3. Roles and Responsibilities

  -----------------------------------------------------------------------
  Role                                Responsibilities in the POC
  ----------------------------------- -----------------------------------
  **Recruiter**                       Selects the vacancy, chooses the CV
                                      source, reviews duplicates,
                                      finalizes uploads, reviews and
                                      sends emails, starts validation,
                                      reviews unverified Google Scholar
                                      evidence, chooses a manual review
                                      outcome, applies shortlist filters,
                                      selects candidates and reviews
                                      interview emails.

  **AI / System**                     Loads job context, detects files,
                                      extracts candidate metadata,
                                      creates candidate records,
                                      compares CVs with the job
                                      description and generates
                                      suitability scores, identifies
                                      missing fields, reads the dummy
                                      applicant reply and updates the
                                      record, checks Google Scholar
                                      profile presence and identity,
                                      supports mismatch-keyword
                                      re-search, checks research and
                                      ranking information, returns
                                      filtered verified candidates and
                                      logs actions.

  **External information /            Gmail is used for the controlled
  communication services**            missing-information and interview
                                      email demonstrations. Scopus or
                                      Google Scholar is proposed for
                                      research validation; QS and THE are
                                      proposed for university ranking
                                      checks. Availability and approved
                                      lookup methods require
                                      confirmation.
  -----------------------------------------------------------------------

**Operator control principle:** Finalizing the upload, sending emails,
starting validation and selecting candidates for interview remain
user-controlled actions.

## 4. Detailed Workflow

### Step 1 -- Open the Recruitment Jobs Dashboard

**Operator action** - Open the recruitment jobs dashboard. - Review the
available job list. - Select the vacancy configured for the POC.

**System responsibility** - Load the selected job context. - Open the
selected job workspace.

**Output** - A job-centered workspace in which the CVs and candidate
applications belong to the selected vacancy.

**Notes** - The final POC job title, college/department and application
opening date are identified as details to be confirmed with AU.

### Step 2 -- Load CVs

**Operator action** - Choose the available CV source. - Load CVs from
the shared folder or through batch upload.

**System responsibility** - Detect the files provided for the selected
job. - Present the files for upload review.

**Expected input** - Approximately 100 CVs from an old vacancy. - One or
two dummy CVs with real email addresses for the controlled email
demonstrations.

**Output** - The CV files are available for upload finalization.

### Step 3 -- Detect Duplicates and Finalize Upload

**System responsibility** - Detect duplicate CV files in the upload set.

**Operator action** - Review the duplicate files. - Remove duplicates
where required. - Finalize the upload.

**Output** - The finalized CV batch is imported for the selected job. -
Newly created records are shown as **New** (blue in the draft wireframe)
until processed.

**Control point** - The operator, not an autonomous assistant, finalizes
the upload after reviewing duplicate files.

### Step 4 -- Process New CVs and Create Candidate Records

**Operator action** - Open the New view. - Start **Process New CVs**.

**System responsibility** - Process the newly uploaded CVs. - Extract
candidate metadata. - Create candidate application records. - Identify
missing mandatory metadata.

**Output** - One candidate application record per applicant per job. -
Records with complete mandatory metadata can proceed to Awaiting
Validation. - Records with missing mandatory metadata are placed in
Missing Metadata.

**Candidate information groups** - Identity: status, first name, last
name and email. - Personal/administrative: date of birth, age at
application opening date, nationality, first language and second
language. - Academic: terminal degree, terminal-degree university and
graduation year. - Research/ranking: H-index, citations and
terminal-degree university rank. - Traceability: source summary and
validation notes.

Age is calculated from date of birth as of the application opening date.

### Step 5 -- Resolve Missing Metadata

**Entry condition** - At least one mandatory personal/administrative or
academic field is missing.

**System responsibility** - Identify the missing fields. - Place the
candidate in the Missing Metadata view.

**Operator action** - Review the candidate record and the missing
fields. - Review the missing-information email. - Send the request
through Gmail for the dummy applicant.

**System responsibility** - Read the reply in the controlled
dummy-applicant demonstration. - Update the relevant candidate record
with the received information.

**Exit condition** - If mandatory information is complete, the candidate
can move to Awaiting Validation. - If mandatory information remains
incomplete, the candidate remains in Missing Metadata.

**Mandatory fields stated in the draft** - Email. - Date of birth and
calculated age. - Nationality. - First language. - Second language. -
Terminal degree. - Terminal-degree university. - Graduation year.

The draft notes that nationality, first language and second language are
mandatory completion fields for now, but they are not shortlist criteria
unless AU formally confirms a rule.

**POC limitation** - The real missing-information email demonstration is
for a dummy applicant only.

### Step 6 -- Generate Candidate Suitability Score\n\n**Entry condition** - Candidate CV metadata has been extracted and the selected vacancy's job description is available.\n\n**System responsibility** - Compare the candidate's CV/resume against the job description. - Generate a suitability score for the candidate. - Make the score available in the candidate application record for Recruiter review.\n\n**Output** - A job-description-based suitability score for each processed candidate.\n\n**Important qualification** - The score is an assessment output to support Recruiter review; it should not be described as an automatic hiring decision. The scoring formula, weighting, threshold and explanation format are not specified here and should be documented from the actual implementation.\n\n### Step 7 -- Validate Google Scholar Profile, Research and University Ranking Information

**Entry condition** - Candidate metadata is complete. - Candidate is in
Awaiting Validation.

**Operator action** - Open the validation workspace. - Start validation
for all candidates or selected candidates.

**System responsibility** - Check candidate research information and
identity matching. - Check H-index and citation information. - Check the
ranking of the terminal-degree university. - Record source summaries and
validation notes. - Distinguish verified results from unresolved or
unverified results.

**Proposed sources in the draft** - **Research metrics:** Scopus, if
API/account availability is confirmed before the POC; otherwise Google
Scholar through an AU-approved approach. - **University rankings:** QS
and Times Higher Education (THE).

**Outputs** - Candidates with a sufficiently matched profile and completed checks proceed to Validation Complete. - Candidates whose Google Scholar profile cannot be found or confidently matched are marked Not Verified and routed to Recruiter review. - Unresolved or unsuccessful research and ranking checks remain Not Verified.

**Important qualification** - The source document does not finalize the
external lookup implementation. Scopus availability, the approved Google
Scholar approach, QS/THE lookup method, best-rank logic and treatment of
ambiguous research identity matches are listed as dependencies or AU
validation questions.

### Step 8 -- Shortlist Verified Candidates

**Entry condition** - Candidate is in Validation Complete / verified
status.

**Operator action** - Open the Shortlisting view. - Select the filters
to apply. - Review the filtered candidate list. - Select candidates to
move to the interview stage.

**Draft shortlist filters** - H-index above 10. - Citations above 500. -
Terminal-degree university ranked in the Top 200.

**Filter behavior** - Unselected filters are ignored. - Selected filters
are combined automatically. - Only verified records are eligible for
shortlist filtering.

**Output** - A filtered list of verified candidates. - Operator-selected
candidates are marked for the interview workflow.

These are the filters in the POC draft and should not be interpreted as
a complete or formally approved AU recruitment policy.

### Step 9 -- Prepare and Send Interview Email

**Entry condition** - The operator has selected a candidate for the
interview workflow.

**Operator action** - Open the Interview view. - Review the candidate
and interview email details. - Review the email before sending.

**System responsibility** - Prepare the interview email action within
the job workflow. - Record the email action and resulting status.

**Output** - The selected candidate appears in the interview workflow. -
One reviewed Gmail interview email is sent to the dummy shortlisted
applicant for the POC demonstration.

**POC limitation** - The controlled real interview email demonstration
is limited to a dummy candidate.

### Step 10 -- Audit and Export

**System responsibility** - Record user and system actions in the audit
log. - Maintain source summaries and validation notes on candidate
records. - Make candidate data available for spreadsheet export.

**Operator action** - Review the Audit view. - Export the candidate
table to Excel when required.

**Output** - An audit history of actions. - A read-only Excel export
containing candidate information, source summaries and validation notes.

The All CVs view is described as read-only and export-oriented in the
draft screen map.

## 5. Candidate Status Lifecycle

The draft defines the following main candidate journey:

  -----------------------------------------------------------------------
  Status                  Description             Next step
  ----------------------- ----------------------- -----------------------
  **New**                 CV uploaded and basic   Process new CVs.
                          record created.         

  **Missing Metadata**    Mandatory information   Review and resolve
                          is incomplete.          missing fields.

  **Awaiting Validation** Mandatory metadata is   Start research and
                          complete and the record ranking checks.
                          is ready for            
                          validation.             

  **Validation Complete** Research and ranking    Eligible for shortlist
                          validation completed    filters.
                          successfully.           

  **Shortlisted**         Candidate selected from Move selected candidate
                          verified records using  to interview workflow.
                          active filters.         

  **Interview**           Candidate is in the     Review and send the
                          interview email         interview email.
                          workflow.               
  -----------------------------------------------------------------------

**Not Verified** is an important validation outcome for unresolved or
unsuccessful checks. The draft states that unresolved items stay Not
Verified and that only verified records can be filtered for
shortlisting.

The screens are filtered views of the same Candidate Applications
records. They are not separate physical candidate tables. The workflow
should also expose the CV-to-job-description suitability score and the
Google Scholar verification outcome, including the Recruiter's manual
review decision and any further-review result.

## 6. Screen and Navigation Workflow

The draft groups the user experience into three levels:

1.  **Recruitment Jobs Dashboard** -- landing page containing the job
    list; the operator opens the selected POC job.
2.  **Selected Job Main Page** -- job workspace containing the
    operational candidate tabs.
3.  **Action Panels** -- panels for loading CVs, email previews,
    interview email actions and export.

  -----------------------------------------------------------------------
  Job workspace view                  Purpose / primary action
  ----------------------------------- -----------------------------------
  **All CVs**                         Read-only view; export candidate
                                      data.

  **New**                             Review new records and process new
                                      CVs.

  **Missing Metadata**                Review incomplete records and
                                      request missing information.

  **Awaiting Validation**             View complete records waiting for
                                      validation.

  **Validation Workspace**            Validate all or selected candidates,
                                      check Google Scholar profile matches,
                                      review evidence and request further
                                      review where needed.

  **Validation Complete**             View verified candidate records.

  **Shortlisting**                    Apply filters to verified
                                      candidates.

  **Interview**                       Prepare and send interview emails.

  **Audit**                           Review action history.
  -----------------------------------------------------------------------

## 7. Supporting Data and Traceability

The workflow is based on one Candidate Applications table per job.

**Candidate Applications** - One row per applicant per job. - Status
changes as the candidate progresses. - Source summary and validation
notes are stored on the candidate record. - Shortlist and interview are
represented by flags/status fields.

**Supporting tables identified in the draft** - Jobs. - CV Files. -
Validation Results. - Email Actions. - Audit Log.

The source document names these supporting tables but does not define
their complete field-level schemas or technical relationships. Those
details should be documented separately in `data-model.md` once
confirmed against the implementation.

## 8. Informational AI Assistant Workflow

The proposed interface provides an Ask AI Assistant button on every
screen. It opens a side chat panel for informational questions about the
current jobs, applicants, tables, statuses, validation results and
source summaries.

**Allowed in the POC** - Answer questions about jobs and applicants. -
Search within available POC data. - Explain values in the candidate
table. - Summarize missing metadata or validation status. - Answer
questions about candidate records.

**Not allowed in the POC** - Draft emails from the AI chat. - Send
emails from the AI chat. - Execute validation from the AI chat. - Delete
CVs from the AI chat. - Move candidates between stages. - Change
shortlist logic.

The assistant is informational only; workflow actions remain in their
dedicated user-controlled screens.

## 9. Exception and Decision Handling

  -----------------------------------------------------------------------
  Condition                           Handling described by the draft
  ----------------------------------- -----------------------------------
  Duplicate CV file detected          Show it during upload review;
                                      operator can remove it before
                                      finalizing the upload.

  Mandatory metadata missing          Place the record in Missing
                                      Metadata.

  Missing information received from   Read the Gmail reply and update the
  dummy applicant                     candidate record.

  Mandatory metadata still incomplete Keep the record in Missing
                                      Metadata.

  Research identity or ranking        Keep the record Not Verified; do
  information unresolved              not include it in shortlist
                                      filtering.

  Validation completed successfully   Mark the record Validation Complete
                                      / verified.

  Shortlist filter not selected       Ignore that filter.

  Multiple shortlist filters selected Combine the selected filters
                                      automatically.

  Candidate not selected for          Do not move the candidate to the
  shortlist                           interview email workflow.
  -----------------------------------------------------------------------

The draft does not specify retry policies, technical error handling,
timeout behavior, duplicate-matching algorithms, or manual override
rules. These should not be assumed and should be defined separately if
they are part of the implemented solution.

## 10. POC Scope and External Dependencies

### Included in the documented workflow

-   One selected AU vacancy.
-   Approximately 100 CVs from an old vacancy and one or two dummy CVs.
-   Shared-folder or batch upload.
-   Duplicate file detection/removal at upload.
-   Candidate metadata extraction.
-   Missing metadata follow-up through Gmail.
-   CV/resume comparison against the job description and a suitability score for each candidate.
-   Google Scholar profile-presence and identity verification.
-   Recruiter evidence review with Accept Evidence, Mark Not Verified and Request Further Review options.
-   Further Google Scholar lookup using mismatch keywords when requested.
-   Research and ranking validation.
-   Shortlist filters for verified records.
-   Excel export and audit trail.
-   Controlled missing-information and interview email demonstrations.

### Explicitly outside the POC

-   Live Oracle Fusion HCM integration.
-   Job requisition creation in Oracle.
-   Automated job publishing.
-   Offer letters and hiring approvals.
-   Candidate portal.
-   Security permits and PRO workflow.
-   Onboarding agent handover.
-   Automated rejection or ranking based on nationality, language, date
    of birth or age.

### Dependencies requiring AU confirmation

-   CV input: approximately 100 old-vacancy CVs and one or two dummy CVs
    with real email addresses.
-   Final job title, college/department and application opening date.
-   Gmail account availability for the controlled send/receive
    demonstration.
-   Scopus API/account availability.
-   AU-approved Google Scholar approach if Scopus is unavailable.
-   QS/THE lookup method and best-rank logic.
-   Whether nationality, first language and second language remain
    mandatory.
-   Handling of unresolved research identity matches.

## 11. Workflow Acceptance Checklist

The following checks are taken from the POC success criteria in the
source document.

  ------------------------------------------------------------------------
                            \# Acceptance criterion  Expected result
  ---------------------------- --------------------- ---------------------
                             1 Job-centered intake   CVs are loaded
                                                     against the selected
                                                     POC job.

                             2 Duplicate CV handling Duplicate files are
                                                     detected and
                                                     removable during
                                                     upload.

                             3 Metadata extraction   Candidate records are
                                                     created from CVs.

                             4 Missing data flow     Missing metadata is
                                                     detected and
                                                     completed through the
                                                     dummy applicant Gmail
                                                     reply demonstration.

                             5 Validation            Research metrics and
                                                     terminal-degree
                                                     ranking are validated
                                                     or marked Not
                                                     Verified.

                             6 Spreadsheet           Read-only candidate
                                                     table can be exported
                                                     to Excel with source
                                                     summary and
                                                     validation notes.

                             7 Shortlisting          Only verified records
                                                     can be filtered for
                                                     shortlist.

                             8 Interview email       One reviewed Gmail
                                                     interview email is
                                                     sent to the dummy
                                                     shortlisted
                                                     applicant.

                             9 Audit                 User and system
                                                     actions are logged.

                            10 AI Q&A                Assistant answers
                                                     informational
                                                     questions without
                                                     executing actions.
  ------------------------------------------------------------------------

## 12. Implementation Documentation Notes

This workflow document describes the process and responsibilities stated
in the AU draft scope. It does not claim that every proposed step has
been deployed or production-verified.

For a complete technical record, document the actual implementation
separately, including: - UnifyApps application pages and components. -
Automation/workflow names and trigger conditions. - Agent
responsibilities and input/output structures. - Data entity names,
fields and relationships. - External connector configuration and
authentication approach, without exposing secrets. - Validation source
behavior and failure handling. - Audit event structure. - Test evidence
and known limitations.

Only add implementation-specific details after confirming them against
the actual UnifyApps application and workflows.

## 13. Source and Confidentiality Notice

This document is based on *Ajman University -- Faculty Recruitment CV
Screening POC: Process Flow, Scope Architecture and Draft Wireframes*,
Draft v1.0 dated 10 September 2026. The source is marked **"Confidential
-- Draft for AU validation."**

Before publishing this documentation or related screenshots in a public
GitHub repository, obtain authorization from Ajman University and the
relevant project stakeholders. Do not publish candidate CVs, personal
information, real email addresses, credentials, API keys, private
application URLs or confidential screenshots. Use approved, sanitized
examples only.


## 12. Additional Workflow Requirements in This Revision

The following requirements were supplied as workflow updates and should be
validated against the deployed UnifyApps configuration before being presented
as implemented capabilities:

- **Suitability scoring:** Each candidate receives a suitability score based
  on comparison of the CV/resume with the selected job description.
- **Google Scholar profile presence:** The workflow checks whether a
  candidate profile is available and can be matched to the candidate.
- **Not Verified handling:** A profile that is not found or cannot be
  confidently matched is marked Not Verified.
- **Recruiter evidence decision:** The Recruiter can Accept Evidence, Mark
  Not Verified or Request Further Review.
- **Mismatch-keyword re-search:** Request Further Review initiates another
  Google Scholar search using candidate identity clues such as name and
  terminal-degree university.
- **Auditability:** The profile match result, evidence reviewed, Recruiter
  decision and further-review outcome should be traceable in the candidate
  record or audit history.

The precise suitability-score calculation, Google Scholar search mechanism,
keyword construction, evidence acceptance criteria and audit-field design
are not specified in the source PDF or this change request. They should be
documented from the actual application configuration rather than assumed.
