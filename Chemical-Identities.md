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
* if a resource is unavailable the whole system will not without problems
* we have to maintain the system if a resource has changes in their URI   
Because of the different maintainers these (dis)advantages will be explained in corresponding paragraphs.   
 
Well, this page represents a conclusion of the different documentations of Chebi and Chembl, but it is may be necessary to read the original documentations. 