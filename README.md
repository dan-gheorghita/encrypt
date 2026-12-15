# encrypt.py

This script uses the `pypdf` library to take an existing PDF, copy its contents, apply password-based encryption, and save the result as a new encrypted file. Specifically:

1. **Loads** `meetingminutes.pdf` using `PdfReader`.
2. **Creates a copy** of the document via `PdfWriter(clone_from=reader)`, preserving all pages and metadata.
3. **Encrypts** the copied PDF with the password `"my-secret-password"` using `writer.encrypt()`.
4. **Writes** the encrypted output to `encrypted-pdf.pdf`.

The resulting `encrypted-pdf.pdf` cannot be opened or modified without providing the specified password.