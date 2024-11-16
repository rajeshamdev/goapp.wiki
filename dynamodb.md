**Overview**

DynamoDB is a fully managed NoSQL database developed by Amazon Web Services (AWS). It stores information based on key-value pairs where each column is the key and a row is its value. It is possible to store a JSON document with DynamoDB.

This simple but powerful database consists of only one table, in which it’s possible to store thousands even millions of records with many columns. It’s worth mentioning that columns across records can be different. As AWS is serverless, it guarantees scalability and tolerates any load a company can have. The companies don’t have to worry about adding or removing capacity.

**Structure of storage**

DynamoDB is a powerful database that stores information without creating relationships among entities. Basically, it only involves a table where information is stored. Every table has the following minimum number of components:

1. **Items**: These are the records that are stored.
1. **Attributes**: They represent the columns that each record has.
1. **Partition key**: These act as the identifier of a record and have to be unique across all tables.
1. **Sort key**: This key is optional and, as its name suggests, allows us to sort the information stored in our table.
