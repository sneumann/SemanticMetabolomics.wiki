###General Discussion

At this page we want to discuss the use of `SERVICE` queries and the need of locally hosted ontologies.
`SERVICE` queries are an important feature of the SPARQL language (or the SPARQL endpoint) which are used to gather information from a remote SPARQL endpoint. In this way it is possible to use the information which is not included in the local endpoint. So `SERVICE` queries are able to build a connection between Semantic Web resources.
Furthermore it is wise not to mirror unnecessary copies of semantic web resources. But on the other there are often downtimes and changes in ontologies, which are not maintained directly by ourselves. 

But for being consistent, we will host all resources on our own server (because we want to show what could be possible). Further this seems like a good procedure, because it is always possible to make `SERVICE` queries. But with a local hosted resource you do not need to do it. So it is possible to use local and `SERVICE` queries at the same time.

###How to do SERVICE queries
Before arguing for or against service queries, the two options of `SERVICE`-querying will be described: automatic and manual. At the moment a lodestar instance without sponger (and automatic `SERVICE` queries) is used by the project.
####Automatic SERVICE Query
The SPARQL interface of virtuoso can do automatic `SERVICE` queries by using the sponger, which is designed to download user-specified data from external resources and cache it. With the sponger there is no necessity to write an explicit SPARQL command. In the picture below the corresponding menu is shown: 
![Sponger selection](https://raw.githubusercontent.com/sneumann/SemanticMetabolomics/master/docs/sponger.png)

####Manual SERVICE Query with the SPARQL command
It is also possible to use `SERVICE` queries directly in SPARQL. You can read the documentation about this at [W3C](http://www.w3.org/2009/sparql/docs/fed/service). 
To show the principle, a simple query is shown below (based on an example from [[02 Competency Questions]]). 

```sparql
#-- Find chembl link of compound within record by using the chebi-
#-- connection
#-- Chembl has chebi as skos:exactMatch
PREFIX purl: <http://purl.obolibrary.org/obo#>
PREFIX purldata: <http://purl.obolibrary.org/obo/>
PREFIX mbco: <http://msbi.ipb-halle.de/rdf/ontology/mbco#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

SELECT ?r ?k
WHERE{
 ?r a mbco:record.
 ?r mbco:has_accession "EA019908".
 ?r mbco:describes ?a.
 ?a mbco:has_output ?s.
 ?s mbco:identifies ?c.
 ?c mbco:chebi_link ?l.
  SERVICE <https://www.ebi.ac.uk/rdf/services/chembl/sparql> {
 ?k skos:exactMatch ?l. }
}
```

###Advantages and Disadvantages of SERVICE Queries

In the following the advantages of `SERVICE` queries are listed:
* independence of the design and structure: 
    * if something is changed we do not need to maintain it directly
    * in the worst case we just have to restructure the query to possibly changed SPARQL endpoints
* all maintenance is done as a service e.g. updates to the database 
* if wanted, we could reuse the rdf databases and host them as local copy (this is already done in our workflow)  

But there are also some disadvantages:
* we have to use the given structure
   * the design of different structures is maybe hard to understand because of different intentions 
* if a resource is unavailable, the whole system will not work without problems, this is a very common and important problem
* we have to adjust the local resource, if an external resource has changed the URI
   * if we would host a mirror, we had consistent URIs and the system availability in our responsibility    

More information about variable services and the splitting of queries can be found at: http://www.w3.org/TR/sparql11-federated-query/#variableService

Because of the different maintainers these (dis)advantages are explained in corresponding paragraphs at [[05 RDF Chebi and Chembl Resource Modules]].