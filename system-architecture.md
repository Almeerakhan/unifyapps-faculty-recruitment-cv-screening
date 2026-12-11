# System Architecture --- Ajman University Faculty Recruitment CV Screening POC

> **Implementation view:** This document describes the implemented and
> tested proof of concept (POC), based on the project design document
> and implementation details confirmed by the developer.
>
> **Project:** Ajman University Faculty Recruitment CV Screening POC\
> **Platform:** UnifyApps\
> **Document status:** Portfolio-ready technical overview\
> **Confidentiality:** Publish only after confirming permission from the
> relevant organization and Ajman University. Do not include real
> candidate CVs, personal data, credentials, API keys, private
> endpoints, or confidential screenshots in a public repository.

## 1. Overview

The POC streamlines the initial stages of faculty recruitment by
processing candidate CVs against a selected job, extracting candidate
information, checking for duplicate applications, validating research
and institutional information, supporting missing-metadata follow-up,
and presenting records for recruitment review.

The solution is implemented on **UnifyApps**. Its central data principle
is to maintain a candidate application record for each applicant and
job, with operational screens represented as filtered views of the
application data rather than separate physical tables for each status.

The implemented and tested capabilities confirmed for this POC are:

-   CV document and image extraction
-   SHA-256-based duplicate detection, scoped by job
-   Research lookup using Tavily and Google Scholar
-   Gmail integration for missing-information follow-up
-   QS / THE university-ranking lookup
-   Excel export
-   Audit logging

This is a high-level system description. Exact connector configuration,
internal workflow names, API request schemas, and deployment topology
are intentionally omitted.

## 2. Architecture at a glance

``` mermaid
flowchart TD
    A["Recruitment user"] --> B["UnifyApps application"]
    B --> C["Select job / job workspace"]
    C --> D["CV intake<br/>Shared folder or batch upload"]
    D --> E["CV document and image extraction"]
    E --> F["Candidate and application data"]
    D --> G["SHA-256 duplicate check<br/>within job context"]
    G -->|New CV| E
    G -->|Duplicate| H["Duplicate handling / audit trail"]
    F --> I["Mandatory metadata check"]
    I -->|Information missing| J["Gmail follow-up"]
    J --> F
    I -->|Metadata available| K["Validation orchestration"]
    K --> L["Tavily research lookup"]
    K --> M["Google Scholar validation"]
    K --> N["QS / THE institution ranking"]
    L --> O["Validation results"]
    M --> O
    N --> O
    O --> P["Candidate Applications<br/>status and review fields"]
    P --> Q["UnifyApps dashboard and filtered views"]
    P --> R["Excel export"]
    B --> S["Audit log"]
    D --> S
    G --> S
    J --> S
    K --> S
    P --> S
```

### Main architectural layers

  -----------------------------------------------------------------------
  Layer                               Responsibility
  ----------------------------------- -----------------------------------
  User interface                      Provides the job workspace,
                                      candidate views, review screens,
                                      dashboard and export access.

  Intake                              Receives CVs through the configured
                                      upload process.

  Extraction                          Reads candidate information from CV
                                      documents and images.

  Duplicate control                   Uses a SHA-256 hash in the job
                                      context to identify repeated CV
                                      submissions.

  Workflow and data                   Creates and updates candidate
                                      application records and manages
                                      their progress.

  Follow-up                           Uses Gmail to support requests for
                                      missing candidate information.

  External validation                 Uses Tavily, Google Scholar and QS
                                      / THE ranking sources for research
                                      and institutional checks.

  Reporting and traceability          Provides dashboard views, Excel
                                      export and audit logging.
  -----------------------------------------------------------------------

## 3. End-to-end processing flow

1.  **Job selection:** The recruitment user works within a selected
    vacancy. Candidate CVs are associated with that job.
2.  **CV intake:** CV files are submitted through the configured upload
    process.
3.  **Duplicate check:** The workflow calculates or uses a SHA-256
    fingerprint and checks for an existing submission in the relevant
    job context. A repeated CV can therefore be identified without
    treating the same file submitted for a different job as
    automatically identical at the application level.
4.  **CV extraction:** New CVs are processed using document and image
    extraction to obtain candidate information.
5.  **Application record:** The extracted information is stored against
    the candidate's application for the selected job.
6.  **Metadata check:** Mandatory fields are checked. Where information
    is missing, the application can enter the missing-metadata path.
7.  **Email follow-up:** Gmail is used to support missing-information
    communication. The source design specifies a dummy-applicant scope
    for the Gmail request/reply scenario; the tested outbound
    missing-information email flow should not be interpreted as
    unrestricted candidate mailbox access or full reply-on-behalf-of
    functionality.
8.  **External validation:** The workflow uses Tavily and Google Scholar
    for research-related checks and QS / THE sources for
    university-ranking checks.
9.  **Review and selection:** Recruitment users review candidate records
    through the application interface and filtered views, then progress
    suitable candidates through the relevant review stages.
10. **Reporting and traceability:** Users can export data to Excel,
    while audit logging supports traceability of relevant workflow
    activity.

## 4. Candidate application data model

### 4.1 Core principle

The design uses **one Candidate Applications record per applicant per
job**. Status-specific screens are filtered views of those records. This
avoids maintaining separate physical candidate tables for screens such
as All, New, Missing Metadata, Awaiting Validation, Validated, Shortlist
and Interview.

The implementation uses `au_fr_candidate_applications_ref` as the
source-of-truth application object.

### 4.2 Conceptual entities

The project design identifies the following supporting data domains:

  -----------------------------------------------------------------------
  Data domain                         Purpose
  ----------------------------------- -----------------------------------
  Jobs                                Stores the vacancy or job context
                                      to which applications are
                                      associated.

  Candidate Applications              Main application record; one row
                                      per applicant per job.

  CV Files                            Represents uploaded CV files and
                                      their relationship to an
                                      application.

  Validation Results                  Holds research and
                                      institution-validation outcomes or
                                      notes.

  Email Actions                       Tracks missing-information
                                      communication activity.

  Audit Log                           Provides a trace of relevant
                                      actions and workflow events.
  -----------------------------------------------------------------------

The table above describes the logical data model. It does not assert
that every domain is implemented as a separately named physical
UnifyApps object; use the actual object inventory when documenting
implementation-level schemas.

### 4.3 Key application information

The source design identifies these mandatory metadata fields for the
POC:

-   Email
-   Date of birth and calculated age
-   Nationality
-   First language
-   Second language
-   Terminal degree
-   Terminal-degree university
-   Graduation year

Candidate records also carry relevant source summaries, validation notes
and selection/review information.

## 5. Candidate status lifecycle

The documented recruitment journey is:

``` mermaid
stateDiagram-v2
    [*] --> New
    New --> MissingMetadata: Mandatory information missing
    New --> AwaitingValidation: Required metadata available
    MissingMetadata --> AwaitingValidation: Information received / completed
    AwaitingValidation --> ValidationComplete: Research and ranking checks completed
    ValidationComplete --> Shortlisted: Candidate selected
    Shortlisted --> Interview: Candidate moved to interview stage
```

  -----------------------------------------------------------------------
  Status                              Meaning
  ----------------------------------- -----------------------------------
  New                                 CV uploaded and basic application
                                      record created.

  Missing Metadata                    One or more mandatory fields
                                      require follow-up.

  Awaiting Validation                 Required metadata is available and
                                      the application is ready for
                                      validation.

  Validation Complete                 Research and ranking validation
                                      steps have been completed.

  Shortlisted                         Candidate has been selected for the
                                      shortlist.

  Interview                           Candidate has progressed to the
                                      interview stage.
  -----------------------------------------------------------------------

The lifecycle is a conceptual representation of the documented process.
Actual status transitions should be checked against the deployed
workflow configuration before being treated as a formal state-machine
specification.

## 6. Integrations and their roles

  -----------------------------------------------------------------------
  Integration /           Role in the POC         Documentation note
  capability                                      
  ----------------------- ----------------------- -----------------------
  Tavily                  Supports web-based      Do not publish API
                          research and            keys, usage limits, or
                          information retrieval   private request
                          during candidate        details.
                          validation.             

  Google Scholar          Supports                Profile matching can
                          research-profile and    require human review
                          scholarly-impact        where an initial result
                          checks.                 is ambiguous.

  Gmail                   Supports                The source design
                          missing-information     describes the
                          follow-up.              dummy-applicant
                                                  request/reply scenario.
                                                  Do not claim
                                                  unrestricted mailbox
                                                  access or full
                                                  reply-on-behalf-of
                                                  capability.

  CV document/image       Extracts information    Extraction output
  extraction              from uploaded CV        should be treated as
                          documents, including    data to review, not as
                          image-based content.    guaranteed error-free
                                                  truth.

  SHA-256 duplicate       Identifies repeated CV  Hash matching detects
  detection               files within the job    identical file content;
                          context.                it does not establish
                                                  whether two different
                                                  files belong to the
                                                  same person.

  QS / THE university     Supports                Ranking year,
  ranking                 institutional-ranking   institution-name
                          validation for the      matching and source
                          terminal-degree         availability should be
                          university.             considered when
                                                  interpreting results.

  Excel export            Allows                  Apply appropriate
                          candidate/application   access controls to
                          data to be exported for exported files because
                          offline review.         they may contain
                                                  personal data.

  Audit log               Supports traceability   The exact event fields
                          of relevant application and retention policy
                          and workflow actions.   depend on the deployed
                                                  configuration.
  -----------------------------------------------------------------------

## 7. Validation and human review

External data sources can return incomplete, ambiguous or incorrectly
matched results. In particular, research-profile matching should not be
treated as infallible. The POC includes a **Request Further Review**
path to support additional scrutiny when a result needs human attention.

Recommended operational safeguards:

-   Review ambiguous Google Scholar profile matches before relying on
    the result.
-   Treat extracted CV fields as candidates for verification, especially
    where OCR or image extraction is involved.
-   Retain source references or validation notes where available.
-   Avoid making a final recruitment decision solely from automated
    extraction or external-source matching.
-   Make the ranking source and relevant ranking edition visible to
    reviewers where the data is available.

## 8. Shortlisting criteria

The source design describes configurable shortlist filters, including:

-   H-index above 10
-   Citations above 500
-   Terminal-degree university ranked within the Top 200

The documented filter behavior is that selected filters are combined
automatically, while unselected filters are ignored.

These are described here as shortlist-filter examples from the project
design. Confirm the current deployed thresholds and scoring
configuration before presenting them as final production policy.

## 9. Reporting and operational outputs

The POC provides:

-   Dashboard and filtered candidate/application views
-   Candidate review and shortlist/interview workflow support
-   Excel export
-   Audit logging

The design's central application record allows the same candidate
application information to be viewed across workflow stages without
maintaining a separate physical table for every screen.

## 10. Security, privacy and publication considerations

CVs and recruitment records contain personal information. A public
portfolio repository should describe the architecture without exposing
candidate-level data or operational secrets.

Before publishing:

-   Obtain approval to describe the Ajman University POC and its
    implementation.
-   Remove candidate names, email addresses, phone numbers, dates of
    birth, CVs and other personal information from screenshots and
    sample exports.
-   Remove API keys, OAuth tokens, connector credentials, private URLs,
    tenant identifiers and internal environment details.
-   Use synthetic candidate records for screenshots, examples and test
    fixtures.
-   Confirm that screenshots, logos, university branding and workflow
    exports are approved for public use.
-   Do not upload the confidential source design document to a public
    repository unless explicitly authorized.

## 11. Scope boundaries and accuracy notes

-   This document describes the implemented POC capabilities confirmed
    for the portfolio version; it is not a production deployment or
    security certification.
-   The project design states that **Oracle Fusion is not integrated
    within the POC**; Oracle appears only in the described existing
    ("as-is") process.
-   The source design describes a Gmail request/reply scenario for a
    dummy applicant. This document does not claim full candidate mailbox
    integration or successful reply-on-behalf-of behavior.
-   External validation depends on the availability, accuracy and
    matching quality of third-party sources.
-   The exact implementation of each connector, object schema, workflow
    trigger, retry policy and permission model should be documented
    separately only after checking the deployed UnifyApps configuration.

## 12. Suggested repository structure

``` text
ajman-university-cv-screening-poc/
├── README.md
├── system-architecture.md
├── docs/
│   ├── workflow-overview.md
│   ├── data-model.md
│   └── testing-and-validation.md
├── screenshots/
│   └── README.md
└── assets/
    └── architecture-diagram.png
```

Keep screenshots and exported examples sanitized and approved before
committing them to the repository.
