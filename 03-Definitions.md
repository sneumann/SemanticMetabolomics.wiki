This is the place for the documentation of our own definitions (or existing definitions used).

#URI
## Massbank and own prefix

Our own prefix will be `http://msbi.ipb-halle.de/rdf/`. 
It will be used for our own data sets and definitions. All datasets following this URI are rewritten to a loadstar instance. For example: `http://msbi.ipb-halle.de/rdf/ontologydata/mass_spectrometry_assay:EA029214` is described with the URI `http://msbi.ipb-halle.de/lodestar/describe?uri=http://msbi.ipb-halle.de/rdf/ontologydata/mass_spectrometry_assay:EA029214` .
## Chebi and Chembl
### Chebi

Whenever we have to use a URI for chebi we will use:
`http://purl.obolibrary.org/obo/$CHEBI_ID`
These URIs are in the Chebi dataset (take a look at the corresponding wiki entry) and they are resolved to the Chebi web interface.

Because of using a dataset provided by EBI directly, we will not use bio2rdf services anymore. But for consistency you can read the old notes about bio2rdf in the Appendix:

##### old bio2rdf notes for using CHEBI
`http://bio2rdf.org/chebi:$CHEBI_ID`.
E.g. `http://bio2rdf.org/chebi:3374`
This URI will return all known informations in bio2rdf about this ChebiID in XML-RDF, which seems to be very consistent and in the mind of semantic web.

* identifiers.org is working: `http://identifiers.org/chebi/CHEBI:27566`, but the URLs in the bio2rdf dataset are just plain wrong. They're missing the "/chebi" part, so using the dataset to resolve URIs is not an option.
We will inform bio2rdf about this.
* We have to convert all URIs if something is changed by ebi or bio2rdf. Maybe identifiers.org should be informed about the problems...It would be more consistent to use them (because they are supposed to be used even by the RDF information/RDF output on bio2rdf.org)

### Chembl

For all Chembl IDs we will use: `http://rdf.ebi.ac.uk/resource/chembl/molecule/$CHEMBLID`.
E.g. `http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL22`
This URI will deliver a web page containing all informations (if browsed via web using the about statement) or directly RDF. It seems to possible to use this URI directly for RDF queries on the EBI sparql endpoint.