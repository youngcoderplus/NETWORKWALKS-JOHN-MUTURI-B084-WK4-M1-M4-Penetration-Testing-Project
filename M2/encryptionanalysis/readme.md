# Milestone 2: PDF Encryption Analysis

## 1. Introduction

As part of Milestone 2 of the Networkwalks Cybersecurity Program, I was tasked with analysing and recovering the passwords of three retrieved PDF files in an authorised cybersecurity testing environment.

The objective of this stage was to identify the files, examine their encryption characteristics, and gather the necessary information to determine appropriate password recovery techniques.

## 2. Target Files

The analysis involved the following three PDF documents:

- `patient_report_1.pdf`
- `patient_report_2.pdf`
- `patient_report_3.pdf`

All three files were located in the `~/pdfs` directory on Kali Linux.

## 3. File Identification and Initial Inspection

The first step involved examining the file sizes and identifying the document formats.

**Commands used:**

```bash
ls -lh *.pdf
file *.pdf
```

**Findings:**

- All three files were identified as PDF documents.
- Each document was one page long.
- All files used PDF version 1.4.
- The file sizes ranged from approximately 3.6 KB to 3.7 KB.

This initial inspection confirmed that the retrieved files were valid PDF documents and established their basic characteristics before encryption analysis.

## 4. Encryption Analysis Using QPDF

QPDF was selected to examine the encryption properties of the three PDF documents.

The following commands were executed:

```bash
qpdf --show-encryption patient_report_1.pdf
qpdf --show-encryption patient_report_2.pdf
qpdf --show-encryption patient_report_3.pdf
```

**Findings:**

All three documents returned similar encryption information:

- Encryption revision (R): 3
- Permissions value (P): -4
- Password authentication: Unsuccessful without the correct password.

The output also indicated that the documents had permissions allowing printing, extraction and modification, although these permissions do not mean that password authentication was successful.

The encryption revision provided an initial indication of the security configuration, but the specific encryption algorithm had not yet been established.

## 5. Conclusion

The initial analysis confirmed that all three retrieved documents were password-protected and shared the same reported encryption revision and permissions value.

This information provides a foundation for the next stage of the assessment, which involves extracting password hashes and selecting suitable password recovery techniques.

The analysis will continue with each PDF treated independently rather than assuming that one recovery method will work for all three files.

## Tools Used

- Kali Linux
- QPDF
- Linux terminal utilities (`ls` and `file`)

## Evidence

Screenshots documenting the initial file inspection and QPDF encryption analysis are included in this project folder.

**Status:** Initial PDF encryption analysis completed. Password recovery pending.