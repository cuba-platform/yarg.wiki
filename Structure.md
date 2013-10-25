Let's consider following class diagram which describe well the structure of any **Yarg** report.

![uml](/Haulmont/yarg/wiki/pictures/structure/uml.png)

### Report
1. Report contains link to root band. Bands are organized in tree structure, so each band can contain set of other bands, and also link to parent band.
2. Report contains list of templates. Template can be a file of necessary format (xlsx, docx, etc...) or it can be custom, which means that you have to write rendering class or script.
3. Report contains list of field formats, which describe custom formats for certain fields.
4. Report contains list of parameters. These are parameters used for data loading and document rendering.

### Band

1. Band contains link to parent band (Root band doesn't have parent).
2. Band contains list of children bands.
3. Band contains list of queries which describe how to load data for certain band.
4. Band has name

### Query

1. Query has name (String)
2. Query has script (String)
3. Query has a loader type (sql, groovy, etc...) (String)

### Template
1. Template has code (String)
2. Template has document name (String)
