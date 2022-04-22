Welcome to the Solr-Tutorial wiki!

Below are definitions for some commonly used terms-

1. Core- 
A Solr Core is a running instance of a Lucene index that contains all the Solr configuration files required to use it. We need to create a Solr Core to perform operations like indexing and analyzing.A Solr application may contain one or multiple cores. If necessary, two cores in a Solr application can communicate with each other.

2. Schema.xml
Declares type of field and other parameters determining if a field has to be indexed, stored etc.

3.Field Attributes

  Indexed - indexed=true enable us to perform search, sort and faceting operations.

  Stored - stored = true means you can retrieve the field when you search. 

  docValues - Build a forward index in a column stride fashion.

 row-oriented (stored fields)
{
'doc1': {'A':1, 'B':2, 'C':3},
'doc2': {'A':2, 'B':3, 'C':4},
'doc3': {'A':4, 'B':3, 'C':2}
}

column-oriented (docValues)

{
'A': {'doc1':1, 'doc2':2, 'doc3':4},
'B': {'doc1':2, 'doc2':3, 'doc3':3},
'C': {'doc1':3, 'doc2':4, 'doc3':2}
}

  multiValued - Store comma separated multiple values.

  


