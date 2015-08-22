This page just contains all old notes for documentation purposes.

###Old notes of the [[03 Definitions]] page

#### old bio2rdf notes for using CHEBI
[http://bio2rdf.org/chebi:$CHEBI_ID](http://bio2rdf.org/chebi:$CHEBI_ID)
E.g. http://bio2rdf.org/chebi:3374
This URI will return all known informations in bio2rdf about this ChebiID in XML-RDF, which seems to be very consistent and in the mind of semantic web.

* identifiers.org is working: http://identifiers.org/chebi/CHEBI:27566 , but the URLs in the bio2rdf dataset are just plain wrong. They're missing the "/chebi" part, so using the dataset to resolve URIs is not an option.
We will inform bio2rdf about this.
* We have to convert all URIs if something is changed by ebi or bio2rdf. Maybe identifiers.org should be informed about the problems...It would be more consistent to use them (because they are supposed to be used even by the RDF information/RDF output on bio2rdf.org)

### Old notes of the [[05 RDF Chebi and Chembl Resource Modules]] page
####Chebi
Downloadable version at http://download.bio2rdf.org/release/3/bioportal/chebi.nq.gz    
Some kind of documentation/statistics at http://download.bio2rdf.org/release/3/bioportal/bioportal.html   
According to the definition at bio2rdf, it is the same definition developed by www.ebi.ac.uk/efo    
![](https://raw.githubusercontent.com/sneumann/SemanticMetabolomics/master/docs/bio2rdfchebi.png)    

You can figure out the ontology by downloading the lastest obo or owl at [EBI-EFO](http://www.ebi.ac.uk/efo/).Please note that the ontology is very big, so a whole visualization is not possible. In addition you can use the resources at [EBIs OLS](http://www.ebi.ac.uk/ontology-lookup/browse.do?ontName=EFO) or [NCBO](http://purl.bioontology.org/ontology/EFO) and visualize the classes.   

Notes:    
* There are some differences between the ontology browser, the ontology and the ontology used by bio2rdf. But all in all this is not a big clue. 
* You should use a sample query out of this wiki to get a idea of the structure. 
* You can even use the bio2rdf URIs in a browser to get a RDF description of these classes and properties.
* This endpoint will not work sometimes, because of updates
* It is possible that the ontology is changed by EBI or bio2rdf
    * maybe could be differences between both definitions


#### Bioportal Sparql Endpoint
There is a spraql endpoint at http://sparql.bioontology.org , too. 
Example Query: http://sparql.bioontology.org/?query=SELECT+DISTINCT+%3Fproperty+%3FhasValue+%3FisValueOf%0D%0AWHERE+%7B%0D%0A++%7B+%3Chttp%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FCHEBI_3374%3E+%3Fproperty+%3FhasValue+%7D%0D%0A++UNION%0D%0A++%7B+%3FisValueOf+%3Fproperty+%3Chttp%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FCHEBI_3374%3E+%7D%0D%0A%7D%0D%0ALIMIT+1000&outputformat=browse&kboption=ontologies&csrfmiddlewaretoken=96352b1daaa90830ab88cb1b5c59ca0b   
But it seems to be very wired to use this. The bio2rdf endpoint is better structured.

OLD: ? Maybe we should put this to a special hint page or somewhat...
For sample queries and URIs take a look at the our "own definitions" wiki page.
The Chebi support seems to be a bit wired, we should ask these guys for support.
The documentation should be available at http://chebi.bio2rdf.org but fails with a 404!
The RDF interface and their sparql endpoint are in working condition, but their web interface at bio2rdf.org can not resolve chebi ids?
But I found out that the faced interface at http://chebi.bio2rdf.org/fct/facet.vsp?cmd=text&sid=4 is working without problems, so my conclusion is that something is just wrong configured. 
At this interface I tested the following: http://chebi.bio2rdf.org/describe/?url=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FCHEBI_28179&sid=4 , which works.
At this point we have two issues:
 * what is the right URI to handle chebi ressources
 * something at bio2rdf is not working and we should inform them about these problems