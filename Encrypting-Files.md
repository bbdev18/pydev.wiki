# Introduction

This is a really useful way to encrypt files. Assuming you have a pdf called test.pdf this program will encrypt it with the password 12345

```python

from PyPDF2 import PdfFileReader, PdfFileWriter
with open("test.pdf", "rb") as in_file:
    input_pdf = PdfFileReader(in_file)

output_pdf = PdfFileWriter()
output_pdf.appendPagesFromReader(input_pdf)
output_pdf.encrypt("12345")

with open("output.pdf", "wb") as out_file:
        output_pdf.write(out_file)
```