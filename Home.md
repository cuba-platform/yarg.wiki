# Introduction
This library has been developed to simplify reports generation. 

**Yarg** introduces common report structure, describing how to load data, how to structurize it, how to convert it and how to show it to user. Details will be described in **Data structure** item.

**Yarg** separate generation process into abstract steps - data loading, data conversion, templates filling. On each step you can select certain sort of actions to do. So each of this steps introduces a concept in the library: data loading introduces ReportDataLoader abstraction, data conversion introduces ReportFieldsConverter abstraction, templates filling introduces ReportFormatter abstraction. All of them will be described in **Data loaders** and **Formatters** items.

# Data structure

# Data loaders
Data loaders: SqlDataLoader, GroovyDataLoader

# Formatters
Report formatters: DocFormatter, DocxFormatter, HtmlFormatter, XLSFormatter, XlsxFormatter