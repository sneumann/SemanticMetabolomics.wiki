For an example of a MassBank record, please look [here](https://github.com/sneumann/SemanticMetabolomics/wiki/APPENDIX-02-MassBank-record-example)

The current state of RDF MassBank as a graph:
![](https://raw.githubusercontent.com/sneumann/SemanticMetabolomics/master/docs/MassBank.jpg)

This model is described in RDF in our Git at https://github.com/sneumann/SemanticMetabolomics/blob/master/ontology/mbco.ttl (Terse Triple Language, the turtle RDF syntax). It doesn't contain all possible information described in Massbank records, but the ontology itself is set up so that predicates, classes and literals can easily be added in case the [record specification](http://www.massbank.jp/manuals/MassBankRecord_en.pdf) changes.

In detail, this ontology consists of 5 classes and 17 predicates. Please note that the reference to "owl:class" is a reference to chebi. The classes are set up as a representation of the different segments that are contained in a massbank record according to the specification. 

Every record itself is an instantion of the class: `mbco:record`, as every record is a self-contained set of information. An example RDF-URL of a record is http://msbi.ipb-halle.de/rdf/ontologydata/record:EA029251, it is uniquely identifiable by its accession number.
The next connected class in the ontology is `mbco:mass_spectrometry_assay`, which is connected to `mbco:record` by the predicates `mbco:describes` and the intuitive inversion of it, `mbco:is_described_by`. The assay is intended to describe only technical aspects of the experiment that was conducted to produce the information for the record. There currently are predicates (referring to literal strings) to note the ionization mode (mbco:ion_mode) and the ms type (mbco:ms_type). Since the mass spectrometry assay is unique to every experiment (and therefore record), it is identifiable by its accession. (Example: http://msbi.ipb-halle.de/rdf/ontologydata/mass_spectrometry_assay:EA029251 )
