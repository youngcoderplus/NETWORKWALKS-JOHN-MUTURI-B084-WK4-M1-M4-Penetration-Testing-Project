# 🛡️ Milestone 3: Data Extraction & Critical Server Exposure

## 1. Introduction

As part of Milestone 3 of the NetworkWalks Cybersecurity Program, the assessment focused on analysing the decrypted PDF documents obtained during Milestone 2 and investigating further information exposures on the target server.

The main objectives were to:

- Examine PDF metadata for hidden information and clues.
- Investigate the server location identified through metadata.
- Identify and download an exposed database backup.
- Extract the employee salary and shareholder information requested in the assessment.
- Document the security risks associated with the exposure.

All activities were conducted within the authorised cybersecurity testing environment.

## 2. Part One: Metadata Analysis and Clue Discovery

### 2.1 Objective

The first stage involved examining the metadata of the three decrypted PDF documents to identify information that was not visible in their ordinary content.

### 2.2 Tool Used

**ExifTool:** A command-line utility used to inspect metadata embedded in files, including author information, comments, document properties, and other file attributes.

### 2.3 Findings

During the examination of the third patient report, `decrypted_3.pdf`, a developer comment was discovered in the document metadata.

The metadata revealed:

| Metadata field | Finding |
|---|---|
| Author | `j.malik` |
| Comments | `DB backup moved to /old before site migration, do not delete` |

This comment provided an important clue indicating that a database backup had previously been moved into an `/old/` directory on the web server.

The discovery guided the next stage of the investigation.

**Evidence:**

![PDF metadata analysis using ExifTool](screenshots/exiftool.png)

*Figure 1: ExifTool output showing the metadata and developer comment discovered in the third decrypted PDF.*

## 3. Part Two: Discovering the Server Exposure

### 3.1 Investigation of the `/old/` Directory

Using the information obtained from the PDF metadata, the `/old/` directory was investigated through the web browser.

The directory was accessible, and directory listing was enabled. This allowed files stored in the directory to be viewed.

### 3.2 Exposed Database Backup

The investigation identified the following database backup:

`mediroza_db_backup_2019.sql`

The file contained an SQL database dump that was accessible through the web server.

This demonstrated an Information Disclosure vulnerability caused by the exposure of a sensitive database backup in a publicly accessible directory.

## 4. Part Three: Downloading and Preparing the Database

### 4.1 Objective

The next stage involved obtaining a local copy of the exposed database backup for examination in the Kali Linux testing environment.

### 4.2 Download Process

The database backup was downloaded using `curl`.

After downloading, the SQL file was examined using command-line text-processing utilities.

Because the database dump contained a large amount of information, `grep` was used to locate and extract the relevant database tables.

### 4.3 Findings

The database dump contained records associated with the `mediroza_hr` database.

The investigation focused on two tables:

- `staff` — containing hospital employee information, including salary records.
- `shareholders` — containing information about the hospital's ownership structure.

**Evidence:**

![Database backup download](screenshots/dbbackupdownload.png)

*Figure 2: Evidence of the exposed database backup being downloaded for analysis.*

## 5. Part Four: Data Extraction

### 5.1 Task One: Hospital Employee Salaries

The `staff` table was examined to identify employee salary information.

The extracted records contained information relating to 30 hospital employees.

The available fields included:

- Employee names.
- Email addresses.
- Phone numbers.
- National identification numbers.
- Job titles and departments.
- Monthly salaries.
- Employment details.

The extracted information demonstrated that the exposed database contained both employee Personally Identifiable Information (PII) and confidential financial records.

**Evidence:**

![Staff salary extraction](screenshots/staffsalaries.png)

*Figure 3: Evidence showing the extracted hospital staff and salary records. Sensitive personal information should be redacted before public sharing.*

### 5.2 Task Two: Hospital Shareholder Details

The `shareholders` table was also examined to identify the hospital's ownership information.

The extracted records revealed details about the hospital's shareholder structure, including:

- Shareholder names.
- Shareholding percentages.
- Number of shares held.
- Ownership distribution.

This demonstrated that the exposed backup contained confidential corporate and financial information.

**Evidence:**

![Shareholder information extraction](screenshots/shareholders.png)

*Figure 4: Evidence showing the extracted shareholder information. Personal and confidential ownership details should be protected when publishing evidence.*

## 6. Risk Assessment

<badge color="danger">Critical Risk</badge>

The publicly accessible database backup represents a critical information disclosure vulnerability.

The exposed database contained several categories of sensitive information:

1. **Personally Identifiable Information:** Employee contact information and national identification details.
2. **Financial Information:** Employee salary records and other confidential financial data.
3. **Corporate Information:** Shareholder records and ownership distribution.
4. **Internal Business Data:** Information stored in the hospital's human resources database.

An attacker accessing this information could potentially use it for identity theft, targeted phishing, social engineering, financial fraud, or corporate espionage.

The discovery also demonstrated how internal document metadata can unintentionally reveal information about server directories and stored files.

## 7. Remediation Recommendations

The following security improvements are recommended:

### 7.1 Remove Exposed Database Backups

The publicly accessible `/old/` directory and the exposed database backup should be removed from the web root.

Database backups should be stored in secure locations that cannot be accessed directly through a web browser.

### 7.2 Disable Directory Listing

Directory browsing should be disabled on the web server.

Appropriate configuration should be applied to prevent visitors from viewing the contents of server directories.

### 7.3 Protect Sensitive Database Files

Database backups should be protected through appropriate access controls, authentication, and secure storage.

They should never be placed in publicly accessible web directories.

### 7.4 Sanitize File Metadata

Organisations should inspect documents before publishing them.

Tools such as ExifTool can help identify and remove unnecessary metadata, including internal comments, author information, and server-related clues.

### 7.5 Apply Data Access Controls

Sensitive employee and shareholder records should only be accessible to authorised personnel.

Organisations should also implement appropriate monitoring and auditing of access to confidential databases.

## 8. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Kali Linux | Cybersecurity testing environment |
| ExifTool | PDF metadata examination |
| Web browser | Investigation of the exposed `/old/` directory |
| cURL | Downloading the exposed SQL backup |
| grep | Searching and extracting relevant SQL database records |
| SQL database dump | Source of the employee and shareholder records |

## 9. Overall Findings

The assessment established the following:

1. Metadata analysis of the third decrypted PDF revealed an internal developer comment.
2. The comment identified the `/old/` directory as a possible location of a database backup.
3. Investigation revealed that directory listing was enabled.
4. A database backup named `mediroza_db_backup_2019.sql` was accessible.
5. The database backup was downloaded for local analysis.
6. The `staff` table was examined, revealing records for 30 hospital employees, including salary information.
7. The `shareholders` table was examined, revealing shareholder and ownership information.
8. The investigation demonstrated a critical information disclosure vulnerability.

## 10. Evidence Directory

The following screenshots document the activities performed during Milestone 3.

| Evidence file | Description |
|---|---|
| `screenshots/exiftool.png` | PDF metadata examination and discovery of the developer comment |
| `screenshots/dbbackupdownload.png` | Download of the exposed database backup |
| `screenshots/staffsalaries.png` | Extraction of employee salary records |
| `screenshots/shareholders.png` | Extraction of shareholder information |

### Project Structure


## 11. Conclusion

Milestone 3 successfully demonstrated how information hidden in document metadata can lead to the discovery of additional server exposures.

The investigation began with the examination of decrypted PDF metadata, which revealed a developer comment pointing to the `/old/` directory. Further investigation identified an exposed SQL database backup that contained employee salary records and shareholder information.

This milestone demonstrated the security risks associated with publicly accessible database backups, exposed directory listings, and improperly sanitised document metadata.

**Milestone 3 Status: COMPLETED**