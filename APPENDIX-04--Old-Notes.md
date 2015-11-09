This page just contains all old notes for documentation purposes.

##Old notes of the [[03 Definitions]] page

### old bio2rdf notes for using CHEBI
[http://bio2rdf.org/chebi:$CHEBI_ID](http://bio2rdf.org/chebi:$CHEBI_ID)
E.g. http://bio2rdf.org/chebi:3374
This URI will return all known informations in bio2rdf about this ChebiID in XML-RDF, which seems to be very consistent and in the mind of semantic web.

* identifiers.org is working: http://identifiers.org/chebi/CHEBI:27566 , but the URLs in the bio2rdf dataset are just plain wrong. They're missing the "/chebi" part, so using the dataset to resolve URIs is not an option.
We will inform bio2rdf about this.
* We have to convert all URIs if something is changed by ebi or bio2rdf. Maybe identifiers.org should be informed about the problems...It would be more consistent to use them (because they are supposed to be used even by the RDF information/RDF output on bio2rdf.org)

## Old notes of the [[05 RDF Chebi and Chembl Resource Modules]] page
###Chebi
Downloadable version at http://download.bio2rdf.org/release/3/bioportal/chebi.nq.gz    
Some kind of documentation/statistics at http://download.bio2rdf.org/release/3/bioportal/bioportal.html   
According to the definition at bio2rdf, it is the same definition developed by www.ebi.ac.uk/efo    
![](https://raw.githubusercontent.com/sneumann/SemanticMetabolomics/master/docs/bio2rdfchebi.png)    

You can explore the ontology by downloading the lastest obo or owl at [EBI-EFO](http://www.ebi.ac.uk/efo/). Please note that the ontology is very big, so a whole visualization is not possible. In addition you can use the resources at [EBIs OLS](http://www.ebi.ac.uk/ontology-lookup/browse.do?ontName=EFO) or [NCBO](http://purl.bioontology.org/ontology/EFO) and visualize the classes.   

Notes:    
* There are some differences between the ontology browser, the ontology and the ontology used by bio2rdf. But all in all this is not a big clue. 
* You should use a sample query out of this wiki to get a idea of the structure. 
* You can even use the bio2rdf URIs in a browser to get a RDF description of these classes and properties.
* This endpoint will not work sometimes, because of updates
* It is possible that the ontology is changed by EBI or bio2rdf
    * maybe could be differences between both definitions