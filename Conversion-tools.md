## dtd2xsd

The tool can be found on Github on https://github.com/fordsfords/dtd2xsd and on [W3 website](https://www.w3.org/2000/04/schema_hack/).
Usage :
```
perl dtd2xsd.pl [-alias] [-prefix p] [-ns n] [file]
  -alias
    enables special aliases (default off)
  -prefix t
    specify namespace prefix
  -ns http://www.w3.org/namespace/
    specify namespace URI
  -simpletype pattern base
    treat parameter entities whose name match this pattern
    as simple datatypes derived from this base type
  -attrgroup pattern
    treat parameter entities whose name match this pattern
    as attribute groups
  -modelgroup pattern
    treat parameter entities whose name match this pattern
    as model groups
```
For conversion details, see https://www.w3.org/2000/04/schema_hack/

## xsd2json

