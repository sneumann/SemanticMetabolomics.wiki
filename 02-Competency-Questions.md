We have collected a set of competency questions:

**Current questions**:

1. Select all MassBank records about ChEBI compounds

1. Select all Metabolights studies which mention a metabolite for which there is a MassBank record

1. Select all compounds from Metabolights, which are mentioned for Brassicacae species

**Future questions**:

1. Select all compounds from Metabolights, with has_role insecticide (CHEBI:24852)

1. Select all MassBank records for Molecules that interact with Protein/Enzyme X (using e.g. http://stitch.embl.de/ )? Using the Stitch sparql endpoint would allow to connect metabolomics with Proteomics.

1. Select all MassBank records of stuff measured in e.g. Germany, Europe or Switzerland. This will require annotation of the records with the gazetteer (http://bioportal.bioontology.org/ontologies/GAZ/) ontology
terms, and a selection of everything that is "located_in" Germany (http://www.ebi.ac.uk/ontology-lookup/browse.do?ontName=GAZ&termId=GAZ:00002646&termName=Germany) or "located_in" Switzerland (http://www.ebi.ac.uk/ontology-lookup/?termId=GAZ%3A00002941). This is very similar to the NCBI taxonomy query for all brassicacae. Swiss queries could cover multiple locations with samples collected from e.g. different cantons.

**Example queries**

***regarding to competency questions***


Select all MassBank records about ChEBI compounds:
`    ### All records with respective chebi links`
    `PREFIX mbco: <http://www.ipb-halle.de/ontology/mbco#>`
    `SELECT ?r ?l`
    `WHERE{`
     `?r a mbco:record.`
     `?r mbco:describes ?a.`
     `?a mbco:has_output ?s.`
     `?s mbco:identifies ?c.`
     `?c mbco:chebi_link ?l.`
    `}`
