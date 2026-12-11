# Ajman University Faculty Recruitment Screening POC

## Data Model

> This document describes the data entities, fields, relationships, and key data structures used by the Ajman University Faculty Recruitment Screening POC.

## 1. Overview

The data model is organized around the recruitment workflow, from CV intake and document processing through candidate application management, evidence collection, validation, communication, and audit tracking.

The model consists of nine core entities:

- **AU FR JOB** — recruitment vacancy and job-specific configuration.
- **AU FR BATCH** — groups CV files received for a recruitment job.
- **AU FR FILE** — stores CV file metadata, processing information, and extracted content.
- **AU FR CANDIDATE APPLICATION** — maintains candidate details, application status, research metrics, and review outcomes.
- **AU FR FIELD EVIDENCE** — records supporting evidence for candidate information and extracted fields.
- **AU FR VALIDATION** — captures verification checks and their outcomes.
- **AU FR MISSING INFO REQUEST** — tracks requests for additional candidate information.
- **AU FR COMMUNICATION** — records candidate-related email and communication activity.
- **AU FR AUDIT EVENT** — maintains an activity history across key recruitment operations.

## 2. Data type conventions

| Data type | Description |
|---|---|
| `String` | Text values, identifiers, labels, and status values |
| `Text` / `Long Text` | Descriptive text, messages, notes, and extracted content |
| `Integer` | Whole-number values, counts, and ranking positions |
| `Decimal` | Numeric values that may contain fractional components |
| `Boolean` | True/false values |
| `Date` | Calendar date |
| `DateTime` | Date and time value |
| `URL` | Web address or resource link |
| `JSON` | Structured object or array data |
| `String / Enum` | String value selected from a defined set of options |

## 2. Entity relationship diagram

```mermaid
erDiagram
    "AU FR BATCH" ||--o{ "AU FR FILE" : "contains CV files"
    "AU FR JOB" ||--o{ "AU FR FILE" : "associated with"
    "AU FR JOB" ||--o{ "AU FR CANDIDATE APPLICATION" : "receives applications"
    "AU FR FILE" ||--o{ "AU FR CANDIDATE APPLICATION" : "source CV for"
    "AU FR JOB" ||--o{ "AU FR FIELD EVIDENCE" : "scopes evidence"
    "AU FR CANDIDATE APPLICATION" ||--o{ "AU FR FIELD EVIDENCE" : "has evidence"
    "AU FR FILE" ||--o{ "AU FR FIELD EVIDENCE" : "evidence extracted from"
    "AU FR MISSING INFO REQUEST" o|--o{ "AU FR FIELD EVIDENCE" : "may receive response evidence"
    "AU FR JOB" ||--o{ "AU FR COMMUNICATION" : "scopes communication"
    "AU FR CANDIDATE APPLICATION" ||--o{ "AU FR COMMUNICATION" : "has communications"
    "AU FR MISSING INFO REQUEST" o|--o{ "AU FR COMMUNICATION" : "may be discussed in"
    "AU FR JOB" ||--o{ "AU FR VALIDATION" : "scopes checks"
    "AU FR CANDIDATE APPLICATION" ||--o{ "AU FR VALIDATION" : "has validation checks"
    "AU FR JOB" ||--o{ "AU FR MISSING INFO REQUEST" : "scopes requests"
    "AU FR CANDIDATE APPLICATION" ||--o{ "AU FR MISSING INFO REQUEST" : "has requests"
    "AU FR JOB" o|--o{ "AU FR AUDIT EVENT" : "may be referenced by"
    "AU FR CANDIDATE APPLICATION" o|--o{ "AU FR AUDIT EVENT" : "may be referenced by"
    "AU FR MISSING INFO REQUEST" o|--o{ "AU FR AUDIT EVENT" : "may be referenced by"
    "AU FR COMMUNICATION" o|--o{ "AU FR AUDIT EVENT" : "may be referenced by"
    "AU FR FILE" }o--o| "AU FR FILE" : "duplicate of"
```

### Relationship notes

1. A batch can contain multiple CV file records; each file points to a batch through `CV Batch`.
2. A job can be associated with multiple CV files and candidate applications.
3. A candidate application belongs to one job and references its source CV file.
4. Field evidence is linked to a job, candidate application, and CV file. It can optionally refer to a missing-information request.
5. Validation checks, communications, and missing-information requests are associated with a job and candidate application.
6. Communications may optionally refer to a missing-information request.
7. Audit events use a flexible target (`Target Object Key` + `Target Record ID`) and also expose optional references to selected entities. Treat these as logical references unless actual FK constraints exist.
8. `Duplicate Of CV File` is a self-reference on the file entity.

## 3. Entity and field definitions

### AU FR BATCH

| Field / column | Suggested data type | Key / notes |
|---|---|---|
| `Batch ID` | UUID / String | Primary key |
| `Job` | UUID / String | Foreign key → AU FR JOB.Job ID |
| `Batch Name` | String | — |
| `Intake Method` | String / Enum | — |
| `Batch Status` | String / Enum | — |
| `Batch Idempotency Key` | String | Unique/idempotency key |
| `Source Folder Reference` | String | — |
| `Received File Count` | Integer | — |
| `Unique File Count` | Integer | — |
| `Duplicate File Count` | Integer | — |
| `Failed File Count` | Integer | — |
| `Processing Started At` | DateTime | — |
| `Completed At` | DateTime | — |
| `Error Code` | String | — |
| `Error Message` | Text | — |

### AU FR FILE

| Field / column | Suggested data type | Key / notes |
|---|---|---|
| `CV File ID` | UUID / String | Primary key |
| `CV Batch` | UUID / String | Foreign key → AU FR BATCH.Batch ID |
| `Job` | UUID / String | Foreign key → AU FR JOB.Job ID |
| `Original Filename` | String | — |
| `Size` | Integer | File size; unit should be confirmed |
| `Source Type` | String / Enum | — |
| `Name` | String | — |
| `Progress` | Decimal / Integer | — |
| `Is Uploaded` | Boolean | — |
| `ID` | String | Source-system identifier; confirm whether distinct from CV File ID |
| `Mime Type` | String | — |
| `Source` | String | — |
| `File Extension` | String | — |
| `URL` | URL / String | — |
| `Source File ID` | String | — |
| `Source Path` | String | — |
| `File SHA-256 Hash` | String | — |
| `File Size in Bytes` | Integer | — |
| `MIME Type` | String | — |
| `File Extension` | String | — |
| `Duplicate Status` | String / Enum | — |
| `Duplicate Of CV File` | UUID / String | Self-reference → AU FR FILE.CV File ID |
| `Duplicate Reason` | Text | — |
| `Duplicate Decided By User ID` | String | — |
| `Duplicate Decided At` | DateTime | — |
| `Processing Status` | String / Enum | — |
| `Processing Attempt Count` | Integer | — |
| `Last Processing Error Code` | String | — |
| `Last Processing Error Message` | Text | — |
| `Processed At` | DateTime | — |
| `Job Id` | UUID / String | Possible duplicate of Job; confirm which field is authoritative |
| `Extracted Text` | Long Text | — |
| `OCR Status` | String / Enum | — |
| `OCR Character Count` | Integer | — |
| `OCR Performed At` | DateTime | — |
| `Strength` | Text / JSON | — |
| `Weakness` | Text / JSON | — |
| `Research impact` | Text / JSON | — |
| `Institution ranking` | Text / JSON | — |
| `Field relevance` | Text / JSON | — |
| `Teaching evidence` | Text / JSON | — |
| `Profile completeness` | Text / JSON | — |
| `Suitability` | Text / JSON | — |
| `Fit For Role` | Text / JSON | — |

### AU FR JOB

| Field / column | Suggested data type | Key / notes |
|---|---|---|
| `Job ID` | UUID / String | Primary key |
| `Vacancy Code` | String | — |
| `Job Title` | String | — |
| `College` | String | — |
| `Department` | String | — |
| `Application Opening Date` | Date | — |
| `Job Status` | String / Enum | — |
| `POC Enabled` | Boolean | — |
| `Source System` | String | — |
| `Source System Record ID` | String | — |
| `Configuration Version` | String | — |
| `Research Source Strategy` | String / Enum / JSON | — |
| `Ranking Rule` | String / JSON | — |
| `Default H-index Threshold` | Decimal / Integer | — |
| `Default Citation Threshold` | Integer | — |
| `Default Rank Threshold` | Integer | — |
| `Mandatory Field Keys` | JSON Array / Text | — |
| `Demo Email Enabled` | Boolean | — |
| `Size` | Integer | — |
| `Source Type` | String / Enum | — |
| `Name` | String | — |
| `Progress` | Decimal / Integer | — |
| `Is Uploaded` | Boolean | — |
| `ID` | String | Source-system identifier; confirm whether distinct from Job ID |
| `Mime Type` | String | — |
| `Source` | String | — |
| `File Extension` | String | — |
| `URL` | URL / String | — |

### AU FR CANDIDATE APPLICATION

| Field / column | Suggested data type | Key / notes |
|---|---|---|
| `Application ID` | UUID / String | Primary key |
| `Job` | UUID / String | Foreign key → AU FR JOB.Job ID |
| `Source CV File` | UUID / String | Foreign key → AU FR FILE.CV File ID |
| `Application Idempotency Key` | String | Unique/idempotency key |
| `Application Display Name` | String | — |
| `Record Classification` | String / Enum | — |
| `Application Status` | String / Enum | — |
| `Extraction Status` | String / Enum | — |
| `Metadata Status` | String / Enum | — |
| `Validation Status` | String / Enum | — |
| `Shortlist Gate Status` | String / Enum | — |
| `Full Name` | String | — |
| `Email` | String | — |
| `Normalized Email` | String | — |
| `Email Match Token` | String | — |
| `Phone Number` | String | — |
| `Date of Birth` | Date | — |
| `Age at Opening` | Integer | — |
| `Nationality` | String | — |
| `First Language` | String | — |
| `Second Language` | String | — |
| `Terminal Degree` | String | — |
| `Terminal Degree Field` | String | — |
| `Terminal Degree University` | String | — |
| `Graduation Year` | Integer | — |
| `Current Title` | String | — |
| `Current Employer` | String | — |
| `Missing Field Keys` | JSON Array / Text | — |
| `Missing Field Count` | Integer | — |
| `Research Source Used` | String / Enum | — |
| `Research Identity Status` | String / Enum | — |
| `Research Profile ID` | String | — |
| `Research Profile URL` | URL / String | — |
| `H-index` | Decimal / Integer | — |
| `Citation Count` | Integer | — |
| `QS Rank` | Integer | — |
| `QS Rank Band` | String / Enum | — |
| `THE Rank` | Integer | — |
| `THE Rank Band` | String / Enum | — |
| `Best University Rank` | Integer | — |
| `Best Rank Source` | String / Enum | — |
| `University Rank Outcome` | String / Enum | — |
| `Eligibility Reason Keys` | JSON Array / Text | — |
| `Extraction Confidence` | Decimal | Likely 0–1 or percentage; confirm scale |
| `Source Summary` | Long Text | — |
| `Validation Notes` | Long Text | — |
| `Last Processed At` | DateTime | — |
| `Publication Count` | Integer | — |
| `Publications Summary` | Long Text / JSON | — |
| `Reviewer Decision` | String / Enum | — |
| `Reviewer Evaluation Notes` | Long Text | — |
| `Candidate Img` | URL / String | Image URL or storage reference |

### AU FR FIELD EVIDENCE

| Field / column | Suggested data type | Key / notes |
|---|---|---|
| `Field Evidence ID` | UUID / String | Primary key |
| `Job` | UUID / String | Foreign key → AU FR JOB.Job ID |
| `Candidate Application` | UUID / String | Foreign key → AU FR CANDIDATE APPLICATION.Application ID |
| `CV File` | UUID / String | Foreign key → AU FR FILE.CV File ID |
| `Missing Information Request` | UUID / String | Foreign key → AU FR MISSING INFO REQUEST.Missing Information Request ID; optional |
| `Evidence Label` | String | — |
| `Evidence Idempotency Key` | String | Unique/idempotency key |
| `Source Run Key` | String | — |
| `Field Key` | String | — |
| `Value Type` | String / Enum | — |
| `Proposed Value` | Text / JSON | — |
| `Source Type` | String / Enum | — |
| `Source Locator` | String / URL | — |
| `Source Page` | Integer | — |
| `Source Excerpt` | Long Text | — |
| `Confidence Score` | Decimal | Likely 0–1 or percentage; confirm scale |
| `Review Status` | String / Enum | — |
| `Corrected Value` | Text / JSON | — |
| `Reviewed By User ID` | String | — |
| `Reviewed At` | DateTime | — |
| `Is Current` | Boolean | — |

### AU FR COMMUNICATION

| Field / column | Suggested data type | Key / notes |
|---|---|---|
| `Communication ID` | UUID / String | Primary key |
| `Job` | UUID / String | Foreign key → AU FR JOB.Job ID |
| `Candidate Application` | UUID / String | Foreign key → AU FR CANDIDATE APPLICATION.Application ID |
| `Missing Information Request` | UUID / String | Foreign key → AU FR MISSING INFO REQUEST.Missing Information Request ID; optional |
| `Shortlist Result` | String / Enum | — |
| `Communication Label` | String | — |
| `Communication Type` | String / Enum | — |
| `Direction` | String / Enum | — |
| `Channel` | String / Enum | — |
| `From Email` | String | — |
| `To Email` | String | — |
| `Recipient Match Token` | String | — |
| `Is Dummy Recipient` | Boolean | — |
| `Subject` | String | — |
| `Body` | Long Text | — |
| `Template Key` | String | — |
| `Template Version` | String | — |
| `Communication Status` | String / Enum | — |
| `Communication Idempotency Key` | String | Unique/idempotency key |
| `Approved By User ID` | String | — |
| `Approved At` | DateTime | — |
| `Sender Connection Key` | String | — |
| `Gmail Message ID` | String | — |
| `Gmail Thread ID` | String | — |
| `In Reply To Message ID` | String | — |
| `Sent At` | DateTime | — |
| `Received At` | DateTime | — |
| `Send Attempt Count` | Integer | — |
| `Blocked Reason Code` | String | — |
| `Last Error Code` | String | — |
| `Last Error Message` | Text | — |
| `reference_code` | String | — |

### AU FR VALIDATION

| Field / column | Suggested data type | Key / notes |
|---|---|---|
| `Validation Check ID` | UUID / String | Primary key |
| `Job` | UUID / String | Foreign key → AU FR JOB.Job ID |
| `Candidate Application` | UUID / String | Foreign key → AU FR CANDIDATE APPLICATION.Application ID |
| `Check Label` | String | — |
| `Validation Idempotency Key` | String | Unique/idempotency key |
| `Attempt Number` | Integer | — |
| `Is Current` | Boolean | — |
| `Check Type` | String / Enum | — |
| `Source Name` | String | — |
| `Check Status` | String / Enum | — |
| `Source Query` | Text | — |
| `Source Record ID` | String | — |
| `Evidence URL` | URL / String | — |
| `Research Profile ID` | String | — |
| `H-index Value` | Decimal / Integer | — |
| `Citation Count Value` | Integer | — |
| `University Name` | String | — |
| `Rank Value` | Integer | — |
| `Rank Band` | String / Enum | — |
| `Ranking Edition` | String / Integer | — |
| `Top 200 Outcome` | Boolean / String Enum | — |
| `Confidence Score` | Decimal | Likely 0–1 or percentage; confirm scale |
| `Review Required` | Boolean | — |
| `Review Decision` | String / Enum | — |
| `Reviewed By User ID` | String | — |
| `Reviewed At` | DateTime | — |
| `Checked By Actor Type` | String / Enum | — |
| `Checked By Actor ID` | String | — |
| `Checked At` | DateTime | — |
| `Result Summary` | Long Text | — |
| `Validation Notes` | Long Text | — |

### AU FR MISSING INFO REQUEST

| Field / column | Suggested data type | Key / notes |
|---|---|---|
| `Missing Information Request ID` | UUID / String | Primary key |
| `Job` | UUID / String | Foreign key → AU FR JOB.Job ID |
| `Candidate Application` | UUID / String | Foreign key → AU FR CANDIDATE APPLICATION.Application ID |
| `Request Label` | String | — |
| `Request Idempotency Key` | String | Unique/idempotency key |
| `Requested Field Keys` | JSON Array / Text | — |
| `Request Status` | String / Enum | — |
| `Request Reason` | String / Enum | — |
| `Response Due At` | DateTime | — |
| `Approved By User ID` | String | — |
| `Approved At` | DateTime | — |
| `Reply Received At` | DateTime | — |
| `Response Summary` | Long Text | — |
| `Response Reviewed By User ID` | String | — |
| `Response Reviewed At` | DateTime | — |
| `Applied Field Keys` | JSON Array / Text | — |
| `Applied At` | DateTime | — |
| `Last Error Code` | String | — |
| `Last Error Message` | Text | — |

### AU FR AUDIT EVENT

| Field / column | Suggested data type | Key / notes |
|---|---|---|
| `Audit Event ID` | UUID / String | Primary key |
| `Event Label` | String | — |
| `Event Time` | DateTime | — |
| `Event Scope` | String / Enum | — |
| `Actor Type` | String / Enum | — |
| `Actor ID` | String | — |
| `Action Key` | String | — |
| `Target Object Key` | String | Logical reference to target entity/table |
| `Target Record ID` | String | Logical reference to target record |
| `Job` | UUID / String | Logical foreign key → AU FR JOB.Job ID |
| `Candidate Application` | UUID / String | Logical foreign key → AU FR CANDIDATE APPLICATION.Application ID |
| `Missing Information Request` | UUID / String | Logical foreign key → AU FR MISSING INFO REQUEST.Missing Information Request ID |
| `Communication` | UUID / String | Logical foreign key → AU FR COMMUNICATION.Communication ID |
| `Correlation ID` | String | — |
| `Event Idempotency Key` | String | Unique/idempotency key |
| `Result Status` | String / Enum | — |
| `Changed Field Keys` | JSON Array / Text | — |
| `Reason Code` | String | — |
| `Reason Summary` | Long Text | — |
| `Metadata Summary` | JSON / Long Text | — |
| `Source Run ID` | String | — |

## 4. Primary and foreign key reference

| Table | Primary key | Inferred foreign-key fields |
|---|---|---|
| AU FR BATCH | `Batch ID` | `Job` → AU FR JOB.`Job ID` |
| AU FR FILE | `CV File ID` | `CV Batch` → AU FR BATCH.`Batch ID`; `Job` / `Job Id` → AU FR JOB.`Job ID`; `Duplicate Of CV File` → AU FR FILE.`CV File ID` |
| AU FR JOB | `Job ID` | None identified |
| AU FR CANDIDATE APPLICATION | `Application ID` | `Job` → AU FR JOB.`Job ID`; `Source CV File` → AU FR FILE.`CV File ID` |
| AU FR FIELD EVIDENCE | `Field Evidence ID` | `Job`; `Candidate Application`; `CV File`; optional `Missing Information Request` |
| AU FR COMMUNICATION | `Communication ID` | `Job`; `Candidate Application`; optional `Missing Information Request` |
| AU FR VALIDATION | `Validation Check ID` | `Job`; `Candidate Application` |
| AU FR MISSING INFO REQUEST | `Missing Information Request ID` | `Job`; `Candidate Application` |
| AU FR AUDIT EVENT | `Audit Event ID` | Optional logical references to `Job`, `Candidate Application`, `Missing Information Request`, and `Communication` |


---

*Ajman University Faculty Recruitment Screening POC — Data Model*
