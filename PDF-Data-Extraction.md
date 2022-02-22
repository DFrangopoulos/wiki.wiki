# Introduction
PDFs are a collection of objects of different types that usually cross reference each other as outlined in the spec (https://www.adobe.com/content/dam/acom/en/devnet/pdf/pdf_reference_archive/pdf_reference_1-7.pdf). In this mini-turorial we will focus on 2 areas: 
- Decompressing /FlateDecode stream objects 
- Using /ToUnicode Cmaps to convert character codes back to unicode.

## /FlateDecode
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

### Stream Extraction
The stream data starts after the stream keyword and ends before the endstream keyword. It is important to note that between the stream keyword and the actual stream data exist 2 bytes 0x0D 0x0A ( carriage return + new line) which are not part of the data. With ghex it is easy to find the byte offset (actual start of the data stream) and the length of the data stream is given in bytes by the preceeding declaration "Length 298". We can use the dd command to isolate the stream as such ``` dd if=in.pdf of=out.zz bs=1 skip=<offset> count=298```.
Then we can decompress the data using pigz as such ```pigz -d -z out.zz``` this will remove ```out.zz``` and replace it with decompressed version ```out```.

## /ToUnicode

Let's assume that this /FlateDecode object contains the text data you want to extract:
```
<</Type/XObject/Subtype/Form/Resources<</ExtGState<</GS8 8 0 R>>/Font<</F2 10 0 R/F3 12 0 R/F4 17 0 R/F5 22 0 R/F6 24 0 R/F7 29 0 R/F8 31 0 R/F9 33 0 R/F10 35 0 R/F1 5 0 R/F11 40 0 R>>>>/BBox[ 0 0 1483.31 1195.94] /Matrix[ 0.04854 0 0 0.060204 0 0] /Filter/FlateDecode/Length 36268>>
stream
```
After further inspection the text data is using font definition /F11, we can see that /F11 is defined in object 40 0, which is defined as follows.
```
40 0 obj
<</Type/Font/Subtype/Type0/BaseFont/BCDIEE+Calibri/Encoding/Identity-H/DescendantFonts 41 0 R/ToUnicode 67 0 R>>
endobj
```
We can also see that there is a reference to a /ToUnicode object which contains mappings for translating the PDF's character codes to Unicode. Object 67 0 once decompressed, should contains a section similar to the following, which can be used to translate the character codes (see Adobe spec pages 472-476):
```
2 beginbfrange
<0003> <0004> [<0020> <0041>]
<0011> <0012> <0042>
endbfrange
8 beginbfchar
<0018> <0044>
<001C> <0045>
<002C> <0048>
<003E> <004C>
<0044> <004D>
<004B> <004F>
<0064> <0054>
<0230> <0391>
endbfchar
8 beginbfrange
<0232> <0235> <0392>
<0237> <0238> <0396>
<023A> <023B> <0398>
<023D> <023D> [<03AA>]
<023E> <0243> <039A>
<0245> <0246> <03A0>
<0247> <0249> <03A3>
<024C> <024D> <03A6>
endbfrange
3 beginbfchar
<024F> <03A9>
<036C> <002F>
<0372> <002D>
endbfchar
``` 
Using sed it is easy to replace the character codes with their unicode equivalent:
```
sed -r \
-e 's/(<[0-9A-Z]+>)[^<]+/\1/g' \
-e 's/<0003>/\\u0020/g' \
-e 's/<0004>/\\u0041/g' \
-e 's/<0011>/\\u0042/g' \
-e 's/<0012>/\\u0043/g' \
-e 's/<0018>/\\u0044/g' \
-e 's/<001C>/\\u0045/g' \
-e 's/<002C>/\\u0048/g' \
-e 's/<003E>/\\u004C/g' \
-e 's/<0044>/\\u004D/g' \
-e 's/<004B>/\\u004F/g' \
-e 's/<0064>/\\u0054/g' \
-e 's/<0230>/\\u0391/g' \
-e 's/<0232>/\\u0392/g' \
-e 's/<0233>/\\u0393/g' \
-e 's/<0234>/\\u0394/g' \
-e 's/<0235>/\\u0395/g' \
-e 's/<0237>/\\u0396/g' \
-e 's/<0238>/\\u0397/g' \
-e 's/<023A>/\\u0398/g' \
-e 's/<023B>/\\u0399/g' \
-e 's/<023D>/\\u03AA/g' \
-e 's/<023E>/\\u039A/g' \
-e 's/<023F>/\\u039B/g' \
-e 's/<0240>/\\u039C/g' \
-e 's/<0241>/\\u039D/g' \
-e 's/<0242>/\\u039E/g' \
-e 's/<0243>/\\u039F/g' \
-e 's/<0245>/\\u03A0/g' \
-e 's/<0246>/\\u03A1/g' \
-e 's/<0247>/\\u03A3/g' \
-e 's/<0248>/\\u03A4/g' \
-e 's/<0249>/\\u03A5/g' \
-e 's/<024C>/\\u03A6/g' \
-e 's/<024D>/\\u03A7/g' \
-e 's/<024F>/\\u03A9/g' \
-e 's/<036C>/\\u002F/g' \
-e 's/<0372>/\\u002D/g' \
```
Then the resulting output can be echoed with the -e option to convert the unicode codes to symbols:
```echo -e "$(cat decoded.txt)"```