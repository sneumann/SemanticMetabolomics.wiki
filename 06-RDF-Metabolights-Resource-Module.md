![ISA graph](https://raw.githubusercontent.com/sneumann/SemanticMetabolomics/master/docs/ISAtoRDFontology.jpg)

# Metabolights resource
This resource describes the ISA-files from [metabolights](http://www.ebi.ac.uk/metabolights/) ontologically.
[...]

# ISA files
To be added...

# Local ISA graph and isaterms

The ISA graph we constructed is a much simpler alternative to the existing [isaterms](http://newt.oerc.ox.ac.uk/isaterms/). This graph actually contains the maf-file that we need for mass spectrometry experiments.

# isaterms

The intention was to use the isaterms ontology to describe ISA-files, but some currently occurring problems hinder us from correctly using the existing ontology.
In it's current form, the isaterms.owl are unusable for people not involved in the project. The purl links described in the file lead to nowhere. The lack of a human-readable documentation would make all ontological assignments created from ISA-files guesswork and since [linkedISA](http://isa-tools.github.io/linkedISA/) is still designated on the [isa-tools site](http://www.isa-tools.org) as alpha 0.0.1, we also can't use that part of the [ISA software suite](http://www.isa-tools.org/software-suite/) to create examples and infer the intended usage by looking at datasets created by the program. It seems that this part of the project is currently only usable from a software version that hasn't been released yet or is only usable with hard coding java to use the functions contained within linkedISA. The java functions to extract ontologies from ISA seem to be complete, but sadly there is no viable way (except for trial and error) to access these correctly.

We will, however, try as best as we can to keep the isaterms ontology in mind when using our local ontology, this is why we only use a very simple proof-of-concept ontology. Adjusting the ontological specification to the isaterms ontology should not pose a problem, especially when linkedISA will be in a useable state for nondevelopers.


