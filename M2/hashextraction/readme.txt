# PDF Password Hash Extraction

## 1. Objective

To extract password hashes from three password-protected PDF documents using PDF2John in Kali Linux. The extracted hashes will be used in subsequent password recovery attempts.

## 2. Target Files

The following PDF documents were analysed:

- patient_report_1.pdf
- patient_report_2.pdf
- patient_report_3.pdf

## 3. Tool Used

**PDF2John:** A utility included with John the Ripper that extracts password hashes from PDF documents into a format suitable for password recovery.

## 4. Commands Used

The following commands were executed to extract the password hashes:

**Patient Report 1**

```bash
perl /usr/share/john/pdf2john.pl ~/pdfs/patient_report_1.pdf
```

**Patient Report 2**

```bash
perl /usr/share/john/pdf2john.pl ~/pdfs/patient_report_2.pdf
```

**Patient Report 3**

```bash
perl /usr/share/john/pdf2john.pl ~/pdfs/patient_report_3.pdf
```

## 5. Hash Storage

The extracted hashes were saved in `hashes.txt`.

Each hash corresponds to its respective PDF document, with one hash stored per line.

The following commands were used to save the hashes:

```bash
perl /usr/share/john/pdf2john.pl ~/pdfs/patient_report_1.pdf > hashes.txt

perl /usr/share/john/pdf2john.pl ~/pdfs/patient_report_2.pdf >> hashes.txt

perl /usr/share/john/pdf2john.pl ~/pdfs/patient_report_3.pdf >> hashes.txt
```

## 6. Results

- Patient Report 1: Hash extracted successfully.
- Patient Report 2: Hash extracted successfully.
- Patient Report 3: Hash extracted successfully.

All three extracted hashes were stored in `hashes.txt` for subsequent password recovery attempts.

## 7. Conclusion

The password hashes for all three PDF documents were successfully extracted using PDF2John.

The extraction process established the necessary input for the next stage, which involves attempting password recovery using suitable tools and wordlists.