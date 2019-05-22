### SQL vs. NoSQL  

Collection vs table. Documents vs rows. Documents structured more like json.  
Big Difference: no schema. You can have documents with completely different sets of entries.  
Upside, super flexible. 
Not inherently relational. All the data in one place (or repeated in multiple places as needed).  
Downside, duplicate data.    
Scaling has a ceiling with SQL.  
UnSQL syntax varies from database to database.  
NoSQL is better for hierarchical and big data.  
Different systems for different use-cases. (Do you update data a lot? Do you read the data a lot? How connected is the data? Where and how is the data being used?)  
"What answers do I have?" vs. "What questions do I have?"  
  
### Data Modeling   
  
**Conceptual Techniques**   
Denormalization - same data in multiple places.  
Aggregates - Soft schemas, nesting  
Application side joins - joining handled application side not query side.  
  
**General Modeling Techniques**  
Atomic Aggregates  
Enumerable Keys  
Dimensionality Reduction  
Index Table  
Composite Key Index  
Aggregation with Composite Keys  
Inverted Search – Direct Aggregation  
  
**Hierarchy Modeling Techniques**  
Tree Aggregation  
Adjacency Lists  
Materialized Paths  
Nested Sets  
Nested Documents Flattening: Numbered Field Names  
Nested Documents Flattening: Proximity Queries  
Batch Graph Processing     
