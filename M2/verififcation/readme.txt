# ✅ Milestone 2 Verification

## 📌 Objective
The purpose of this verification step is to prove that the recovered passwords are correct, that the PDF files can be viewed, and that the encryption can be successfully stripped to recover the contents.

## 🔑 Recovered Passwords
The following passwords were recovered during the cracking phase:
*   `patient_report_1.pdf` : **`123456`**
*   `patient_report_2.pdf` : **`password`**
*   `patient_report_3.pdf` : **`!@#$%^&`**

## 🖥️ Verification Process
1.  **Manual Verification:** The original encrypted PDF files were opened in a standard PDF viewer. When prompted, the recovered passwords were entered manually. All three files opened successfully, proving the passwords were correct.
2.  **Decryption:** To recover the contents for further analysis, the `qpdf` tool was used to permanently remove the encryption from the files using the recovered passwords.
3.  **Final Check:** The newly generated decrypted files (`decrypted_1.pdf`, `decrypted_2.pdf`, `decrypted_3.pdf`) were opened and verified to open instantly without any password prompt.



**Conclusion:** The encryption on all three files was successfully bypassed. The passwords were manually verified, and the files were decrypted using `qpdf`, fulfilling the M2 deliverable (Recovered contents of all 3 files).