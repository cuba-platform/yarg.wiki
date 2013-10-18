# Introduction to **Yarg**
This library has been developed to simplify reports generation. Basically it allows to create a template in most common formats (doc, docs, xls, xlsx, html, ftl) and fill it with data loaded by sql, groovy or smth else.

**Yarg** introduces common report structure, describing how to load data, how to structurize it, how to convert it and how to show it to user. Details will be described in **Data structure** item.

**Yarg** separate report generation process into several steps - data loading, data conversion, templates filling. On each step you can select certain sort of actions to do. So each of this steps introduces a concept in the library: data loading introduces ReportDataLoader abstraction, data conversion introduces ReportFieldsConverter abstraction, templates filling introduces ReportFormatter abstraction. All of them will be described in **Data loaders** and **Formatters** items.

# Data structure
Report is an object constructed from several parts.
* ReportParameters are basically user defined parameters for data loading and report generation.
* ReportBands are tree organized (parent - children) entities which describe how to load data to fill some template region.
* ReportQueries are included to bands and describe certain query (sql, groovy, etc)
* ReportTemplates are documents (doc,docx,xls,xlsx,html) with special markup. 
* ReportFieldFormats convert loaded data into apropriate format (date format, decimal format, etc).

**TODO add picture** 

# Data loaders
Data loaders load data which will be inserted into template. There are several types of loaders provided by **Yarg** by default.

## SqlDataLoader
This data loader load data from SQL-compatible databases. Below you can see an example of query.

```
select u.user_name as name, u.user_login as login, u.user_email as email
from users u 
where u.create_date < ${param1}
```

This query select user's name, login and email for users which have been created before param1 date.

## GroovyDataLoader

# Formatters
Report formatters: DocFormatter, DocxFormatter, HtmlFormatter, XLSFormatter, XlsxFormatter