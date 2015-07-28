This page just contains all old notes for documentation purposes.

##### old bio2rdf notes for using CHEBI
`http://bio2rdf.org/chebi:$CHEBI_ID`.
E.g. `http://bio2rdf.org/chebi:3374`
This URI will return all known informations in bio2rdf about this ChebiID in XML-RDF, which seems to be very consistent and in the mind of semantic web.

* identifiers.org is working: `http://identifiers.org/chebi/CHEBI:27566`, but the URLs in the bio2rdf dataset are just plain wrong. They're missing the "/chebi" part, so using the dataset to resolve URIs is not an option.
We will inform bio2rdf about this.
* We have to convert all URIs if something is changed by ebi or bio2rdf. Maybe identifiers.org should be informed about the problems...It would be more consistent to use them (because they are supposed to be used even by the RDF information/RDF output on bio2rdf.org)