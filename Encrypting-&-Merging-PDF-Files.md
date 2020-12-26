# Introduction

## File encryption
This is a really useful way to encrypt files. Assuming you have a pdf called test.pdf this program will encrypt it with the password 12345

```python

#https://stackoverflow.com/questions/43475295/encrypt-pdfs-in-python
import PyPDF2
pdfFile = open('test.pdf', 'rb')
# Create reader and writer object
pdfReader = PyPDF2.PdfFileReader(pdfFile)
pdfWriter = PyPDF2.PdfFileWriter()
# Add all pages to writer (accepted answer results into blank pages)
for pageNum in range(pdfReader.numPages):
    pdfWriter.addPage(pdfReader.getPage(pageNum))
# Encrypt with your password
pdfWriter.encrypt('12345')
# Write it to an output file. (you can delete unencrypted version now)
resultPdf = open('test_enc.pdf', 'wb')
print('test1')
pdfWriter.write(resultPdf)
print('test2')
resultPdf.close()
print('test3')
```

## Merge pdf's

```python
from PyPDF2 import PdfFileMerger

pdfs = ['PG1.pdf', 'PG2.pdf', 'PG3.pdf', 'PG4.pdf','PG6.pdf','PG7.pdf','PG8.pdf']

merger = PdfFileMerger()

for pdf in pdfs:
    merger.append(pdf)

merger.write("result.pdf")
merger.close()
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