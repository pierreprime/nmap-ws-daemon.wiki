## xml2json

This is a python CLI tool available on Github at https://github.com/hay/xml2json
* It is deprecated, see to replace it by successor or fork
* Use :
```
$ chmod +x xml2json
```
Bidirectionnal conversion :
```
$ xml2json -t xml2json -o file.json file.xml
or
$ xml2json -t json2xml -o file.xml file.json
```
Without -o flag it will write to stdout. Installation via pip :
```
pip install https://github.com/hay/xml2json/zipball/master
```

## XML <=> JSON equivalence

```
XML                              JSON
<e/>                             "e": null
<e>text</e>                      "e": "text"
<e name="value" />               "e": { "@name": "value" }
<e name="value">text</e>         "e": { "@name": "value", "#text": "text" }
<e> <a>text</a ><b>text</b> </e> "e": { "a": "text", "b": "text" }
<e> <a>text</a> <a>text</a> </e> "e": { "a": ["text", "text"] }
<e> text <a>text</a> </e>        "e": { "#text": "text", "a": "text" }
```
See also https://www.xml.com/pub/a/2006/05/31/converting-between-xml-and-json.html