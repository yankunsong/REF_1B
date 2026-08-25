# Consolidated Audit Trail (CAT) Reference Database Testing & Submission Guide

This guide provides comprehensive, step-by-step instructions for constructing, validating, and submitting paired JSON files to the CAT Reference Database. It outlines the exact file formats, naming conventions, data schemas, hashing algorithms, and specific techniques for intentionally triggering error codes to facilitate robust test-file generation.

---

## 1. Submission Fundamentals & Architecture

Submissions to the CAT Reference Database must always occur as a **paired set** consisting of two files:
1.  **Reference Data File (REF):** Contains customer and account metadata, excluding sensitive plaintext identifiers.
2.  **Transformed Identifiers File (TIDS):** Contains the obfuscated (hashed) Transformed Identifiers (TIDs) that map back to the customer records.

The separation of these files ensures that physical Customer and Account metadata is decoupled from cryptographically transformed identifiers during transit.

### SFTP Delivery & Directory Isolation
To maintain strict security boundaries, the two files must be uploaded to **separate SFTP host sites/directories**:

*   **Reference Data File (REF) Upload Directory:** `/submitterID/cat/ref/upload`
*   **Reference Data File (REF) Feedback Directory:** `/submitterID/cat/ref/feedback`
*   **Transformed Identifiers File (TIDS) Upload Directory:** `/submitterID/cat/tid/upload`
*   **Transformed Identifiers File (TIDS) Feedback Directory:** `/submitterID/cat/tid/feedback`

**Pairing Rule & Timeline:**
Processing is initiated *only* when a file in the `ref/upload` directory is paired with an identical base filename in the `tid/upload` directory. If a file is uploaded without its pair arriving on the other site within **60 minutes**, the submission will time out and reject.

---

## 2. File Naming Conventions

Both files must follow a strict, globally unique naming convention to pass initial file integrity checks.

### Filename Format
```text
<CAT Submitter ID>_<CAT Reporter CRD>_<File Generation Date>_[<Group>_]<File Kind>_<File Number>.<Format Extension>.<Compression Extension>
```

### Elements of the Filename
| Element | Data Type | Description | Required / Optional |
| :--- | :--- | :--- | :--- |
| **CAT Submitter ID** | Unsigned | The ID of the firm submitting the file to CAT. | Required |
| **CAT Reporter CRD** | Unsigned | The CRD number of the Industry Member whose data is being reported. | Required |
| **File Generation Date** | Date (`YYYYMMDD`) | The date the file was generated. Must be $\le$ current system date. | Required |
| **Group** | Alphanumeric(20) | User-defined string to ensure uniqueness. Must **not** be `refweb` for SFTP/direct uploads. | Optional |
| **File Kind** | Alphanumeric(30) | Must be `REF` for Reference Data, or `TIDS` for Transformed Identifiers. | Required |
| **File Number** | Unsigned | A 6-digit sequence number left-padded with zeros (e.g., `000001`). | Required |
| **Format Extension** | Alphanumeric(4) | Must be `json`. | Required |
| **Compression Extension** | Alphanumeric(3) | Must be `bz2`. (All files must be individually bzip2 compressed). | Required |

### Example Paired Filenames:
*   **Reference Data File:** `12345_67890_20260822_REF_000001.json.bz2`
*   **Transformed Identifiers File:** `12345_67890_20260822_TIDS_000001.json.bz2`

---

## 3. Data Types & Representation Rules

Each field in the JSON structure must comply with these precise data types to avoid file parsing or formatting failures:

1.  **Unsigned (JSON Number):** Greater than or equal to zero, no decimals, range up to $9,223,372,036,854,775,807$.
    *   *Warning:* **Leading zeros are strictly prohibited** in JSON Numbers. If you submit a number field like `"fdidRecordCount": 01`, it will fail JSON parsing and trigger a file integrity error.
2.  **Date (JSON Number):** An 8-digit integer in `YYYYMMDD` format.
    *   *Warning:* Because this is a JSON Number, **leading zeros are also prohibited** (e.g., do not pad or quote as a string).
3.  **Boolean (JSON Boolean):** Must be literal `true` or `false` (no quotes). If omitted, the default is interpreted as `false`.
4.  **Alphanumeric / Text (JSON String):** Enclosed in double quotes. Printable ASCII characters (32-126) except commas `,`, pipes `\|`, double quotes `"`, and `@`.
    *   *Backslash Escaping:* Backslashes `\` are reserved JSON characters and must be escaped by inserting a second backslash `\\`. For example, `1234\ABCD` must be written as `"1234\\ABCD"`.
5.  **Hexadecimal String (JSON String):** Hex-only string `[a-fA-F0-9]`, case-insensitive.
6.  **Choice (JSON String):** A string containing one of the explicit allowed values in the Data Dictionary.

---

## 4. Complete Schema & Data Field Dictionary

To build valid files or programmatically craft records that trigger specific error codes, you must understand every possible field in the JSON schema. Below is the complete data dictionary, indicating parent objects, field names, data types, Include Keys (**R** = Required, **C** = Conditional, **O** = Optional), and their allowable values or constraints.

---

### A. Reference Data File (REF) Fields

#### 1. Main Header Level
These fields reside at the root level of the Reference Data File JSON structure.

| Field Name | JSON Data Type | Include Key | Description & Validation Rules / Allowable Choices |
| :--- | :--- | :--- | :--- |
| **version** | Text (10) | **R** | The schema version under which the data is reported. Must be exactly `"1.0.0"`. |
| **catReporterCRD** | Unsigned | **R** | The Central Registration Depository (CRD) number of the Industry Member reporting the data. Must match the value in the filename. |
| **catSubmitterID** | Unsigned | **R** | The unique CAT-assigned ID of the firm submitting the file. Required even when self-reporting. |
| **correspondentCRD** | Unsigned | **C** | The CRD number of the introducing broker/correspondent firm. Required to be populated by clearing firms reporting custodied accounts (including DVP/RVP) for correspondents. |
| **fdidRecordCount** | Unsigned | **R** | The total number of objects present inside the `fdidRecordList` array. |
| **naturalPersonCustomerRecordCount** | Unsigned | **R** | The total number of objects present inside the `naturalPersonCustomerList` array. |
| **legalEntityCustomerRecordCount** | Unsigned | **R** | The total number of objects present inside the `legalEntityCustomerList` array. |
| **fdidRecordList** | Multi-Dimensional Array | **C** | Container array for FDID (Account/Relationship/Entity) records. Required if reporting one or more FDID records. |
| **naturalPersonCustomerList** | Multi-Dimensional Array | **C** | Container array for Natural Person Customer records. Required if reporting one or more natural persons. |
| **legalEntityCustomerList** | Multi-Dimensional Array | **C** | Container array for Legal Entity Customer records. Required if reporting one or more legal entities. |
| **correctionList** | Multi-Dimensional Array | **C** | Container array for Correction Action records. Required if reporting corrections for prior rejections. |

#### 2. `fdidRecordList` Object (FDID Record)
These fields define each individual FDID record in the `fdidRecordList` array.

| Field Name | JSON Data Type | Include Key | Description & Validation Rules / Allowable Choices |
| :--- | :--- | :--- | :--- |
| **fdidRecordID** | Unsigned | **R** | A unique reference number for the FDID Record within this single submission file (e.g., `1`, `2`, `3`). |
| **firmDesignatedID** | Text (40) | **R** | Unique, persistent identifier for the account, relationship, or entity. Leading/trailing spaces are removed during processing. **Prohibited values:** `"PENDING"` (case-insensitive) or only spaces. Must escape backslashes as `\\`. |
| **fdidType** | Choice | **R** | The type of the reported FDID. Allowable values:<br>• `"ACCOUNT"`<br>• `"RELATIONSHIP"`<br>• `"ENTITYID"` |
| **accountType** | Array [Choice] | **R** | Comma-separated array of account types. Allowable values:<br>• `"AVERAGE"` (firm average price account)<br>• `"DVP/RVP"` (Delivery/Receipt vs Payment account)<br>• `"EDUCATION"` (529 plan, Coverdell ESA, etc.)<br>• `"ENTITYID"` (Only allowable if `fdidType` is `"ENTITYID"`)<br>• `"ERROR"` (Error account)<br>• `"FIRM"` (Proprietary/inventory account)<br>• `"INSTITUTION"` (Institutional account per FINRA Rule 4512(c))<br>• `"MARKET"` (Market making or OCC clearing range 'M' account)<br>• `"MARGIN"` (Margin account)<br>• `"OPTION"` (Option account)<br>• `"OTHER"` (Other account type)<br>• `"RELATIONSHIP"` (Only allowable if `fdidType` is `"RELATIONSHIP"`)<br>• `"RETIREMENT"` (IRAs, 401(k), pension plans, etc.)<br>• `"UGMA/UTMA"` (Custodial accounts) |
| **DVPCustodianID** | Array [Alphanumeric (5)] | **C** | Required when `accountType` includes `"DVP/RVP"`. Comma-separated. If custodian is a U.S. broker-dealer, populate with its clearing number; if a bank, populate with its DTC number. Set to `"FOR"` for foreign custodians, or `"DTCRM"` where applicable. |
| **clearingBrokerID** | Array [Alphanumeric (4)] | **C** | The 4-digit NSCC Clearing ID of the Industry Member clearing the account. Must be populated if known; self-clearing firms report their own NSCC ID. |
| **branchOfficeCRD** | Unsigned | **C** | The CRD of the branch office to which the FDID is assigned. Required if assigned to a branch office other than the main office. |
| **registeredRepCRD** | Array [Unsigned] | **O** | Comma-separated CRD numbers of the Registered Representative(s) responsible for the account. |
| **fdidDate** | Date (8) | **R** | Account open date or relationship effective date in `YYYYMMDD` format (JSON Number; no leading zeros). |
| **fdidEndDate** | Date (8) | **C** | Account close date in `YYYYMMDD` format. Must be populated if `fdidEndReason` is present. |
| **fdidEndReason** | Choice | **C** | Reason why the FDID was ended. Must be populated if `fdidEndDate` is present. Allowable values:<br>• `"CORRECTION"` (FDID was not required to be reported; `fdidEndDate` must equal `fdidDate`)<br>• `"ENDED"` (Account was closed)<br>• `"REPLACED"` (FDID was replaced by another within the firm)<br>• `"OTHER"` (Other reason)<br>• `"TRANSFER"` (FDID transferred as part of a mass transfer across firms) |
| **replacedByFDID** | Text (40) | **C** | The new FDID replacing this one. Required if `fdidEndReason` is `"REPLACED"`. Must be a different value than `firmDesignatedID` and must reference an FDID in the current file or previously accepted. |
| **priorCATReporterCRD** | Unsigned | **C** | CRD of the transferring firm in a mass transfer scenario. Required if `priorCATReporterFDID` is populated. |
| **priorCATReporterFDID** | Text (40) | **C** | Original FDID value assigned by transferring firm. Required if `priorCATReporterCRD` is populated. |
| **fdidCustomerList** | Multi-Dimensional Array | **C** | Required when reporting an FDID for the first time or if no `fdidEndReason` is set. Max 2,000 customers per array. |

#### 3. `fdidCustomerList` Object (FDID Customer Record)
These fields define each customer-to-FDID association in the `fdidCustomerList` array.

| Field Name | JSON Data Type | Include Key | Description & Validation Rules / Allowable Choices |
| :--- | :--- | :--- | :--- |
| **customerRecordID** | Unsigned | **R** | Unique reference to the customer in this submission. Must match a `customerRecordID` in either `naturalPersonCustomerList` or `legalEntityCustomerList`, AND match an entry in the paired TIDS file. |
| **role** | Choice | **R** | The customer's role on the FDID. Allowable values:<br>• `"AUTH3RD"` (Authorized 3rd-party trader; not an account holder or employee)<br>• `"AUTHREP"` (Authorized trader who is an employee of reporting firm or affiliate)<br>• `"NTHOLDER"` (Account holder without trading authorization)<br>• `"TRDHOLDER"` (Account holder with trading authorization) |
| **hasDiscretion** | Boolean | **C** | Indicates trading discretion without prior holder approval. Must be present and populated if `role` is `"AUTH3RD"` or `"AUTHREP"`. Must be omitted or `false` if `role` is `"NTHOLDER"` or `"TRDHOLDER"`. |
| **roleStartDate** | Date (8) | **R** | Date on which the customer entered this role in `YYYYMMDD` format. |
| **roleEndDate** | Date (8) | **C** | Date on which the customer role ceased in `YYYYMMDD` format. Must be populated if `roleEndReason` is present. Must not be later than `fdidEndDate`. |
| **roleEndReason** | Choice | **C** | Reason role ended. Must be populated if `roleEndDate` is present. Allowable values:<br>• `"CORRECTION"` (Erroneously associated or not required to report)<br>• `"ENDED"` (Role on account ended, or account closed)<br>• `"REPLACED"` (Role ended due to FDID replacement or Input Identifier replacement)<br>• `"OTHER"` (Other reason/unable to ascertain)<br>• `"TRANSFER"` (Role ended due to mass transfer) |

#### 4. `naturalPersonCustomerList` Object (Natural Person Customer Record)
These fields define natural person customers.

| Field Name | JSON Data Type | Include Key | Description & Validation Rules / Allowable Choices |
| :--- | :--- | :--- | :--- |
| **customerRecordID** | Unsigned | **R** | Unique reference ID (must match an entry in `fdidCustomerList` and the paired TIDS file). |
| **customerType** | Array [Choice] | **R** | Comma-separated array of customer characteristics. Allowable values:<br>• `"ACCREDITED"` (Accredited investor under Securities Act Rule 501(a))<br>• `"ADVISER"` (Associated with an investment adviser)<br>• `"CP"` (Control person: officer, director, or 10%+ share owner of public company)<br>• `"EMPLOYEE"` (Employee or associated person of the firm/affiliates)<br>• `"FOREIGN"` (Natural Person that does not have a U.S. Tax Identifier)<br>• `"NOTAPPLICABLE"` (None of the defined terms apply)<br>• `"OTHBKR"` (Associated with another U.S. registered broker-dealer)<br>• `"TRUST"` (Customer is a trust) |

#### 5. `legalEntityCustomerList` Object (Legal Entity Customer Record)
These fields define legal entity customers.

| Field Name | JSON Data Type | Include Key | Description & Validation Rules / Allowable Choices |
| :--- | :--- | :--- | :--- |
| **customerRecordID** | Unsigned | **R** | Unique reference ID (must match an entry in `fdidCustomerList` and the paired TIDS file). |
| **customerType** | Array [Choice] | **R** | Comma-separated array of customer characteristics. Allowable values:<br>• `"ACCREDITED"` (Accredited investor under Securities Act Rule 501(a))<br>• `"ADVISER"` (U.S. Registered Investment Adviser)<br>• `"BD"` (U.S. Registered Broker-Dealer)<br>• `"FOREIGN"` (Legal Entity that does not have a U.S. Tax Identifier)<br>• `"NOTAPPLICABLE"` (None of the defined terms apply)<br>• `"RIC"` (Registered Investment Company)<br>• `"TRUST"` (Customer is a trust) |

#### 6. `correctionList` Object (Correction Action Record)
These fields are used to repair prior Data Validation rejections.

| Field Name | JSON Data Type | Include Key | Description & Validation Rules / Allowable Choices |
| :--- | :--- | :--- | :--- |
| **rejectionID** | Unsigned | **R** | The CAT-assigned `rejectionID` from the feedback of the prior rejected submission. |
| **correctionAction** | Choice | **R** | Action to resolve the rejection. Allowable values:<br>• `"CORRECTION"` (Repairing the record by providing a correcting field)<br>• `"DELETE"` (Deletes/clears the rejection without resubmitting a correcting ID) |
| **correctingFirmDesignatedID** | Text (40) | **C** | The new or correct FDID value. Required if `correctionAction` is `"CORRECTION"` and the prior error was against a `firmDesignatedID` (e.g., Error 22001). Must reference an FDID in this file or previously accepted. |
| **correctingCustomerRecordID** | Unsigned | **C** | The correct `customerRecordID` within this file. Required if `correctionAction` is `"CORRECTION"` and the prior error was against a Customer Record (e.g., Error 22501 or 22900). |

---

### B. Transformed Identifiers File (TIDS) Fields

#### 1. Main Header Level
These fields reside at the root level of the TIDS JSON structure.

| Field Name | JSON Data Type | Include Key | Description & Validation Rules / Allowable Choices |
| :--- | :--- | :--- | :--- |
| **version** | Text (10) | **R** | The schema version under which the data is reported. Must be exactly `"1.0.0"`. |
| **tidRecordCount** | Unsigned | **R** | The total number of objects present inside the `tidRecordList` array. |
| **tidRecordList** | Multi-Dimensional Array | **C** | Container array for TID records. Required if reporting one or more TID records. |

#### 2. `tidRecordList` Object (TID Record)
These fields define each individual Transformed Identifier record inside `tidRecordList`.

| Field Name | JSON Data Type | Include Key | Description & Validation Rules / Allowable Choices |
| :--- | :--- | :--- | :--- |
| **customerRecordID** | Unsigned | **R** | Links back to the identical `customerRecordID` in the paired Reference Data File. |
| **tidType** | Choice | **R** | The type of U.S. or foreign identifier used to generate the hash. Allowable values:<br>• `"EIN"` (Employer Identification Number)<br>• `"FOREIGN"` (Any foreign passport, NCI, LEI, etc. for customers with no U.S. Tax ID)<br>• `"SSN/ITIN"` (Social Security Number / Individual Taxpayer ID) |
| **foreignTIDType** | Choice | **C** | Required if `tidType` is `"FOREIGN"`. Must not be populated if `tidType` is not `"FOREIGN"`. Allowable values:<br>• `"NATIONALID"` (National registration or tax ID)<br>• `"LEI"` (Legal Entity Identifier; only allowed in `legalEntityCustomerList`)<br>• `"PASSPORT"` (Passport number; only allowed in `naturalPersonCustomerList`)<br>• `"PERMANENT"` (Permanent resident card; only allowed in `naturalPersonCustomerList`)<br>• `"DRIVERLICENSE"` (Driver's license; only allowed in `naturalPersonCustomerList`)<br>• `"OTHGOVT"` (Other government-issued regional identifier) |
| **foreignTIDCountryCd** | Choice | **C** | ISO 3166-1 alpha-2 code of the issuing country. Required if `tidType` is `"FOREIGN"` and `foreignTIDType` is **not** `"LEI"`. Must not be `"US"`. |
| **tidValue** | Hexadecimal (64) | **R** | The 64-byte SHA-256 hex string generated from the plaintext Input Identifier. Case-insensitive. |
| **replacedByTIDType** | Choice | **C** | The specific type of the new Input Identifier. Required if `replacedByTID` is populated. Allowable values: `"EIN"`, `"FOREIGN"`, `"SSN/ITIN"`. |
| **replacingForeignTIDType** | Choice | **C** | The specific foreign identifier type of the new TID. Required if `replacedByTIDType` is `"FOREIGN"`. Choices: same as `foreignTIDType`. |
| **replacingForeignTIDCountryCd** | Choice | **C** | ISO 3166-1 alpha-2 code of the issuing country for the new foreign TID. Required if `replacedByTIDType` is `"FOREIGN"` and `replacingForeignTIDType` is **not** `"LEI"`. Must not be `"US"`. |
| **replacedByTID** | Hexadecimal (64) | **C** | The 64-byte SHA-256 hex string of the new Input Identifier replacing this customer's identifier. Must be provided if customer's role on account ended with reason `"REPLACED"`. Each `replacedByTID` must have a corresponding active record in the TIDS file. |

---

## 5. Legitimate paired JSON Submission Example



Below is a complete, syntactically and relationally correct paired submission representing an Industry Member (`catReporterCRD: 67890`) using a Submitter (`catSubmitterID: 12345`) to report an option account with natural person and foreign legal entity customers.

### Reference Data File (REF)
**Filename:** `12345_67890_20260822_REF_000001.json` (to be compressed to `.json.bz2`)
```json
{
  "version": "1.0.0",
  "catReporterCRD": 67890,
  "catSubmitterID": 12345,
  "fdidRecordCount": 1,
  "naturalPersonCustomerRecordCount": 1,
  "legalEntityCustomerRecordCount": 1,
  "fdidRecordList": [
    {
      "fdidRecordID": 1,
      "firmDesignatedID": "ValidTestAccount001",
      "fdidType": "ACCOUNT",
      "accountType": ["OPTION"],
      "fdidDate": 20260115,
      "fdidCustomerList": [
        {
          "customerRecordID": 101,
          "role": "TRDHOLDER",
          "roleStartDate": 20260115
        },
        {
          "customerRecordID": 202,
          "role": "AUTH3RD",
          "hasDiscretion": true,
          "roleStartDate": 20260520
        }
      ]
    }
  ],
  "naturalPersonCustomerList": [
    {
      "customerRecordID": 101,
      "customerType": ["NOTAPPLICABLE"]
    }
  ],
  "legalEntityCustomerList": [
    {
      "customerRecordID": 202,
      "customerType": ["FOREIGN"]
    }
  ]
}
```

### Transformed Identifiers File (TIDS)
**Filename:** `12345_67890_20260822_TIDS_000001.json` (to be compressed to `.json.bz2`)
```json
{
  "version": "1.0.0",
  "tidRecordCount": 2,
  "tidRecordList": [
    {
      "customerRecordID": 101,
      "tidType": "SSN/ITIN",
      "tidValue": "a9f8749b5c210d3e5e4f210d6e8f420a96ef8e3c1a2d3f4b5c6d7e8f90abcdef"
    },
    {
      "customerRecordID": 202,
      "tidType": "FOREIGN",
      "foreignTIDType": "LEI",
      "tidValue": "bc82a170fb9023ef4512da87b32ef61a9bc7ef10de234a56cb89de12abef0234"
    }
  ]
}
```

---

## 6. Input Identifier to TID Translation Logic

Plaintext identifiers (SSN, ITIN, EIN, Foreign IDs) are **Sensitive Identifiers** and must **never** appear in the Reference Data File. They are translated into a 64-byte hexadecimal SHA-256 hash inside the TIDS file using strict formatting rules.

### Hashing Format Rules
1.  **U.S. Tax Identifiers (SSN/ITIN/EIN):** Must contain exact hyphenation prior to hashing.
    *   **SSN or ITIN:** Format must be `999-99-9999` (9 digits, 2 hyphens).
    *   **EIN:** Format must be `99-9999999` (9 digits, 1 hyphen).
2.  **Foreign Identifiers (LEI, Passport, National ID, etc.):**
    *   Remove all spaces (leading, trailing, and internal kerning).
    *   Remove all hyphens and punctuation (colons, semicolons, etc.).
    *   Do **not** attach the country code or `foreignTIDType` to the string prior to hashing (these are reported as separate fields).
    *   Apply SHA-256 to the cleaned alphanumeric string.

### Allowed / Blocked Ranges for SSN/ITIN Hashing
To be "legitimate," the plaintext SSN/ITIN used to generate the hash must **not** violate these social security administration assignment rules:
*   **Area Number (First 3 Digits):** Must not be `000` or `666`.
*   **Group Number (Middle 2 Digits):** Must not be `00`.
*   **Serial Number (Last 4 Digits):** Must not be `0000`.
*   **Blocked Series:** Must not contain sequential or repeating digits (e.g., `111-11-1111`, `123-45-6789`).

---

## 7. How to Trigger Specific Error Codes (Test Scenarios)

You can intentionally construct invalid JSON paired submissions to verify that your system (or the CAT pipeline) properly handles file-level and record-level errors. Below are the most common error codes and how to trigger them.

### File Integrity Errors (Triggers File-Level Rejection)

#### 1. Inaccurate Record Counts (Error Code: 21007 or 21507)
*   **The Rule:** The header count fields (`fdidRecordCount`, `naturalPersonCustomerRecordCount`, `legalEntityCustomerRecordCount` in REF; `tidRecordCount` in TIDS) must exactly match the number of records in the respective array.
*   **How to Trigger:** Set `fdidRecordCount` to `10` in the REF header, but only provide 1 object inside the `fdidRecordList` array.
*   **Expected Result:** File rejected during the File Integrity stage.

#### 2. Invalid Group Value (Error Code: 21010)
*   **The Rule:** Submissions uploaded via SFTP or the Reporter Portal must not use a filename containing the Group value `refweb` (which is reserved strictly for interactive manual web form submissions).
*   **How to Trigger:** Name your upload file `12345_67890_20260822_refweb_REF_000001.json.bz2`.
*   **Expected Result:** Rejected on upload with Error 21010.

#### 3. Unpaired Timeout (Error Code: 21014 or 21514)
*   **The Rule:** The paired `REF` and `TIDS` files must arrive within 60 minutes of each other.
*   **How to Trigger:** Post a valid `REF` file to `/submitterID/cat/ref/upload` but do not upload the corresponding `TIDS` file.
*   **Expected Result:** 60 minutes after upload, the REF file fails with Error 21014, and the feedback shows `COMPLETED_FILE_TIMEOUT`.

#### 4. JSON Schema Violations - Leading Zeros (Error Code: 21011 or 21511)
*   **The Rule:** JSON parsing doesn't allow leading zeros in a JSON Number.
*   **How to Trigger:** Set the open date or a count field as a JSON Number with a leading zero:
    ```json
    "fdidDate": 01202615
    ```
*   **Expected Result:** Structural parsing error, resulting in a `COMPLETED_INTEGRITY_ERROR` feedback file.

---

### Data Validation Errors (Triggers Record-Level Rejection)

#### 6. Missing or Invalid FDID (Error Code: 22001)
*   **The Rule:** FDID value cannot be spaces or contain the literal "PENDING" (case-insensitive).
*   **How to Trigger:**
    ```json
    "firmDesignatedID": "PENDING"
    ```
*   **Expected Result:** Record rejected with Error 22001.

#### 7. End Date Set Prior to Open Date (Error Code: 22009)
*   **The Rule:** `fdidEndDate` must be equal to or later than `fdidDate`.
*   **How to Trigger:**
    ```json
    "fdidDate": 20260515,
    "fdidEndDate": 20260115,
    "fdidEndReason": "ENDED"
    ```
*   **Expected Result:** Record rejected with Error 22009.

#### 8. Multiple Active Roles (Error Code: 22042)
*   **The Rule:** A single CAT Customer (referenced by `customerRecordID`) can only have one active role (no `roleEndDate` populated) on a given FDID at any point in time.
*   **How to Trigger:** Create an FDID Record where the same customer record ID appears multiple times in the `fdidCustomerList` without a closed role date:
    ```json
    "fdidCustomerList": [
      { "customerRecordID": 101, "role": "TRDHOLDER", "roleStartDate": 20260115 },
      { "customerRecordID": 101, "role": "AUTH3RD", "hasDiscretion": true, "roleStartDate": 20260115 }
    ]
    ```
*   **Expected Result:** FDID Record rejected with Error 22042.

#### 8. No Customer Association with Trading Capabilities (Error Code: 22071)
*   **The Rule:** Each active FDID must have at least one active customer association representing a person with trading authority. This means a role of `TRDHOLDER`, or an `AUTHREP`/`AUTH3RD` role where `hasDiscretion` is `true`.
*   **How to Trigger:** Provide only an account holder who does not have trading authority:
    ```json
    "fdidCustomerList": [
      {
        "customerRecordID": 101,
        "role": "NTHOLDER",
        "roleStartDate": 20260115
      }
    ]
    ```
*   **Expected Result:** Rejection 22071.

#### 9. Customer Record Linkage Failure (Error Code: 22526)
*   **The Rule:** Every `customerRecordID` defined in the REF file must exist in the paired TIDS file, and vice-versa.
*   **How to Trigger:** Declare `"customerRecordID": 999` in the REF file's `naturalPersonCustomerList`, but omit a record for `999` in the TIDS file's `tidRecordList`.
*   **Expected Result:** Rejection 22526.

#### 10. Natural Person / Legal Entity Data Mix-Ups (Error Codes: 22534, 22535, 22541, 22542)
*   **The Rules:**
    *   **Natural Persons** cannot use `tidType: "EIN"` or `foreignTIDType: "LEI"`.
    *   **Legal Entities** cannot use `tidType: "SSN/ITIN"` or `foreignTIDType: "DRIVERLICENSE"`, `"PASSPORT"`, or `"PERMANENT"`.
*   **How to Trigger:** Create a customer record inside the `legalEntityCustomerList` of the REF file, but in the TIDS file map their `customerRecordID` to `"tidType": "SSN/ITIN"`.
*   **Expected Result:** Rejection with Error 22541.

#### 11. Invalid SSN Range Hashing (Warning Code: 24906 / Error Code: 22900)
*   **The Rule:** Hashed TIDs must be generated from valid SSN/ITIN ranges (e.g., no `000` area codes).
*   **How to Trigger:**
    1.  Take the string `000-12-3456` (invalid area code `000`).
    2.  Apply a SHA-256 hash to it: `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` (or any valid SHA-256 representation of that string).
    3.  Report this value as the `tidValue` with `"tidType": "SSN/ITIN"` in the TIDS file.
*   **Expected Result:** The TIDS file logs Warning 24906, and the paired REF file customer record is rejected with Error 22900 (Malformed TID Record).

---

## 8. Submitting & Troubleshooting Checklist

Before finalizing your test files, run this quick pre-flight checklist:

*   [ ] **Validation of JSON:** Are your files syntactically valid JSON (braces matched, no trailing commas)?
*   [ ] **Compression Check:** Did you compress each file individually using `bzip2`? Do not bundle them inside a single `.zip` or `.tar` archive.
*   [ ] **No Plaintext IDs:** Double-check that no actual SSNs, EINs, or Passports appear in the REF file.
*   [ ] **Linkage Integrity:** Verify that every `customerRecordID` in your REF file has a matching counterpart in the TIDS file.
*   [ ] **Lead Zero Cleanliness:** Ensure that integers (such as `fdidDate: 20260101` or `fdidRecordCount: 3`) do not have leading zeros and are written as JSON Numbers (no quotes).
*   [ ] **Backslash Escape:** If your FDIDs contain a backslash `\`, is it escaped as `\\`?
*   [ ] **Trading Capability:** Does your account have at least one active `TRDHOLDER` or an `AUTHREP`/`AUTH3RD` with `hasDiscretion: true`?


---

## Appendix B: Comprehensive CAT Reference Database Error & Warning Codes Reference

This appendix lists every error and warning code defined in the CAT Reference Database Technical Specifications [20]. Use these codes to design automated test scripts and verify your error-handling and correction workflows.

### B.1 Reference Data File Integrity Errors (21001 – 21021)
These errors trigger file-level rejections during the initial ingestion phase of the **Reference Data (REF) File** [15, 20].

| Error Code | Error Description | Detailed Explanation / Cause | How to Trigger for Testing |
| :--- | :--- | :--- | :--- |
| **21001** | Duplicate File | A file with the same base name was previously accepted by the Reference Database. | Upload a file with a base name identical to a previously successful submission. |
| **21002** | Missing or Invalid CAT Submitter ID | Submitter ID is missing, negative, or not numeric. | Omit `catSubmitterID` from the REF JSON header. |
| **21003** | Missing or Invalid CAT Reporter CRD | Reporter CRD is missing, invalid, or inactive. | Set `catReporterCRD` to an inactive or non-existent CRD number. |
| **21004** | Missing or Invalid File Generation Date | File Generation Date is missing or is not a valid date format. | Set the generation date token in the filename to `20261345` (invalid month). |
| **21006** | Unauthorized CAT Submitter ID | The Submitter ID is not authorized to submit for the Reporter CRD. | Use a valid Submitter ID that does not have an active transmitting relationship with the Reporter CRD in the portal. |
| **21007** | Missing or Invalid `fdidRecordCount` | Header count is missing, negative, or does not match the actual array size. | Declare `"fdidRecordCount": 100` but provide only 2 records in `fdidRecordList`. |
| **21008** | Missing or Invalid version | Schema version in the REF file is missing or invalid. | Change `"version": "1.0.0"` to `"version": "9.9.9"`. |
| **21010** | Invalid Reference Database Filename | Filename does not follow the strict format, or direct/SFTP upload uses group `refweb`. | Name your file using spaces, lowercase extensions, or include the group `refweb` in an SFTP submission. |
| **21011** | Reference Data File not Readable | REF file is not valid JSON, has bad characters, or schema violations. | Submit a REF file with a missing closing bracket `}` or trailing comma in an array. |
| **21012** | Unknown Attribute Name | The file contains a top-level JSON attribute not defined in the schema. | Add a non-existent field like `"extraHeaderField": "garbage"` at the root level. |
| **21013** | Reference Data File cannot be Uncompressed | The file failed bzip2 decompression. | Rename a standard text file with a `.bz2` extension without actually compressing it. |
| **21014** | Paired Transformed Identifiers File not received | Pairing timeout occurred. | Upload a valid REF file but do not upload its companion TIDS file within 60 minutes. |
| **21016** | Missing or Invalid `naturalPersonCustomerRecordCount` | Header count is missing, negative, or does not match natural person array size. | Set `"naturalPersonCustomerRecordCount": 5` but provide only 1 record in `naturalPersonCustomerList`. |
| **21017** | Missing or Invalid `legalEntityCustomerRecordCount` | Header count is missing, negative, or does not match legal entity array size. | Set `"legalEntityCustomerRecordCount": 0` but include records in `legalEntityCustomerList`. |
| **21018** | Invalid `correspondentCRD` | The correspondent CRD value is not a valid, active CRD number. | Set `"correspondentCRD": 999999999` (exceeds valid range/non-existent). |
| **21019** | Duplicate occurrences of a field exist | A JSON attribute appears more than once in the same object. | Format the header with duplicate keys: `{"version": "1.0.0", "version": "1.0.0", ...}`. |
| **21021** | Reset in progress | A full database reset is currently underway for this Industry Member. | Submit files while a formal data reset request is being processed by the FINRA CAT helpdesk. |

---

### B.2 Transformed Identifiers File Integrity Errors (21501 – 21516)
These errors trigger file-level rejections during the initial ingestion phase of the **Transformed Identifiers (TIDS) File** [15, 20].

| Error Code | Error Description | Detailed Explanation / Cause | How to Trigger for Testing |
| :--- | :--- | :--- | :--- |
| **21501** | Duplicate File | A file with the same base name was previously accepted by the Reference Database. | Upload a TIDS file with a base name identical to a previously successful submission. |
| **21504** | Missing or Invalid File Generation Date | File Generation Date in the filename or header is missing or invalid. | Set the date portion of the TIDS filename to a future date (e.g. tomorrow). |
| **21507** | Missing or Invalid `tidRecordCount` | Header count is missing, negative, or does not match actual array size. | Set `"tidRecordCount": 0` but include records in `tidRecordList`. |
| **21508** | Missing or Invalid `version` | Schema version in the TIDS file is missing or invalid. | Change `"version": "1.0.0"` to an empty string `""`. |
| **21510** | Invalid Transformed Identifiers Filename | TIDS filename does not follow the strict format. | Name your file `TIDS_12345_67890.json.bz2` (missing required tokens). |
| **21511** | Transformed Identifiers File not Readable | TIDS file is not valid JSON or violates schema constraints. | Submit a TIDS file with unquoted keys or unescaped strings. |
| **21512** | Unknown Attribute Name | The TIDS file contains a file-level attribute not defined in the schema. | Add `"unexpectedField": 123` to the root of the TIDS JSON object. |
| **21513** | Transformed Identifiers File cannot be Uncompressed | The file failed bzip2 decompression. | Submit a corrupted or zero-byte bzip2 archive. |
| **21514** | Paired Reference Data File not received | Pairing timeout occurred. | Upload a TIDS file but do not upload its companion REF file within 60 minutes. |
| **21516** | Duplicate occurrences of a field exist | A JSON attribute appears more than once in the same object. | Submit a TIDS file containing a duplicate key in a TID record object. |

---

### B.3 Reference Data Field-Level Validation Errors (22001 – 22914)
These errors trigger record-level rejections during the semantic validation phase of individual records in the **Reference Data (REF) File** [16, 20].

| Error Code | Error Description | Detailed Explanation / Cause | How to Trigger for Testing |
| :--- | :--- | :--- | :--- |
| **22001** | Missing or Invalid `firmDesignatedID` | FDID is missing, blank, only spaces, or contains the forbidden word `"PENDING"`. | Set `"firmDesignatedID": "PENDING"` or `"   "`. |
| **22002** | Duplicated `firmDesignatedID` | An FDID is declared more than once in the same submission file. | Include two separate records inside `fdidRecordList` with the same `firmDesignatedID` value. |
| **22003** | Missing or Invalid `fdidRecordID` | The record's unique tracker ID is missing, negative, or not numeric. | Omit `fdidRecordID` or set it to `-5`. |
| **22004** | Duplicated `fdidRecordID` | The tracker ID appears more than once in the same file. | Provide two different FDID records with the same `"fdidRecordID": 1`. |
| **22005** | Missing or Invalid `fdidType` | Value is missing or not in the choices (`ACCOUNT`, `RELATIONSHIP`, `ENTITYID`). | Set `"fdidType": "PROPRIETARY"`. |
| **22007** | Missing or Invalid format of `fdidDate` | FDID opening date is invalid or has leading zeros. | Set `"fdidDate": 2026010` (7 digits) or `"fdidDate": "20260115"` (string instead of number). |
| **22008** | Missing or Invalid `fdidEndDate` | Closed date is invalid or missing when an end reason is provided. | Provide `"fdidEndReason": "ENDED"` but omit `fdidEndDate`. |
| **22009** | `fdidEndDate` set prior to `fdidDate` | Closed date is chronologically before the open date. | Set `"fdidDate": 20260520` and `"fdidEndDate": 20260101`. |
| **22010** | Missing or Invalid `fdidEndReason` | End reason is invalid or missing when an end date is provided. | Provide `"fdidEndDate": 20260520` but omit `fdidEndReason`. |
| **22011** | Missing or Invalid `replacedByFDID` | Missing or invalid format of the replacing FDID string. | Provide `"fdidEndReason": "REPLACED"` but omit the `replacedByFDID` field. |
| **22018** | Unknown Field Name (Record-Level) | An invalid field name is included inside an FDID Record object. | Include `"invalid_field_name": true` inside an object in the `fdidRecordList`. |
| **22024** | `replacedByFDID` must not equal `firmDesignatedID` | Self-replacement is forbidden. | Set `"firmDesignatedID": "ACC1"` and `"replacedByFDID": "ACC1"` with end reason `REPLACED`. |
| **22034** | Data type violation – FDID Record | A value violates the designated JSON data type. | Provide an array of numbers instead of an array of strings for `accountType`. |
| **22040** | Missing `fdidCustomerList` | No customer list provided for a new active FDID. | Submit a new FDID record with no `fdidCustomerList` array. |
| **22041** | Missing/Invalid `customerRecordID` in `fdidCustomerList` | Customer Record ID is missing, or does not point to a declared customer record in REF. | Set `"customerRecordID": 999` in `fdidCustomerList` but do not define record `999` in the REF lists. |
| **22042** | Multiple active roles for CAT Customer | A single customer has more than one role without an end date on an FDID. | Provide two customer associations for ID `101` with different roles, both missing end dates. |
| **22043** | Missing or Invalid `role` | Role is missing or not in choices (`TRDHOLDER`, `NTHOLDER`, `AUTHREP`, `AUTH3RD`). | Set `"role": "OWNER"`. |
| **22044** | Missing or Invalid `roleStartDate` | Role start date is missing or invalid. | Omit `roleStartDate` from a customer association object. |
| **22045** | Missing or Invalid `roleEndDate` | Role end date is invalid or missing when a role end reason is provided. | Provide `roleEndReason` but omit `roleEndDate`. |
| **22046** | `roleEndDate` set prior to `roleStartDate` | Role end date is chronologically before the role start date. | Set `"roleStartDate": 20260520` and `"roleEndDate": 20260101`. |
| **22047** | Missing or Invalid `roleEndReason` | Role end reason is invalid or missing when an end date is provided. | Provide `"roleEndDate": 20260520` but omit `roleEndReason`. |
| **22048** | Associated Customer Record rejected | The FDID rejected because a linked customer record in the same file failed validation. | Intentionally trigger an error on Customer `101` (e.g. invalid `customerType`) to reject its parent FDID. |
| **22049** | Missing or Invalid `accountType` | Account type array is missing or contains invalid values. | Set `"accountType": ["INVALID_TYPE"]` or omit the field. |
| **22052** | Invalid `branchOfficeCRD` | The branch office CRD is not a valid, registered branch number. | Set `"branchOfficeCRD": 123456789` (non-existent branch office CRD). |
| **22054** | Missing or Invalid `priorCATReporterCRD` | Missing or invalid CRD of the transferring firm in a mass transfer. | Set `priorCATReporterFDID` but omit `priorCATReporterCRD` or set it to an invalid number. |
| **22058** | Missing or Invalid `priorCATReporterFDID` | Missing or invalid original FDID of the transferring firm in a mass transfer. | Set `priorCATReporterCRD` but omit `priorCATReporterFDID`. |
| **22061** | Missing or invalid `hasDiscretion` | Missing for `AUTH3RD`/`AUTHREP` roles, or set to `true` for `TRDHOLDER`/`NTHOLDER`. | Set `"role": "TRDHOLDER"` and `"hasDiscretion": true`, or set `"role": "AUTH3RD"` and omit `hasDiscretion`. |
| **22064** | Invalid `clearingBrokerID` | Clearing broker ID is not formatted as a 4-digit alphanumeric string. | Set `"clearingBrokerID": ["12"]` (too short, must be exactly 4 characters). |
| **22065** | Invalid `registeredRepCRD` | Registered representative CRD is formatted with leading zeros or is non-numeric. | Set `"registeredRepCRD": [00123]` (JSON number representation removes leading zeros, causing format issues). |
| **22067** | `roleEndDate` set later than `fdidEndDate` | Customer role end date is set after the account closed date. | Set `"fdidEndDate": 20260115` and `"roleEndDate": 20260520` on the same record. |
| **22068** | No active CAT Customer associations | Active FDID has no customer with an open effective date range. | Close all customer roles (provide `roleEndDate` and `roleEndReason` for all) but leave the FDID active. |
| **22069** | Improper combination of `accountType` and `fdidType` | `ENTITYID` or `RELATIONSHIP` types are mixed with `ACCOUNT` type. | Set `"fdidType": "ACCOUNT"` and `"accountType": ["ENTITYID"]`. |
| **22071** | No Customer with trading capabilities | No associated active customer is authorized to trade the account. | Report only a customer with `"role": "NTHOLDER"`. |
| **22075** | Missing or Invalid `DVPCustodianID` | Missing when `accountType` includes `DVP/RVP`. | Set `"accountType": ["DVP/RVP"]` but omit `DVPCustodianID`. |
| **22078** | Duplicate role for CAT Customer | A single customer record ID is assigned the same role multiple times. | Declare `"role": "TRDHOLDER"` in two different array objects for the same `customerRecordID`. |
| **22501** | Missing or Invalid `customerRecordID` | ID is missing or non-numeric inside the customer list arrays. | Submit a customer record and omit the `customerRecordID` field. |
| **22502** | Duplicated `customerRecordID` | A customer record ID appears more than once across the REF lists. | Define `"customerRecordID": 101` in both `naturalPersonCustomerList` and `legalEntityCustomerList`. |
| **22522** | Data type violation – Customer Record | A customer field value violates its designated JSON data type. | Provide a number instead of an array of strings for `customerType`. |
| **22523** | Customer Record rejected due to parent FDID rejection | The customer rejected because its parent FDID record was rejected or no parent FDID exists. | Declare a customer record in REF but do not link it to any FDID in `fdidCustomerList`, or reject the parent FDID. |
| **22524** | Missing or Invalid `customerType` | Customer type array is missing or contains invalid values. | Set `"customerType": ["INVALID_TYPE"]` or omit the field. |
| **22526** | `customerRecordID` not present in paired TIDS | The customer declared in REF has no corresponding record in the TIDS file. | Define `"customerRecordID": 101` in the REF file but omit a record for `101` in the paired TIDS file. |
| **22529** | Customer Record rejected due to sister record failure | Rejection of one version of a customer propagates to all other versions. | Report multiple versions of customer `101` in REF and trigger a validation error on one version. |
| **22533** | Multiple instances of CAT Customer with differing data | Multiple versions of the same customer (same TID) use conflicting structures. | Map the same hashed TID to two customer records in the same file where one is Natural and the other is Legal Entity. |
| **22534** | Natural Person with improper `foreignTIDType` | Natural Person record uses a `foreignTIDType` of `"LEI"`. | In the TIDS file, set `"tidType": "FOREIGN"`, `"foreignTIDType": "LEI"`, and map its ID to a `naturalPersonCustomerList` record. |
| **22535** | Legal Entity with improper `foreignTIDType` | Legal Entity uses an ID type only allowed for natural persons. | In TIDS, set `"tidType": "FOREIGN"`, `"foreignTIDType": "PASSPORT"`, and map its ID to a `legalEntityCustomerList` record. |
| **22541** | Legal Entity with improper `tidType` | Legal Entity uses a U.S. natural person tax ID type (`SSN/ITIN`). | Map a TIDS record with `"tidType": "SSN/ITIN"` to a customer in the `legalEntityCustomerList`. |
| **22542** | Natural Person with improper `tidType` | Natural Person uses a U.S. legal entity tax ID type (`EIN`). | Map a TIDS record with `"tidType": "EIN"` to a customer in the `naturalPersonCustomerList`. |
| **22546** | Unknown attribute on Customer Record | A customer object contains an attribute not known under the schema. | Add `"middleName": "John"` inside a `naturalPersonCustomerList` object. |
| **22900** | Malformed TID Record – Customer not processed | The linked TIDS record was structurally invalid, halting REF customer processing. | Intentionally fail a schema rule in the TIDS record (e.g. submit an empty `tidValue`) associated with the customer. |
| **22914** | Paired TID Record failed validation | The linked TIDS record failed validation checks (like range checks). | Trigger a range violation warning (e.g. SSN starting with `000` which generates Warning 24906) on the TIDS record. |
| **23999** | Unhandled Exception | An unexpected system error occurred during processing. | (Internal system error, cannot be triggered reliably with normal data). |

---

### B.4 Data Layer Validation Error Codes (23004 – 23005)
These errors occur when the submitted record is cross-referenced against the historical database state [17, 20].

| Error Code | Error Description | Detailed Explanation / Cause | How to Trigger for Testing |
| :--- | :--- | :--- | :--- |
| **23004** | `replacedByFDID` set to an unknown value | The replacement FDID does not exist historically or in the current file. | Submit `"fdidEndReason": "REPLACED"`, `"replacedByFDID": "AccNotExist"`, and do not include `"AccNotExist"` in the file. |
| **23005** | `fdidEndDate` set prior to replacing record open date | The closed date of the old FDID is before the open date of the replacing FDID. | Submit `"fdidEndDate": 20260115` on a replaced record, but the replacing record `"fdidDate"` is set to `20260520`. |

---

### B.5 Reference Data File Validation Warnings (24001 – 24009)
These warnings are generated during the processing of the **Correction List** inside the Reference Data File. **Note: Warnings do not reject the file or record and do not require repair** [20].

| Warning Code | Warning Description | Detailed Explanation / Cause | How to Trigger for Testing |
| :--- | :--- | :--- | :--- |
| **24001** | Missing or Invalid `rejectionID` | The `rejectionID` inside the `correctionList` is unknown or invalid. | Include a Correction Record with `"rejectionID": 999999999` (non-existent ID). |
| **24002** | Missing or Invalid `correctionAction` | The correction action is missing or not in choices (`CORRECTION`, `DELETE`). | Omit `correctionAction` or set it to `"UPDATE"`. |
| **24003** | Missing/Invalid `correctingFirmDesignatedID` | The correcting FDID does not exist in the database or the current file. | Submit `"correctionAction": "CORRECTION"` but provide a non-existent `correctingFirmDesignatedID`. |
| **24005** | Improper correction attempt | The `rejectionID` points to an error code that cannot be repaired via the correction list. | Submit a Correction Record pointing to a rejection caused by a data layer error (like 23005) rather than a parser/schema error. |
| **24006** | Unknown Field Name inside `correctionList` | The correction list object contains a field not known to the schema. | Add `"metadata": "notes"` inside a correction list object. |
| **24007** | Missing/Invalid `correctingCustomerRecordID` | The correcting customer record ID does not exist in the current file. | Submit `"correctionAction": "CORRECTION"`, but set `correctingCustomerRecordID` to `999` (which is not defined in the file). |
| **24008** | Data type violation - `correctionList` | A correction field value violates its designated JSON data type. | Provide a string instead of a number for `rejectionID`. |
| **24009** | `rejectionID` was Previously Repaired | An attempt was made to repair an error that was already closed/repaired. | Include a Correction Record with a `rejectionID` that has already been successfully repaired in a previous submission. |

---

### B.6 Transformed Identifiers File Validation Warnings (24901 – 24917)
These warnings are generated inside the **Transformed Identifiers (TIDS) Feedback File** and reflect validation issues with hashed identifier records. **Note: Warnings do not reject the TIDS file itself, but they will cascade to cause record-level Data Validation Error 22914 or 22900 on the paired REF file customer record** [17, 20].

| Warning Code | Warning Description | Detailed Explanation / Cause | How to Trigger for Testing |
| :--- | :--- | :--- | :--- |
| **24901** | Missing or invalid `customerRecordID` | The customer tracker ID is missing or invalid in TIDS. | Submit a TIDS record and omit the `customerRecordID` field. |
| **24902** | Missing or invalid `tidType` | The tax ID type is missing or invalid. | Set `"tidType": "PASSPORT"` (invalid; must be `SSN/ITIN`, `EIN`, or `FOREIGN`). |
| **24903** | Missing or invalid `foreignTIDType` | Missing when `tidType` is `FOREIGN`, or included when it is not. | Set `"tidType": "SSN/ITIN"` and include `"foreignTIDType": "PASSPORT"`, or set `"tidType": "FOREIGN"` and omit the field. |
| **24904** | Missing or invalid `foreignTIDCountryCd` | Missing, invalid, or set to `"US"` for a foreign TID. | Set `"tidType": "FOREIGN"`, `"foreignTIDType": "PASSPORT"`, and set `"foreignTIDCountryCd": "US"`. |
| **24905** | Missing or invalid `tidValue` | Hashed value is missing or not a valid 64-byte hex string. | Set `"tidValue": "abc123"` (too short, must be exactly 64 characters of hex). |
| **24906** | Invalid Input Identifier used for `SSN/ITIN` | The hashed value corresponds to an invalid U.S. SSN range (e.g. starts with `000`). | Hash `"000-12-3456"` and submit it with `"tidType": "SSN/ITIN"`. |
| **24907** | Invalid Input Identifier used for `EIN` | The hashed value corresponds to an invalid U.S. EIN range. | Hash `"00-1234567"` (invalid range format) and submit it with `"tidType": "EIN"`. |
| **24908** | Missing or invalid `replacedByTIDType` | Missing or invalid type when `replacedByTID` is populated. | Submit `replacedByTID` but omit the `replacedByTIDType` field. |
| **24909** | Missing or invalid `replacingForeignTIDType` | Missing when `replacedByTIDType` is `FOREIGN`. | Set `"replacedByTIDType": "FOREIGN"` but omit `replacingForeignTIDType`. |
| **24910** | Missing or invalid `replacingForeignTIDCountryCd` | Missing, invalid, or set to `"US"` for a foreign replaced TID. | Set `"replacedByTIDType": "FOREIGN"`, `"replacingForeignTIDType": "PASSPORT"`, and set `"replacingForeignTIDCountryCd": "US"`. |
| **24911** | Missing or invalid `replacedByTID` | Replaced TID is not a valid 64-byte hex string or is missing when a type is declared. | Set `replacedByTIDType` but omit `replacedByTID`. |
| **24912** | Invalid Input Identifier for replaced `SSN/ITIN` | The replaced TID hash corresponds to an invalid U.S. SSN range. | Hash `"666-00-0000"` and submit it as the `replacedByTID` with `"replacedByTIDType": "SSN/ITIN"`. |
| **24913** | Invalid Input Identifier for replaced `EIN` | The replaced TID hash corresponds to an invalid U.S. EIN range. | Hash `"00-0000000"` and submit it as the `replacedByTID` with `"replacedByTIDType": "EIN"`. |
| **24914** | `customerRecordID` not present in paired REF File | The TIDS record refers to a customer record ID that does not exist in REF. | Define `"customerRecordID": 505` in TIDS but do not include record `505` in the REF lists. |
| **24915** | Duplicated `customerRecordID` inside TIDS | The customer record ID appears more than once in the TIDS file. | Include two objects inside `tidRecordList` with the same `customerRecordID`. |
| **24916** | Data type violation - TID | A field value inside a TIDS record object violates its JSON data type. | Provide a number instead of a string for `"tidValue"`. |
| **24917** | Unknown Field Name inside TIDS | A TIDS record object contains a field not known to the schema. | Add `"comment": "test case"` inside a TIDS record object in `tidRecordList`. |
