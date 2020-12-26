# Introduction

## File encryption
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

## Text encoding

```python
#https://jrgnsn.net/2018/05/16/Base64-Encoding-in-Python-3.html
import base64
encoded_data = base64.b64encode(bytes('EncodedText', 'utf-8')).decode('ascii')

print("Encoded text with base 64 is")
print(encoded_data)

encoded_data = 'V29mbWViW3NsdWFuMw=='

decoded_data = base64.b64decode(encoded_data)

print(decoded_data)
```