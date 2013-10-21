Basically, data loaders are objects of class implementing interface com.haulmont.yarg.loaders.ReportDataLoader. 

You can implement any logic in your own data loaders. To register custom data loader you should register it using `com.haulmont.yarg.loaders.factory.DefaultLoaderFactory#registerDataLoader` instance, or implement your own implementation of `com.haulmont.yarg.loaders.factory.ReportLoaderFactory`.

**Yarg** provides 2 types of loaders by default : groovy loader and sql loader.

### Sql data loader 
The default implementation is `com.haulmont.yarg.loaders.impl.SqlDataLoader`.

