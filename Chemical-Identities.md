### Chemical Identities

This page gives a overview of the possibilities to use Chebi and Chembl in our semantic web approach.
Both databases are already represented in semantic web resources. Following the idea of semantic web, we are using these resources instead of creating them by ourselves.  

At this time this means to use external sparql endpoints with appropriate queries with the following advantages:
* independence of the design and structure: 
    * if something is changed we do not need to maintain it directly
    * in the worst case we just have to restructure the query to their spraql endpoints
* all maintains is done as a service e.g. updates to the database 
* if wanted, we could reuse the rdf databases and host them as local copy by just changing the URIs in our scripts   

But there are also some disadvantages:
* we have to use the given structure
   * which means less work in most cases -> so this is not really a disadvantage
* if a resource is unavailable the whole system will not without problems
   * this is a very common and important problem
* we have to maintain the system if a resource has changes in their URI
   * if we would host a mirror, we had consistent URIs and the system availability in our responsibility    

Question: Is it possible to use external and internal resources at the same time? - maybe yes: if the whole URIs are used in the downloadable resources we could just keep them without restructuring the dataset, but we would need some kind of intelligent query (or 2 query systems for the different hosts).

Because of the different maintainers these (dis)advantages will be explained in corresponding paragraphs.   
 
Well, this page represents a conclusion of the different documentations of Chebi and Chembl, but it is may be necessary to read the original documentations. 

## Chembl

The whole documentation is available at: https://www.ebi.ac.uk/rdf/documentation/chembl   
The Chembl semantic web resource is hosted and developed by EBI.   
Downloadable Version at ftp://ftp.ebi.ac.uk/pub/databases/chembl/ChEMBL-RDF/   

In our queries we will use the cco:substance class to identify molecules. In the future there will be sample queries at this point.

![](https://raw.githubusercontent.com/culpinnis/SemanticMetabolomics/master/Stuff/chembl_18_rdf_summary.png)
![](https://raw.githubusercontent.com/culpinnis/SemanticMetabolomics/master/Stuff/chembl_substance.png)
![](https://raw.githubusercontent.com/culpinnis/SemanticMetabolomics/master/Stuff/protege_chembl.png)