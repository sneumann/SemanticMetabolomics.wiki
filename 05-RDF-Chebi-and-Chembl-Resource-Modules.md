### Chemical Identities

This page gives a overview of the possibilities to use Chebi and Chembl in our semantic web approach.
Both databases are already represented in semantic web resources. Following the idea of semantic web, we are using these resources instead of creating them by ourselves.
**But for being consistent, we will host all resources on our own server (because we want to show what could be possible).** Further this seems a good procedure, because it is always possible to make service queries. But with a local hosted resource you need not to do it. So it is possible to use local and service queries at the same time.

In the following the advantages of service queries are listed:
* independence of the design and structure: 
    * if something is changed we do not need to maintain it directly
    * in the worst case we just have to restructure the query to possibly changed spraql endpoints
* all maintains is done as a service e.g. updates to the database 
* if wanted, we could reuse the rdf databases and host them as local copy (this is already done in our workflow)  

But there are also some disadvantages:
* we have to use the given structure
   * the design of different structures is maybe hard to understand because of different intensions 
* if a resource is unavailable the whole system will not work without problems
   * this is a very common and important problem
* we have to maintain the system if a resource has changed the URI
   * if we would host a mirror, we had consistent URIs and the system availability in our responsibility    

This page is maybe useful: http://www.w3.org/TR/sparql11-federated-query/#variableService

Because of the different maintainers these (dis)advantages will be explained in corresponding paragraphs.

 
Well, this page represents a conclusion of the different documentations of Chebi and Chembl, but it is may be necessary to read the original documentations. 

## Chembl

The whole documentation is available at: https://www.ebi.ac.uk/rdf/documentation/chembl   
The Chembl semantic web resource is hosted and developed by EBI.   
Downloadable Version at ftp://ftp.ebi.ac.uk/pub/databases/chembl/ChEMBL-RDF/   

In our queries we will use the cco:substance class to identify molecules. You can look at some sample queries at [[02 Competency Questions]].
 

![](https://raw.githubusercontent.com/culpinnis/SemanticMetabolomics/master/docs/chembl_18_rdf_summary.png)
You can view to whole ontology at: [OWLGrEd](http://owlgred.lumii.lv/online_visualization/4ggw)
The interesting part for this project is the substance class:
![](https://raw.githubusercontent.com/culpinnis/SemanticMetabolomics/master/docs/chembl_substance.png)
with the properties:
![](https://raw.githubusercontent.com/culpinnis/SemanticMetabolomics/master/docs/protege_chembl.png)
Whole picture:
![](https://raw.githubusercontent.com/sneumann/SemanticMetabolomics/master/docs/substance_big.bmp)

Chembl uses [SIO](https://code.google.com/p/semanticscience/wiki/SIO) to describe attributes of the chemical entities. This means that every attribute is a new class and you have to use the identifiers of SIO to get the information. An example which is a modified version of the first query at [[02 Competency Questions]], is given below. The SIO ontology is completely loaded in our virtuoso instance.


```
### Find depictions of all molecules of all records (chembl) and print their attributes
PREFIX purl: <http://purl.obolibrary.org/obo#>
PREFIX purldata: <http://purl.obolibrary.org/obo/>
PREFIX mbco: <http://www.ipb-halle.de/ontology/mbco#>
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
Please note that SIO_000008 is the "has_attribute" property in SIO. It is wise to use the faceted browser to look at the chemical compounds, because the label of SIO_0000008 is resolved to has_attribute in it. If you do not want to use the faceted browser, you have to resolve the label by hand in sparqle. A example query will be given later.
Sample output entry:
```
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

## Chebi

We are using the official chebi resource by EBI. Downloadable version at ftp://ftp.ebi.ac.uk/pub/databases/chebi/ontology/ .
There is no sparql-Endpoint yet, so it is not possible to make some service queries. 
The ontology is the same used before (as bio2rdf says - look at the "old notes").
A visualization of this ontology is not possible due to its size. But you can use tools like OBO-Edit or OWLgred to do so. 
To show the complexity of this ontology a example on CHEBI:1000241 (ciprofloaxacin) is given below:
![Example chebi_100241](https://raw.githubusercontent.com/sneumann/SemanticMetabolomics/master/docs/chebi_100241.png)

The properties of a molecule in this ontology are directly identified by a predicate. For example `
http://purl.obolibrary.org/obo#InChIKey` defines the InChIKey and for the given example it has the value: `InChI=1S/C17H18FN3O3/c18-13-7-11-14(8-15(13)20-5-3-19-4-6-20)21(10-1-2-10)9-12(16(11)22)17(23)24/h7-10,19H,1-6H2,(H,23,24)` .
You can look at some sample queries at [[02 Competency Questions]].

## Old notes; should be merged with new text or removed
###Chebi
Downloadable version at http://download.bio2rdf.org/release/3/bioportal/chebi.nq.gz    
Some kind of documentation/statistics at http://download.bio2rdf.org/release/3/bioportal/bioportal.html   
According to the definition at bio2rdf, it is the same definition developed by www.ebi.ac.uk/efo    
![](https://raw.githubusercontent.com/sneumann/SemanticMetabolomics/master/docs/bio2rdfchebi.bmp)    

You can figure out the ontology by downloading the lastest obo or owl at [EBI-EFO](http://www.ebi.ac.uk/efo/).Please note that the ontology is very big, so a whole visualization is not possible. In addition you can use the resources at [EBIs OLS](http://www.ebi.ac.uk/ontology-lookup/browse.do?ontName=EFO) or [NCBO](http://purl.bioontology.org/ontology/EFO) and visualize the classes.   

Notes:    
* There are some differences between the ontology browser, the ontology and the ontology used by bio2rdf. But all in all this is not a big clue. 
* You should use a sample query out of this wiki to get a idea of the structure. 
* You can even use the bio2rdf URIs in a browser to get a RDF description of these classes and properties.
* This endpoint will not work sometimes, because of updates
* It is possible that the ontology is changed by EBI or bio2rdf
    * maybe could be differences between both definitions


### Bioportal Sparql Endpoint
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