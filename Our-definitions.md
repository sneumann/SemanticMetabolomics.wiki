This is the place for the documentation of our own definitions.

#URI
## Chebi and Chembl
### Chebi

Whenever we have to use a URI for chebi we will use:
`http://bio2rdf.org/chebi:$CHEBI_ID`.
E.g. `http://bio2rdf.org/chebi:3374`
This URI will return all known informations in bio2rdf about this ChebiID in XML-RDF, which seems to be very consistent and in the mind of semantic web. 

### Chembl

For all ChemblIDs we will use: `http://ebi.ac.uk/resource/chembl/molecule/$CHEMBL_ID`.
E.g. `http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL423707`
This URI will deliver a web page containing all informations (if browsed via web using the about statement) or directly RDF. It seems to possible to use this URI directly for RDF queries on the EBI sparql endpoint.

### Notes
* We will not use identifiers.org. They are supposed to resolve both URIs, but at this time the support especially for Chebi seems to be broken. Along these problems they do not follow the definitions by bio2rdf and this seems to be inconsistent. 
* We have to convert all URIs if something is changed by ebi or bio2rdf. Maybe identifiers.org should be informed about the problems...It would be more consistent to use them (because they are supposed to be used even by the RDF information/RDF output on bio2rdf.org)