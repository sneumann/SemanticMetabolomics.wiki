#### Metabolights resource
The ISATab-converted RDFified Metabolights Sandbox resource describes the ISA-files from [metabolights](http://www.ebi.ac.uk/metabolights/) ontologically, courtesy of [The European Bioinformatics Institute(EBI)](http://www.ebi.ac.uk/), [The European Molecular Biology Laboratory(EMBL)](http://www.embl.org/) and [The University of Oxford](http://www.ox.ac.uk/).

##### Description of ISAtab files
The ISAtab-file format is a file-format consisting of three basic layers of information:

1. Investigation file: A metadata file that describes the overall project and/or the high-level context of the experiments in the studies and assays.

2. Study files: A file that describes a specific context of research. Must be assigned to an investigation file.

3. Assay files: Files that describe analytical measurements in context of their assigned study.

Since this project mainly handles mass spectrometry experiments, there is another type of file that is not described in the base ISAtab specification, but is endorsed by the team behind isatools: .maf(metabolite assignment files) These files contain assay data specific to mass spectrometry experiments. 

A more in-depth explanation of the ISA file format can be found on the isatab site: http://isatab.sourceforge.net/format.html

##### Local ISA Ontology
The ISA ontology we constructed is a much simpler and much less descriptive alternative to the existing isaterms model, starting with the fact that it is only described in RDF, omitting the OWL-DL layer. This graph contains a specification for the .maf-file that we need for mass spectrometry and also provides a way to directly link these maf files to ChEBI. As it is only a partial ontological representation of the ISA file format, there is no planned long-term use, it just provides a conceptual way of linking Metabolights mass spectrometry experiments (specifically the metabolites used) to ChEBI.

The design of the resource is to use the local ISA ontology, but allows to swap to use the ontological specification to the isaterms ontology at a later stage.

![ISA graph](https://raw.githubusercontent.com/sneumann/SemanticMetabolomics/master/docs/ISAtoRDFontology.jpg)
