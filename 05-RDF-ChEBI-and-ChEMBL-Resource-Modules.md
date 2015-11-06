#### Chemical Identities

This page gives an overview of the possibilities to use ChEBI and ChEMBL in our semantic web approach.
Both databases are already represented in semantic web resources. You can read the [[07 Discussion about service queries and local ontologies]] to get more information about already represented resources. 

 
This page represents a summary of the different documentations of ChEBI and ChEMBL, but it is may be necessary to read the original documentation. 

##### ChEMBL

The whole documentation is available at: https://www.ebi.ac.uk/rdf/documentation/ChEMBL   
The ChEMBL semantic web resource is hosted and developed by EBI.   
Downloadable Version at ftp://ftp.ebi.ac.uk/pub/databases/chembl/ChEMBL-RDF/   

In our queries we will use the cco:substance class to identify molecules. You can look at some sample queries at [[02 Competency Questions]].
 

![](https://raw.githubusercontent.com/sneumann/SemanticMetabolomics/master/docs/chembl_18_rdf_summary.png)
You can view to whole ontology at: [OWLGrEd](http://owlgred.lumii.lv/online_visualization/4ggw)
The interesting part for this project is the substance class:
![](https://raw.githubusercontent.com/sneumann/SemanticMetabolomics/master/docs/chembl_substance.png)
with the properties:
![](https://raw.githubusercontent.com/sneumann/SemanticMetabolomics/master/docs/protege_chembl.png)
Whole picture:
![](https://raw.githubusercontent.com/sneumann/SemanticMetabolomics/master/docs/substance_big.png)

ChEMBL uses the [Semanticscience Integrated Ontology (SIO)](https://code.google.com/p/semanticscience/wiki/SIO) to describe attributes of the chemical entities. "SIO provides a simple, integrated ontology of types and relations for rich description of objects, processes and their attributes (...)" [adapted from the [semantic science wiki](https://code.google.com/p/semanticscience/wiki/SIO)] "(...) and provides specific extensions in the domains of chemistry, biology, biochemistry, and bioinformatics" [The Semanticscience Integrated Ontology (SIO) for biomedical research and knowledge discovery; Dumontier et al.] . This means that every attribute is a new class and you have to use the identifiers of SIO to get the information. An example which is a modified version of the 4th query at [[02 Competency Questions]], is given below. The SIO ontology is completely loaded in our virtuoso instance.
ChEMBL and ChEBI (and in this way also other resources) are connected with `skos:exactMatch`. This is not optimal, since the predicate `exactMatch` is meant for more general RDF classes than chemical substances. This predicate should be specified as a special case of exactMatch with [rdfs:subPropertyOf](http://www.w3.org/TR/rdf-schema/#ch_subpropertyof). You can find a sample query in [[02 Competency Questions]] (the 4th query mentioned before).

```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX chembl: <http://rdf.ebi.ac.uk/terms/chembl#>
PREFIX metabo: <http://msbi.ipb-halle.de/rdf/ontology/metabolights#>
PREFIX mbco: <http://msbi.ipb-halle.de/rdf/ontology/mbco#>
PREFIX purl: <http://purl.obolibrary.org/obo#>
PREFIX purldata: <http://purl.obolibrary.org/obo/>
PREFIX chembl: <http://rdf.ebi.ac.uk/terms/chembl#>
PREFIX purl: <http://purl.obolibrary.org/obo#>
PREFIX purldata: <http://purl.obolibrary.org/obo/>
PREFIX SIO: <http://semanticscience.org/ontology/sio.owl>
#-- Find all properties of all molecules of all records (ChEMBL)
#-- and print them
SELECT ?r ?l ?d ?p ?pl
WHERE{
 ?r a mbco:record.
 ?r mbco:describes ?a.
 ?a mbco:has_output ?s.
 ?s mbco:identifies ?c.
 ?c mbco:chebi_link ?l.
 ?k skos:exactMatch ?l.
 ?k rdfs:label ?d.
 ?k <http://semanticscience.org/resource/SIO_000008> ?p.
 ?p rdfs:label ?pl
}
LIMIT 100
```
Sample output entry:
```sparql
r	l	d	p	pl
<http://msbi.ipb-halle.de/rdf/ontologydata/record:UF406703>	<http://purl.obolibrary.org/obo/CHEBI_100241>	CIPROFLOXACIN	<http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#standard_inchi>	CHEMBL8 Standard InChi
<http://msbi.ipb-halle.de/rdf/ontologydata/record:UF406703>	<http://purl.obolibrary.org/obo/CHEBI_100241>	CIPROFLOXACIN	<http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#standard_inchi_key>	CHEMBL8 Standard InChi Key: MYSWGUAQZAJSOK-UHFFFAOYSA-N
<http://msbi.ipb-halle.de/rdf/ontologydata/record:UF406703>	<http://purl.obolibrary.org/obo/CHEBI_100241>	CIPROFLOXACIN	<http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#canonical_smiles>	CHEMBL8 Canonical Smiles
<http://msbi.ipb-halle.de/rdf/ontologydata/record:UF406703>	<http://purl.obolibrary.org/obo/CHEBI_100241>	CIPROFLOXACIN	<http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#alogp>	CHEMBL8 ALogP: -1.27
<http://msbi.ipb-halle.de/rdf/ontologydata/record:UF406703>	<http://purl.obolibrary.org/obo/CHEBI_100241>	CIPROFLOXACIN	<http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#mw_freebase>	CHEMBL8 Freebase Molecular Weight: 331.34
<http://msbi.ipb-halle.de/rdf/ontologydata/record:UF406703>	<http://purl.obolibrary.org/obo/CHEBI_100241>	CIPROFLOXACIN	<http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#hba>	CHEMBL8 Hydrogen Bond Acceptors: 6
<http://msbi.ipb-halle.de/rdf/ontologydata/record:UF406703>	<http://purl.obolibrary.org/obo/CHEBI_100241>	CIPROFLOXACIN	<http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#hbd>	CHEMBL8 Hydrogen Bond Donors: 2
<http://msbi.ipb-halle.de/rdf/ontologydata/record:UF406703>	<http://purl.obolibrary.org/obo/CHEBI_100241>	CIPROFLOXACIN	<http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#psa>	CHEMBL8 Polar Surface Area: 72.88
<http://msbi.ipb-halle.de/rdf/ontologydata/record:UF406703>	<http://purl.obolibrary.org/obo/CHEBI_100241>	CIPROFLOXACIN	<http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#rtb>	CHEMBL8 Rotatable Bonds: 3
<http://msbi.ipb-halle.de/rdf/ontologydata/record:UF406703>	<http://purl.obolibrary.org/obo/CHEBI_100241>	CIPROFLOXACIN	<http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#ro3_pass>
```

Please note that `SIO_000008` is the `has_attribute` property in SIO. It is convenient to use the faceted browser or Lodestar to look at the chemical compounds, because the label of `SIO_0000008` is resolved to `has_attribute`. If you do not want to use the faceted browser (or Lodestar), you have to resolve the label by hand in SPARQL with the following query:
```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX dcterms: <http://purl.org/dc/terms/>
SELECT ?p ?l ?d
WHERE{
 ?p a owl:ObjectProperty.
 ?p rdfs:isDefinedBy <http://semanticscience.org/ontology/sio.owl>.
 ?p rdfs:label ?l.
 ?p dcterms:description ?d

}
LIMIT 10
#-- limiting just for testing purposes, can be removed
```

Notes:   
* this endpoint is very stable
* the ontology is not changed anymore/very often

##### ChEBI

We are using the official ChEBI resource by EBI. Downloadable version at ftp://ftp.ebi.ac.uk/pub/databases/chebi/ontology/ .
There is no SPARQL-Endpoint yet, so it is not possible to make some service queries. 
An online visualization of this ontology is not possible due to its size. But you can use tools like OBO-Edit or OWLgred to do so. 
To show the complexity of this ontology, an example on ChEBI:1000241 (ciprofloaxacin) is given below:
![Example ChEBI_100241](https://raw.githubusercontent.com/sneumann/SemanticMetabolomics/master/docs/chebi_100241.png)

A property of a molecule in this ontology is directly identified by a predicate. For example `http://purl.obolibrary.org/obo#InChIKey` defines the InChIKey. An example query to get all InChIKeys of all molecules of all records could be:
```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX chembl: <http://rdf.ebi.ac.uk/terms/chembl#>
PREFIX metabo: <http://msbi.ipb-halle.de/rdf/ontology/metabolights#>
PREFIX mbco: <http://msbi.ipb-halle.de/rdf/ontology/mbco#>
PREFIX purl: <http://purl.obolibrary.org/obo#>
PREFIX purldata: <http://purl.obolibrary.org/obo/>
PREFIX SIO: <http://semanticscience.org/ontology/sio.owl>
#-- Find depictions of all molecules of all records (ChEMBL),
#-- look to their ChEBI entry and print the InChIkey
SELECT ?r ?l ?d
WHERE{
 ?r a mbco:record.
 ?r mbco:describes ?a.
 ?a mbco:has_output ?s.
 ?s mbco:identifies ?c.
 ?c mbco:chebi_link ?l.
 ?l <http://purl.obolibrary.org/obo#InChIKey> ?d
}
LIMIT 10
```

sample output:
```sparql
r	l	d	p	pl
<http://msbi.ipb-halle.de/rdf/ontologydata/record:UF406703>	<http://purl.obolibrary.org/obo/CHEBI_100241>	CIPROFLOXACIN	<http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#standard_inchi>	CHEMBL8 Standard InChi
<http://msbi.ipb-halle.de/rdf/ontologydata/record:UF406703>	<http://purl.obolibrary.org/obo/CHEBI_100241>	CIPROFLOXACIN	<http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#standard_inchi_key>	CHEMBL8 Standard InChi Key: MYSWGUAQZAJSOK-UHFFFAOYSA-N
<http://msbi.ipb-halle.de/rdf/ontologydata/record:UF406703>	<http://purl.obolibrary.org/obo/CHEBI_100241>	CIPROFLOXACIN	<http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#canonical_smiles>	CHEMBL8 Canonical Smiles
<http://msbi.ipb-halle.de/rdf/ontologydata/record:UF406703>	<http://purl.obolibrary.org/obo/CHEBI_100241>	CIPROFLOXACIN	<http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#alogp>	CHEMBL8 ALogP: -1.27
<http://msbi.ipb-halle.de/rdf/ontologydata/record:UF406703>	<http://purl.obolibrary.org/obo/CHEBI_100241>	CIPROFLOXACIN	<http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#mw_freebase>	CHEMBL8 Freebase Molecular Weight: 331.34
<http://msbi.ipb-halle.de/rdf/ontologydata/record:UF406703>	<http://purl.obolibrary.org/obo/CHEBI_100241>	CIPROFLOXACIN	<http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#hba>	CHEMBL8 Hydrogen Bond Acceptors: 6
<http://msbi.ipb-halle.de/rdf/ontologydata/record:UF406703>	<http://purl.obolibrary.org/obo/CHEBI_100241>	CIPROFLOXACIN	<http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#hbd>	CHEMBL8 Hydrogen Bond Donors: 2
<http://msbi.ipb-halle.de/rdf/ontologydata/record:UF406703>	<http://purl.obolibrary.org/obo/CHEBI_100241>	CIPROFLOXACIN	<http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#psa>	CHEMBL8 Polar Surface Area: 72.88
<http://msbi.ipb-halle.de/rdf/ontologydata/record:UF406703>	<http://purl.obolibrary.org/obo/CHEBI_100241>	CIPROFLOXACIN	<http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#rtb>	CHEMBL8 Rotatable Bonds: 3
<http://msbi.ipb-halle.de/rdf/ontologydata/record:UF406703>	<http://purl.obolibrary.org/obo/CHEBI_100241>	CIPROFLOXACIN	<http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#ro3_pass>	CHEMBL8 RO3 Pass: N
```
You can look at some sample queries at [[02 Competency Questions]].