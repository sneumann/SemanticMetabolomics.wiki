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
2. [Generalized Workflow of creating an rdf-Resource] (https://github.com/sneumann/SemanticMetabolomics/wiki#generalized-workflow-of-creating-an-rdf-resource)
3. [Supplemental material](https://github.com/sneumann/SemanticMetabolomics/wiki#supplemental-material)
  1. [Links and Tools](https://github.com/sneumann/SemanticMetabolomics/wiki#links-and-tools)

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

The RDFication of Metabolights is in an advanced state and will be added to the internal SPARQL-Endpoint in the course of the next week (proof-of-concept data sample)
When this is done we will add more information.

####Chebi
As Chebi is used as an interlinking tool, the first requirement would be to have data samples of databases to interlink - meaning, that this (like Metabolights) will be added shortly.

####SPARQL-Endpoint
As the SPARQL-Endpoint depends on data, this will be expanded greatly.
The current idea is to create a simplified query interface with examples, like the [Chembl-Endpoint](https://www.ebi.ac.uk/rdf/services/chembl/sparql)

##Generalized workflow of creating an rdf Resource
Abstracted (general) workflow for creating linked Data resources: (add subheaders, make it a conditional graph?)
(inspired from http://www.w3.org/2001/sw/hcls/notes/hcls-rdf-guide/ )

* Review external existing RDF resources to re-use and integrate with
* Define Use case: Determines scope
* Define Competency Questions: Defines domain dependent content links
* Select the data sources or portions thereof to be converted to RDF in the case where re-use is no option..
* Identify the items of interest in your domain, the things whose properties and relationships we want to describe
* Agree on which items should be URI and which stay literals, e.g. float or string values
* Identify persistent HTTP URIs for information & non-information resources (use hashed URIs here)
* Choose your robust namespace
* Use http://identifiers.org/ 
* Agree on Mime types you want to provide for HTTP content-negotiated additional representations presented upon dereferencing the URI, e.g. HTML in addition to RDF/XML
* Generate RDF model
* First sketch handwritten graph models for all modules/namespaces envisioned,  with links/edges between resources needed to answer CQs
* Add core predicates/edges/relations
incl inverses/backlinks, and NS where to take them from
* Add a 3-node-spanning link along multiple namespaces, i.e. to show nested queries & how URIs are used as primary key to pass information along
* List of what essential literals in resource modules can become robust URIs
* Must be translatable with high confidence (e.g. SpeciesLabel=”brassicaceae” → NCITax:ID723345
* URI examples in accordance to ID.org (dereferenceable via content negotiation) for all key nodes/predicates in all NS modules existing ones AND own ones (get server name here for HTTP url to serve own NS)
* To align ChemicalIDs use https://www.ebi.ac.uk/unichem/ 
* Generate ontology defining the formal semantics of the RDF model.
* Generate example RDF triples  in turtle or RDF/XML syntax and along the CQ scope, i.e.
  1. using own NS-URI (Massbank) to literal (e.g. Mass value as float?)
  2. using own NS-URI (Massbank) to own NS-URI (Massbank)
  3. using own NS-URI (Massbank) to established external resource URI (e.g. Chebi from BioToRDF or Bioportal)
* Publish the RDF data as Linked Data or through SPARQL endpoint E.g. set up Virtuoso server with endpoint & configure it.
* Agree on Information from different sources that merges in naturally & allows synergistic insights (context enrichment)
* Set RDF links between data from different external sources
* Create Semantic Web applications using the published data.
* Add example SPARQL queries along use cases in a) human readable form and b) in annotated SPARQL, e.g. turtle syntax
* Queries should  leverage on the example triples store and document accompanying result data sets.
* Build and add query library
* Write Documentation
+ Make your LOD known with sem web crawlers/tools/Websites


##Supplemental material

####Competency Questions
We currently have a list of [competency questions](https://github.com/sneumann/SemanticMetabolomics/wiki/Competency-Questions) in this wiki, which are being worked on.

####Links and Tools
General:
http://semanticweb.org/wiki/Tools 
http://www.w3.org/wiki/SemanticWebTools 
http://wifo5-03.informatik.uni-mannheim.de/latc/toollibrary/ 
http://haystack.csail.mit.edu/ 

RDFizers:
http://simile.mit.edu/wiki/RDFizers

From XML & XHTML to RDF:
GRDDL - Gleaning Resource Descriptions from Dialects of Languages. A mechanism for getting RDF data out of XML and XHTML documents using explicitly associated transformation algorithms, typically represented in XSLT. 

Semantic Web Search Engines:
http://www.w3.org/wiki/TaskForces/CommunityProjects/LinkingOpenData/SemanticWebSearchEngines 

Open Linked Data Browsers:
http://www.w3.org/wiki/TaskForces/CommunityProjects/LinkingOpenData/SemWebClients 
http://notes.3kbo.com/linked-data-browsers
http://sites.tufts.edu/liam/2014/03/22/browsers/ 
http://ode.openlinksw.com/
http://munkapad.sztaki.hu/lodmilla/
http://simile.mit.edu/wiki/Piggy_Bank

Validators:
RDF Validator:
http://www.w3.org/RDF/Validator/
LOD Validators:
VAPOUR: http://validator.linkeddata.org/vapour
Checks whether semantic web data is correctly published according to the current best practices, as defined by the Linked Data principles, the Best Practice Recipes and the Cool URIs. 

####Literature References:
http://tomheath.com/papers/bizer-heath-berners-lee-ijswis-linked-data.pdf

Erwin Folmer, Paul Oude Luttighuis and Jos van Hillegersberg: [Do semantic standards lack quality? A survey among 34 semantic standards.](http://link.springer.com/article/10.1007%2Fs12525-011-0058-y) Electronic Markets. Volume 21, Number 2 (2011), 99-111. DOI: 10.1007/s12525-011-0058-y.

##Export Github Wiki as PDF / Latex / OpenOffice**

  http://stackoverflow.com/questions/18759738/effortless-export-from-github-wiki

