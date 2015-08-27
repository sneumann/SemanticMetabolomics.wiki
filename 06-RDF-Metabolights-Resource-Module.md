#### Metabolights resource
This resource describes the ISA-files from [metabolights](http://www.ebi.ac.uk/metabolights/) ontologically, courtesy of [The European Bioinformatics Institute](http://www.ebi.ac.uk/) and [The European Molecular Biology Laboratory](http://www.embl.org/)

##### Description of ISA files
To be added...

##### Local ISA Ontology
 
![ISA graph](https://raw.githubusercontent.com/sneumann/SemanticMetabolomics/master/docs/ISAtoRDFontology.jpg)
The ISA ontology we constructed is a much simpler and much less descriptive alternative to the existing isaterms, starting with the fact that it is only described in RDF. This graph contains the maf-file that we need for mass spectrometry and also provides a way to directly link these maf files to chebi. As it is only a partial ontological representation of the ISA file format, there is no planned long-term use, it just provides a conceptual way of linking Metabolights mass spectrometry experiments (specifically the metabolites used) to Chebi.

The design of the resource is to use the local ISA ontology, but allows to swap to use the ontological specification to the isaterms ontology at a later stage.
