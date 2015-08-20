This is the place for the documentation of our own definitions (or existing definitions used).

###URI
#### Massbank and own prefix

Our own prefix will be `http://msbi.ipb-halle.de/rdf/`. 
It will be used for our own data sets and definitions. All datasets following this URI are rewritten to a loadstar instance. For example: `http://msbi.ipb-halle.de/rdf/ontologydata/mass_spectrometry_assay:EA029214` is described with the URI `http://msbi.ipb-halle.de/lodestar/describe?uri=http://msbi.ipb-halle.de/rdf/ontologydata/mass_spectrometry_assay:EA029214` .
#### Chebi and Chembl
##### Chebi

Whenever we have to use a URI for chebi we will use:
`http://purl.obolibrary.org/obo/$CHEBI_ID`
These URIs are in the Chebi dataset (take a look at the corresponding wiki entry) and they are resolved to the Chebi web interface.

Because of using a dataset provided by EBI directly, we will not use bio2rdf services anymore. But for consistency you can read the old notes about bio2rdf in the [[APPENDIX 04  Old Notes]].

##### Chembl

For all Chembl IDs we will use: `http://rdf.ebi.ac.uk/resource/chembl/molecule/$CHEMBLID`.
E.g. `http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL22`
This URI will deliver a web page containing all informations (if browsed via web using the about statement) or directly RDF. It seems to possible to use this URI directly for RDF queries on the EBI sparql endpoint.