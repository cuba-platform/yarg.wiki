Let's consider following class diagram which describe well the structure of any **Yarg** report.

![uml](/Haulmont/yarg/wiki/pictures/structure/uml.png)

### Report
1. Report contains link to root band. Bands are organized in tree structure, so each band can contain set of other bands, and also link to parent band.
2. Report contains list of templates. Template can be a file of necessary format (xlsx, docx, etc...) or it can be custom, which means that you have to write rendering class or script.
3. Report contains list of field formats, which describe custom formats for certain fields.
4. Report contains list of parameters. These are parameters used for data loading and document rendering.

### Band

1. Band has name (String). Name should only contain letters, numbers or "_" symbol.
2. Band contains list of children bands.
3. Band contains list of queries which describe how to load data for certain band.
4. Band may contain link to parent band (Root band doesn't have parent).

### Query

1. Query has name (String).
2. Query has script (String). Script is contains sql or groovy or smth else.
3. Query has a loader type (sql, groovy, etc...) (String). `com.haulmont.yarg.loaders.factory.ReportLoaderFactory` defines supported loaders.

### Template
1. Template has code (String). Code is used to create report using certain template.
2. Template has document name (String).
3. Template has document content which is basically binary template file data.
4. Template has output type (String). `com.haulmont.yarg.formatters.factory.ReportFormatterFactory` defines supported formats.
5. Tempalte has output name pattern (String). It should be used if your report output name should depend on band data.
6. Template can be custom. If it's custom - customReport class should be returned by getCustomReport(). This class should implement `com.haulmont.yarg.formatters.CustomReport`.

### Field format
1. Format has name (String). The name should consist of band name and output field name, which needs to be formatted. **BandName.fieldName**
2. Format has format description (String). It might be a standard java format strings (as `##,##` or `dd-MM-yyyy`)

###Parameter
1. Parameter has name. Name should only contain letters, numbers or "_" symbol.
2. Parameter has alias. Alias can be used in all formatters and loaders.
3. Parameter can be declared required.
4. Parameter declares java class. The parameter value must be the instance of this class.