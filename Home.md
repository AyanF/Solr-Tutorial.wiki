Welcome to the Solr-Tutorial wiki!

Below are definitions for some commonly used terms-

1. Core- 
A Solr Core is a running instance of a Lucene index that contains all the Solr configuration files required to use it. We need to create a Solr Core to perform operations like indexing and analyzing.A Solr application may contain one or multiple cores. If necessary, two cores in a Solr application can communicate with each other.

2. Schema.xml
Declares type of field and other parameters determining if a field has to be indexed, stored etc.

3. Field Attributes:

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

4. Fields in custom JSON data   -

  i) author - Used for searching using author name, grouping and faceting.

  ii) date  - Search based on date and apply filters.

  iii) genre - Search, group, facet and filter using genres.
 
  iv) inStock - Filter out of stock books. 

  v) currency - Filter for maximum budget and price range. 

  vi) summary - Not indexed for searching, can be displayed using fields when searching using another parameter such as title. 

  vii) title -  Indexed for searching.

  viii) quantity - Not indexed or stored, this data is not present in Solr, only in JSON  docs for purpose of record.

  ix) type - Indexed and stored for filtering out books based on type (paperback/hardcover etc). 


Faceting - 

Faceting is the arrangement of search results into categories based on indexed terms.
Searchers are presented with the indexed terms, along with numerical counts of how many matching documents were found were each term. Faceting makes it easy for users to explore search results, narrowing in on exactly the results they are looking for.
The faceted search is in fact based on browsing documents applying multiple filters to progressively reach the documents you're really interested in.

  Types of Facets
   There are 4 different types of bucketing facets, which behave in two different ways:

   "terms" and "range" facets produce multiple buckets and assign each document in the domain into one (or more) of these buckets
   "query" and "heatmap" facets always produce a single bucket which all documents in the domain belong to

Query Facet:
The query facet produces a single bucket of documents that match the domain as well as the specified query.

Term Facet :
A terms facet buckets the domain based on the unique values in a field.

Range Facet :
The range facet produces multiple buckets over a date or numeric field.


Grouping -
it allows to group search results by specified field. For example, if you group by the author field, then all documents with the same value in the author field fall into a single group. You will have a kind of tree as output.

Sorting - 
The sort parameter arranges search results in either ascending (asc) or descending (desc) order. The parameter can be used with either numerical or alphabetical content. The directions can be entered in either all lowercase or all uppercase letters (i.e., both asc and ASC are accepted). 


Note - 

use [ ] for inclusive ranges
use { } for exclusive ranges
you can mix them like [ } for inclusive - exclusive and vice versa { ]
  


