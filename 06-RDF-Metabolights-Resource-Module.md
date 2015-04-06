# Metabolights resource
This resource describes the ISA-files from [metabolights](http://www.ebi.ac.uk/metabolights/) ontologically, courtesy of [The European Bioinformatics Institute](http://www.ebi.ac.uk/) and [The European Molecular Biology Laboratory](http://www.embl.org/)

## Description of ISA files
To be added...

## Isaterms
The intention was to extend the [isaterms](http://newt.oerc.ox.ac.uk/isaterms/) ontology to describe metabolite assignment files additionally to the standard ISA-files, but some currently occurring problems hinder us from correctly using the existing ontology.
In it's present form, the isaterms.owl are sadly unusable for people not involved in the project. The purl links described in the file lead to nowhere. The lack of a human-readable documentation would make all ontological assignments created from ISA-files guesswork and since [linkedISA](http://isa-tools.github.io/linkedISA/) is still designated on the [isa-tools site](http://www.isa-tools.org) as alpha 0.0.1, we also can't use that part of the [ISA software suite](http://www.isa-tools.org/software-suite/) to create examples and infer the intended usage by looking at datasets created by the program. It seems that this part of the project is currently only usable from a software version that hasn't been released yet or is only usable with hard coding java to use the functions contained within linkedISA. The java functions to extract ontologies from ISA seem to be complete, but sadly there is no viable way (except for trial and error) to access these correctly. We tried writing java functions that use the structures given in linkedISA, but to no avail.

We will, however, try as best as we can to keep the isaterms ontology in mind when using a local ontology, this is why we only have a very simple proof-of-concept ontology. Adjusting the ontological specification to the isaterms ontology should not pose a problem, especially when linkedISA will be in a useable state for nondevelopers.


## Local ISA Ontology
![ISA graph](https://raw.githubusercontent.com/sneumann/SemanticMetabolomics/master/docs/ISAtoRDFontology.jpg)
The ISA ontology we constructed is a much simpler and much less descriptive alternative to the existing isaterms, starting with the fact that it is only described in RDF. This graph contains the maf-file that we need for mass spectrometry and also provides a way to directly link these maf files to chebi. As it is only a superficial ontological representation of the ISA file format, there is no actual intended definite use, it just provides a conceptual way of linking Metabolights mass spectrometry experiments (specifically the metabolites used) to Chebi.