When band data is loaded and structurized, we need to describe how to create resulting document. **Yarg** introduces and abstraction named `com.haulmont.yarg.formatters.ReportFormatter`, which is a simple description of class that can create some binary document. You can implement any logic in your own formatters. Also you can extend com.haulmont.yarg.formatters.impl.AbstractFormatter class, which contains many usable features for formatters. 

By default, **Yarg** provide several types of formatters.

# Xlsx formatter
This formatter can process xlsx template files. 


# Docx formatter

# Xls formatter

# Doc formatter

## Note
**DocFormatter uses OpenOffice API to create reports. If you need to deal with doc or odt templates - you have to install OpenOffice or LibreOffice and set connection url in Yarg properties. Will be described better below.**

# Html formatter