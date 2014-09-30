#Semantic Metabolomics

Welcome to the wiki!

This wiki is a hub containing supplemental information about the mass spectrometry ontology mbco, which currently contains a proof-of-concept RDFication of MassBank records.

Contents:


<ol start="0">
  <li>
    <a href="https://github.com/sneumann/SemanticMetabolomics/wiki#scope-of-this-wiki"> 
      Scope of this wiki  
    </a>
    <ol type = "1">
      <li>
        <a href="https://github.com/sneumann/SemanticMetabolomics/wiki#overall-set-up"> Overall set-up </a>
      </li>
    </ol>
  </li>
</ol>
1. [Core model](https://github.com/sneumann/SemanticMetabolomics/wiki#core-model)
  1. [MassBank](https://github.com/sneumann/SemanticMetabolomics/wiki#massbank)
  1. [Metabolights](https://github.com/sneumann/SemanticMetabolomics/wiki#metabolights)
  1. [Chebi](https://github.com/sneumann/SemanticMetabolomics/wiki#chebi)
  1. [SPARQL-Endpoint](https://github.com/sneumann/SemanticMetabolomics/wiki#sparql-endpoint)
2. [Supplemental material](https://github.com/sneumann/SemanticMetabolomics/wiki#supplemental-material)

##Scope of this wiki
This wiki captures the basic setup for a prototypic RDF resource mirroring essential MassBank data along the Semantic Web and LOD data paradigm. First focusing on mass spectrometry use cases, it can later serve as a test case for wider i.e. COSMOS efforts towards a semantic web of metabolomics data resources. The production version hence later needs to be reimplemented in a more decentralized way and will be expandede.g. to fulfill the requirements of the NMR world as well, i.e. by linking to HMDB data.

####Overall set-up
We here describe an initial experimental RDF dump of Massbank core data. It was generated in a centralized local approach via makefiles that autoconvert selected MassBank parts into one large RDF triple store. Semantic Web best practices were followed along the sources provided below. We were in particular guided by the Bio2RDF community and the RDF resources available at the EBI

##Core model

In concept, this project consists mainly of four parts:

1. The RDFication of MassBank
2. The RDFication of Metabolights
3. The interlinking of the aforementioned resources using Bio2RDF Chebi
4. Setting up a SPARQL-Endpoint using [Virtuoso](http://virtuoso.openlinksw.com/)

####MassBank

For a current state of MassBank interlinking, visit the [RDF MassBank](https://github.com/sneumann/SemanticMetabolomics/wiki/RDF-MassBank-Resource-Module) wikipage.

####Metabolights

####Chebi

####SPARQL-Endpoint


##Supplemental material

####Competency Questions
We currently have a list of [competency questions](https://github.com/sneumann/SemanticMetabolomics/wiki/Competency-Questions) in this wiki, which are being worked on.

Furthermore we have the first proposed draft of the [mb:record-entity](https://github.com/sneumann/SemanticMetabolomics/wiki/mb:record-Entity)

A list of [Helpful links](http://www.listnerd.com/list/best-life-science-sparql-endpoint-off-all-time) has also been added.

**Resources we intend to interlink**

1. MassBank: Own dump

1. Metabolights:

1. Chebi: Accessible via NCBO SPARQL endpoint(on http://sparql.bioontology.org/ it is <http://bioportal.bioontology.org/ontologies/47013>) or Bio2RDF ?

...




**General Workflow for creating linked Data resources:** (add subheaders)

Define Use case: Determines scope

Define Competency Questions
...


**Literature References:**
 ... add

**Export Github Wiki as PDF / Latex / OpenOffice**

  http://stackoverflow.com/questions/18759738/effortless-export-from-github-wiki

