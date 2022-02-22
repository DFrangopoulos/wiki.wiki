# Introduction
Overall PDFs are a collection of objects of different types that usually cross reference each other as outlined in the spec (https://www.adobe.com/content/dam/acom/en/devnet/pdf/pdf_reference_archive/pdf_reference_1-7.pdf). In this mini-article we will focus on 2 areas: 
- Decompressing "FlateDecode" stream objects 
- Using Cmaps to convert character codes back to unicode.

## FlateDecode
A simple example of a FlateDecode compressed object can be seen below:
```
4 0 obj
<</Filter/FlateDecode/Length 298>>
stream
--> Stream Data
endstream
endobj
```
The stream data in this case is compressed with zlib, therefore in order access the raw data using simple tools we need to perform as couple of steps:
- Extract the data using dd and optionally ghex
- Decompress the data using pigz

### Data Extraction
The stream data starts after the stream keyword and ends before the endstream keyword. It is important to note that between the stream keyword and the actual stream data exist 2 bytes 0x0D 0x0A ( carriage return + new line) which are not part of the data. With ghex it is easy to find the byte offset (actual start of the data stream) and the length of the data stream is given in bytes by the preceeding declaration "Length 298". We can use the dd command to isolate the stream as such ``` dd if=in.pdf of=out.zz bs=1 skip=<offset> count=298```.
Then we can decompress the data using pigz as such ```pigz -d -z out.zz``` this will remove ```out.zz``` and replace it with decompressed version ```out```.

## Cmaps
Todo


 