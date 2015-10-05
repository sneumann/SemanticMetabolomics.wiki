#### Chemical Identities

This page gives a overview of the possibilities to use ChEBI and ChEMBL in our semantic web approach.
Both databases are already represented in semantic web resources. You can read the [[07 Discussion about service queries and local ontologies]] to get more information about already represented resources. 

 
This page represents a summary of the different documentations of ChEBI and ChEMBL, but it is may be necessary to read the original documentation. 

##### ChEMBL

The whole documentation is available at: https://www.ebi.ac.uk/rdf/documentation/chembl   
The Chembl semantic web resource is hosted and developed by EBI.   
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

Chembl uses the [Semanticscience Integrated Ontology (SIO)](https://code.google.com/p/semanticscience/wiki/SIO) to describe attributes of the chemical entities. This means that every attribute is a new class and you have to use the identifiers of SIO to get the information. An example which is a modified version of the 4th query at [[02 Competency Questions]], is given below. The SIO ontology is completely loaded in our virtuoso instance.
Chembl and Chebi (and in this way also other resources) are connected with `skos:exactMatch`. This is not optimal, since the predicate exactMatch is meant for more general RDF classes than chemical substances. This predicate should be specified as a special case of exactMatch with [rdfs:subPropertyOf](http://www.w3.org/TR/rdf-schema/#ch_subpropertyof). You can find a sample query in [[02 Competency Questions]] (the 4th query mentioned before).

```sparql
#-- Find depictions of all molecules of all records (chembl) and print their attributes
PREFIX purl: <http://purl.obolibrary.org/obo#>
PREFIX purldata: <http://purl.obolibrary.org/obo/>
PREFIX mbco: <http://msbi.ipb-halle.de/rdf/ontology/mbco#>
PREFIX SIO: <http://semanticscience.org/ontology/sio.owl>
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
Please note that "SIO_000008" is the "has_attribute" property in SIO. It is convenient to use the faceted browser to look at the chemical compounds, because the label of "SIO_0000008" is resolved to "has_attribute". If you do not want to use the faceted browser, you have to resolve the label by hand in SPARQL. A example query will be given later.
Sample output entry:
```sparql
r	l	d	p	pl
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#standard_inchi	CHEMBL8 Standard InChi
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#standard_inchi_key	CHEMBL8 Standard InChi Key: MYSWGUAQZAJSOK-UHFFFAOYSA-N
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#canonical_smiles	CHEMBL8 Canonical Smiles
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#alogp	CHEMBL8 ALogP: -1.27
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#mw_freebase	CHEMBL8 Freebase Molecular Weight: 331.34
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#hba	CHEMBL8 Hydrogen Bond Acceptors: 6
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#hbd	CHEMBL8 Hydrogen Bond Donors: 2
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#psa	CHEMBL8 Polar Surface Area: 72.88
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#rtb	CHEMBL8 Rotatable Bonds: 3
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#ro3_pass	CHEMBL8 RO3 Pass: N
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#num_ro5_violations	CHEMBL8 RO5 Violations: 0
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#med_chem_friendly	CHEMBL8 MedChem Friendly: N
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#acd_most_apka	CHEMBL8 ACD Most Acidic pKa: 6.43
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#acd_most_bpka	CHEMBL8 ACD Most Basic pKa: 8.68
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#acd_logp	CHEMBL8 ACD LogP: 1.63
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#acd_logd	CHEMBL8 ACD LogD: -0.29
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#molecular_species	CHEMBL8 Molecular Species: ZWITTERION
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#full_mwt	CHEMBL8 Full Molecular Weight: 331.34
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#aromatic_rings	CHEMBL8 Aromatic Rings: 1
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#heavy_atoms	CHEMBL8 Heavy Atoms: 24
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#num_alerts	CHEMBL8 Structural Alerts: 1
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#qed_weighted	CHEMBL8 QED Weighted Score: 0.67
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#full_molformula	CHEMBL8 Molecular Formula: C17H18FN3O3
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	CIPROFLOXACIN	http://rdf.ebi.ac.uk/resource/chembl/molecule/CHEMBL8#mw_monoisotopic	CHEMBL8 Monoisotopic Mass: 331.1332
```

Notes:   
* this endpoint is very stable
* the ontology is not changed anymore/very often

##### ChEBI

We are using the official ChEBI resource by EBI. Downloadable version at ftp://ftp.ebi.ac.uk/pub/databases/chebi/ontology/ .
There is no SPARQL-Endpoint yet, so it is not possible to make some service queries. 
An online visualization of this ontology is not possible due to its size. But you can use tools like OBO-Edit or OWLgred to do so. 
To show the complexity of this ontology, an example on CHEBI:1000241 (ciprofloaxacin) is given below:
![Example chebi_100241](https://raw.githubusercontent.com/sneumann/SemanticMetabolomics/master/docs/chebi_100241.png)

The properties of a molecule in this ontology are directly identified by a predicate. For example `
http://purl.obolibrary.org/obo#InChIKey` defines the InChIKey. An example query to get all InChIKeys of all molecules of all records could be:
```sparql
#-- Find depictions of all molecules of all records (chembl), look to their chebi entry and print the InChIkey
PREFIX purl: <http://purl.obolibrary.org/obo#>
PREFIX purldata: <http://purl.obolibrary.org/obo/>
PREFIX mbco: <http://msbi.ipb-halle.de/rdf/ontology/mbco#>
PREFIX SIO: <http://semanticscience.org/ontology/sio.owl>
SELECT ?r ?l ?d
WHERE{
 ?r a mbco:record.
 ?r mbco:describes ?a.
 ?a mbco:has_output ?s.
 ?s mbco:identifies ?c.
 ?c mbco:chebi_link ?l.
 ?l <http://purl.obolibrary.org/obo#InChIKey> ?d
}
LIMIT 100
```

sample output:
```sparql
r	l	d
http://www.ipb-halle.de/ontologydata/record:UF406703	http://purl.obolibrary.org/obo/CHEBI_100241	"InChIKey=MYSWGUAQZAJSOK-UHFFFAOYSA-N"^^<http://www.w3.org/2001/XMLSchema#string>
http://www.ipb-halle.de/ontologydata/record:EA027612	http://purl.obolibrary.org/obo/CHEBI_100241	"InChIKey=MYSWGUAQZAJSOK-UHFFFAOYSA-N"^^<http://www.w3.org/2001/XMLSchema#string>
http://www.ipb-halle.de/ontologydata/record:UF406704	http://purl.obolibrary.org/obo/CHEBI_100241	"InChIKey=MYSWGUAQZAJSOK-UHFFFAOYSA-N"^^<http://www.w3.org/2001/XMLSchema#string>
http://www.ipb-halle.de/ontologydata/record:EA027609	http://purl.obolibrary.org/obo/CHEBI_100241	"InChIKey=MYSWGUAQZAJSOK-UHFFFAOYSA-N"^^<http://www.w3.org/2001/XMLSchema#string>
http://www.ipb-halle.de/ontologydata/record:EA027613	http://purl.obolibrary.org/obo/CHEBI_100241	"InChIKey=MYSWGUAQZAJSOK-UHFFFAOYSA-N"^^<http://www.w3.org/2001/XMLSchema#string>
http://www.ipb-halle.de/ontologydata/record:UF406701	http://purl.obolibrary.org/obo/CHEBI_100241	"InChIKey=MYSWGUAQZAJSOK-UHFFFAOYSA-N"^^<http://www.w3.org/2001/XMLSchema#string>
http://www.ipb-halle.de/ontologydata/record:EA027601	http://purl.obolibrary.org/obo/CHEBI_100241	"InChIKey=MYSWGUAQZAJSOK-UHFFFAOYSA-N"^^<http://www.w3.org/2001/XMLSchema#string>
http://www.ipb-halle.de/ontologydata/record:EA027606	http://purl.obolibrary.org/obo/CHEBI_100241	"InChIKey=MYSWGUAQZAJSOK-UHFFFAOYSA-N"^^<http://www.w3.org/2001/XMLSchema#string>
http://www.ipb-halle.de/ontologydata/record:EA027602	http://purl.obolibrary.org/obo/CHEBI_100241	"InChIKey=MYSWGUAQZAJSOK-UHFFFAOYSA-N"^^<http://www.w3.org/2001/XMLSchema#string>
http://www.ipb-halle.de/ontologydata/record:EA027603	http://purl.obolibrary.org/obo/CHEBI_100241	"InChIKey=MYSWGUAQZAJSOK-UHFFFAOYSA-N"^^<http://www.w3.org/2001/XMLSchema#string>
http://www.ipb-halle.de/ontologydata/record:EA027604	http://purl.obolibrary.org/obo/CHEBI_100241	"InChIKey=MYSWGUAQZAJSOK-UHFFFAOYSA-N"^^<http://www.w3.org/2001/XMLSchema#string>
```
You can look at some sample queries at [[02 Competency Questions]].
