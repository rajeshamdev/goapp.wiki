**Overview**

DynamoDB is a fully managed NoSQL database developed by Amazon Web Services (AWS). It stores information based on key-value pairs where each column is the key and a row is its value. It is possible to store a JSON document with DynamoDB.

This simple but powerful database consists of only one table, in which it’s possible to store thousands even millions of records with many columns. It’s worth mentioning that columns across records can be different. As AWS is serverless, it guarantees scalability and tolerates any load a company can have. The companies don’t have to worry about adding or removing capacity.

**Structure of storage**

DynamoDB is a powerful database that stores information without creating relationships among entities. Basically, it only involves a table where information is stored. Every table has the following minimum number of components:

1. **Items**: These are the records that are stored.
1. **Attributes**: They represent the columns that each record has.
1. **Partition key**: These act as the identifier of a record and have to be unique across all tables.
1. **Sort key**: This key is optional and, as its name suggests, allows us to sort the information stored in our table. Sort keys organize repeated primary keys


**Supported data types in DynamoDB**

DynamoDB has some built-in data types that can be used when storing information. Those types are divided into three big groups that have their own subtypes. The three big groups of data types are:

1. **Document types**: These types of fields can store JSON documents. It’s important to consider that these fields can store documents up to 400 KB.

1. **Scalar types**: These types of fields only store one value. For example, a string, a number and so on.

1. **Set type**: This type of field is a set of scalar types. Their type can be string, number, or binary. The size of a set can be up to 400 KB.


**Local Secondary Index (LSI)**


**Gocal Secondary Index (GSI)**


