---
layout: post
title: Semantic Farm and Bioregistry Updates - November 15th, 2026
date: 2026-11-15 10:40:00 +0100
author: Charles Tapley Hoyt
tags:
  - NFDI
  - NFDI4Chem
  - Bioregistry
  - Semantic Farm
  - WikiPathways
  - PubChem
---

This week saw the addition of 28 new records, update of 80 records, and addition
of one new collection to the [Semantic Farm](https://semantic.farm) and the
[Bioregistry](https://bioregistry.io), many motivated by the
[WikiPathways](https://www.wikipathways.org) project and contributed by
[Javier Millán Acosta](https://github.com/jmillanacosta).

## New Records

Of the 28 new records were added, several were follow-ups to last week's
updates on the Ontologies4Chem conference, including the addition of 17 records
for components of
[PubChem's RDF](https://pubchem.ncbi.nlm.nih.gov/docs/rdf-uri).
The Semantic Farm/Bioregistry also received three external
contributions:

1. the [Cleavage Atlas](https://semantic.farm/cleavageatlas) by
   [Rens de Groot](https://github.com/rensdg-code)
2. [Digital Identity Optimization and Ontology of Digital Identity Reference Vocabulary](https://semantic.farm/dio-odi)
   by [Daniel Beránek](https://github.com/dan-beranek)
3. [ChEMBL Assay](https://semantic.farm/chembl.assay) by
   [Javier Millán Acosta](https://github.com/jmillanacosta).

The [Clinical Metadata Exploration Ontology (CMEO)](https://semantic.farm/cmeo)
was accepted in the OBO Foundry and was automatically added by the weekly update
workflow.

| Prefix                                                                   | Name                                                                                |
|--------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| [chembl.assay](https://semantic.farm/chembl.assay)                       | ChEMBL assay                                                                        |
| [cleavageatlas](https://semantic.farm/cleavageatlas)                     | Cleavage Atlas                                                                      |
| [CMEO](https://semantic.farm/cmeo)                                       | Clinical Metadata Exploration Ontology                                              |
| [dio-odi](https://semantic.farm/dio-odi)                                 | Digital Identity Optimization and Ontology of Digital Identity Reference Vocabulary |
| [formats](https://semantic.farm/formats)                                 | File Formats                                                                        |
| [iochem](https://semantic.farm/iochem)                                   | ioChem-BD Schema                                                                    |
| [math](https://semantic.farm/math)                                       | Math Vocabulary                                                                     |
| [ofbo](https://semantic.farm/ofbo)                                       | Organic Flow Battery Ontology                                                       |
| [ontoiochem](https://semantic.farm/ontoiochem)                           | OntoIochem Core Ontology                                                            |
| [pubchem.anatomy](https://semantic.farm/pubchem.anatomy)                 | PubChem anatomy                                                                     |
| [pubchem.author](https://semantic.farm/pubchem.author)                   | PubChem author                                                                      |
| [pubchem.conserveddomain](https://semantic.farm/pubchem.conserveddomain) | PubChem conserved domain                                                            |
| [pubchem.cooccurrence](https://semantic.farm/pubchem.cooccurrence)       | PubChem co-occurrence                                                               |
| [pubchem.descriptor](https://semantic.farm/pubchem.descriptor)           | PubChem descriptor                                                                  |
| [pubchem.disease](https://semantic.farm/pubchem.disease)                 | PubChem disease                                                                     |
| [pubchem.endpoint](https://semantic.farm/pubchem.endpoint)               | PubChem endpoint                                                                    |
| [pubchem.grant](https://semantic.farm/pubchem.grant)                     | PubChem grant                                                                       |
| [pubchem.journal](https://semantic.farm/pubchem.journal)                 | PubChem journal                                                                     |
| [pubchem.measuregroup](https://semantic.farm/pubchem.measuregroup)       | PubChem measure group                                                               |
| [pubchem.nbr](https://semantic.farm/pubchem.nbr)                         | PubChem neighbor                                                                    |
| [pubchem.organization](https://semantic.farm/pubchem.organization)       | PubChem organization                                                                |
| [pubchem.pathway](https://semantic.farm/pubchem.pathway)                 | PubChem pathway                                                                     |
| [pubchem.protein](https://semantic.farm/pubchem.protein)                 | PubChem protein                                                                     |
| [pubchem.reference](https://semantic.farm/pubchem.reference)             | PubChem reference                                                                   |
| [pubchem.source](https://semantic.farm/pubchem.source)                   | PubChem source                                                                      |
| [pubchem.synonym](https://semantic.farm/pubchem.synonym)                 | PubChem synonym                                                                     |
| [sabdab](https://semantic.farm/sabdab)                                   | Structural Antibody Database                                                        |
| [stat](https://semantic.farm/stat)                                       | POSIX Statistics Operations                                                         |

## Updated Records

This week, 80 records were updated as a combination of manual contributions and
alignment with 30+ external registries.

A key highlight was the 11 improvements submitted by
[Javier Millán Acosta](https://github.com/jmillanacosta) on behalf of the
[WikiPathways](https://www.wikipathways.org) project that added additional
providers to several resources for chemicals, reactions, proteins, and cells
relevant for annotating pathways in WikiPathways that appear in its RDF and can
be queried
[by SPARQL](https://sparql.wikipathways.org).

Of these, several included the addition of _RDF URI format_ strings, which
encode how a local unique identifier from a resource should be encoded as a URI
in RDF, versus a regular _URI format_ string, which is used for resolution to a
human-readable webpage. Some of these additions were _providers_, which are
third party URIs which can be used to get information about an entity. For
example, Javier added the RDF URI format in PubChem for
[NCBI Taxonomy (ncbitaxon)](https://semantic.farm/ncbitaxon).

| Prefix                                                                 | Name                                                                        |
|------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| [asmo](https://semantic.farm/asmo)                                     | Atomistic Simulation Methods Ontology                                       |
| [atc](https://semantic.farm/atc)                                       | Anatomical Therapeutic Chemical Classification System                       |
| [bcio](https://semantic.farm/bcio)                                     | The Behaviour Change Intervention Ontology                                  |
| [building](https://semantic.farm/building)                             | Building Ontology                                                           |
| [cdco](https://semantic.farm/cdco)                                     | Crystallographic Defect Core Ontology                                       |
| [CHEBI](https://semantic.farm/chebi)                                   | Chemical Entities of Biological Interest                                    |
| [chembl.cell](https://semantic.farm/chembl.cell)                       | ChEMBL database of bioactive drug-like small molecules - Cell lines section |
| [chemspider](https://semantic.farm/chemspider)                         | ChemSpider                                                                  |
| [CHMO](https://semantic.farm/chmo)                                     | Chemical Methods Ontology                                                   |
| [CHR](https://semantic.farm/chr)                                       | Chromosome Ontology                                                         |
| [CiTO](https://semantic.farm/cito)                                     | Citation Typing Ontology                                                    |
| [climoo.plastico](https://semantic.farm/climoo.plastico)               | ClimOO - Plastic Ontology                                                   |
| [climoo.sdc2](https://semantic.farm/climoo.sdc2)                       | ClimOO - Sustainable Development and Climate Ontology                       |
| [dbpedia.property](https://semantic.farm/dbpedia.property)             | DBPedia Property                                                            |
| [EC](https://semantic.farm/ec)                                         | Enzyme Nomenclature                                                         |
| [edam](https://semantic.farm/edam)                                     | EDAM Ontology                                                               |
| [edm.fibo](https://semantic.farm/edm.fibo)                             | Financial Industry Business Ontology                                        |
| [EFO](https://semantic.farm/efo)                                       | Experimental Factor Ontology                                                |
| [emmo](https://semantic.farm/emmo)                                     | Elementary Multiperspective Material Ontology                               |
| [EMRO](https://semantic.farm/emro)                                     | Emotion Response Ontology                                                   |
| [ENVO](https://semantic.farm/envo)                                     | Environment Ontology                                                        |
| [fabio](https://semantic.farm/fabio)                                   | The FRBR-aligned Bibliographic Ontology                                     |
| [FLOPO](https://semantic.farm/flopo)                                   | Flora Phenotype Ontology                                                    |
| [geosparql](https://semantic.farm/geosparql)                           | GeoSPARQL                                                                   |
| [geosparql.function](https://semantic.farm/geosparql.function)         | GeoSPARQL Function                                                          |
| [geosparql.rule](https://semantic.farm/geosparql.rule)                 | GeoSPARQL Rule                                                              |
| [google.patent](https://semantic.farm/google.patent)                   | Google Patents                                                              |
| [inchikey](https://semantic.farm/inchikey)                             | InChIKey                                                                    |
| [iofcore](https://semantic.farm/iofcore)                               | Industrial Ontology Foundry (IOF) Core Ontology                             |
| [kpio](https://semantic.farm/kpio)                                     | Key Performance Indicator ontology                                          |
| [lipidmaps](https://semantic.farm/lipidmaps)                           | LIPID MAPS                                                                  |
| [m4i](https://semantic.farm/m4i)                                       | Metadata4Ing                                                                |
| [mathmoddb](https://semantic.farm/mathmoddb)                           | MathModDB Ontology and Knowledge Graph for Mathematical Models              |
| [mirbase.mature](https://semantic.farm/mirbase.mature)                 | miRBase mature miRNA                                                        |
| [MMO](https://semantic.farm/mmo)                                       | Measurement method ontology                                                 |
| [MOD](https://semantic.farm/mod)                                       | PSI-MOD Protein Modifications Ontology                                      |
| [MOLSIM](https://semantic.farm/molsim)                                 | Molecular Simulation Ontology                                               |
| [MS](https://semantic.farm/ms)                                         | Mass spectrometry ontology                                                  |
| [ncbibook](https://semantic.farm/ncbibook)                             | NCBI Bookshelf                                                              |
| [NCBIGene](https://semantic.farm/ncbigene)                             | NCBI Gene                                                                   |
| [NCBITaxon](https://semantic.farm/ncbitaxon)                           | NCBI Taxonomy                                                               |
| [oboe](https://semantic.farm/oboe)                                     | The Extensible Observation Ontology                                         |
| [OEO](https://semantic.farm/oeo)                                       | Open Energy Ontology                                                        |
| [PATO](https://semantic.farm/pato)                                     | Phenotype And Trait Ontology                                                |
| [physh](https://semantic.farm/physh)                                   | Physics Subject Headings                                                    |
| [pmdco](https://semantic.farm/pmdco)                                   | Platform Material Digital Core Ontology                                     |
| [pride](https://semantic.farm/pride)                                   | Proteomics Identification Database Ontology                                 |
| [prima](https://semantic.farm/prima)                                   | Provenance Information for Materials Science Ontology                       |
| [pubchem.bioassay](https://semantic.farm/pubchem.bioassay)             | PubChem bioassay                                                            |
| [pubchem.cell](https://semantic.farm/pubchem.cell)                     | PubChem cell line                                                           |
| [pubchem.classification](https://semantic.farm/pubchem.classification) | PubChem classification                                                      |
| [pubchem.element](https://semantic.farm/pubchem.element)               | PubChem element                                                             |
| [pubchem.substance](https://semantic.farm/pubchem.substance)           | PubChem substance                                                           |
| [pubchem.vocabulary](https://semantic.farm/pubchem.vocabulary)         | PubChem Vocabulary                                                          |
| [pubmed](https://semantic.farm/pubmed)                                 | PubMed                                                                      |
| [rfam](https://semantic.farm/rfam)                                     | RNA family database                                                         |
| [rhea](https://semantic.farm/rhea)                                     | Rhea reaction                                                               |
| [RXNO](https://semantic.farm/rxno)                                     | Name Reaction Ontology                                                      |
| [scretf](https://semantic.farm/scretf)                                 | ScerTF                                                                      |
| [SIO](https://semantic.farm/sio)                                       | Semanticscience Integrated Ontology                                         |
| [SLM](https://semantic.farm/slm)                                       | SwissLipid                                                                  |
| [sre.cpo](https://semantic.farm/sre.cpo)                               | Chemical Process Ontology                                                   |
| [sre.hlo](https://semantic.farm/sre.hlo)                               | Higher Level Ontology                                                       |
| [tib.io](https://semantic.farm/tib.io)                                 | Information Objects Ontology                                                |
| [tib.lis](https://semantic.farm/tib.lis)                               | Industrial Data Ontology                                                    |
| [tib.mat](https://semantic.farm/tib.mat)                               | Material properties ontology                                                |
| [tib.mdo](https://semantic.farm/tib.mdo)                               | Materials Design Ontology                                                   |
| [tib.mt](https://semantic.farm/tib.mt)                                 | Mobility Theme                                                              |
| [time](https://semantic.farm/time)                                     | Time Ontology in OWL                                                        |
| [TTO](https://semantic.farm/tto)                                       | Teleost taxonomy ontology                                                   |
| [UBERON](https://semantic.farm/uberon)                                 | Uber Anatomy Ontology                                                       |
| [uniprot](https://semantic.farm/uniprot)                               | UniProt Protein                                                             |
| [uniref](https://semantic.farm/uniref)                                 | UniRef                                                                      |
| [UO](https://semantic.farm/uo)                                         | Units of measurement ontology                                               |
| [UPA](https://semantic.farm/upa)                                       | Unipathway                                                                  |
| [vcard](https://semantic.farm/vcard)                                   | Virtual Contact File                                                        |
| [voc4cat](https://semantic.farm/voc4cat)                               | A vocabulary for the catalysis disciplines                                  |
| [VT](https://semantic.farm/vt)                                         | Vertebrate trait ontology                                                   |
| [XAO](https://semantic.farm/xao)                                       | Xenopus Anatomy Ontology                                                    |
| [ZP](https://semantic.farm/zp)                                         | Zebrafish Phenotype Ontology                                                |

## New Collections

Finally, I implemented a workflow for constructing a Semantic Farm/Bioregistry
[collection](https://semantic.farm/collection/) from a SPARQL endpoint that
encodes its prefix definitions using [SHACL](https://semantic.farm/shacl) in
[#2205](https://github.com/biopragmatics/bioregistry/issues/2205). I used this
to construct a collection for
[WikiPathways (0000048)](https://semantic.farm/collection/0000048) which
reflects many of the additions and updates from this week. Javier also suggested
I could apply this same workflow to Rhea, AOP Wiki, and other resources that
make SPARQL endpoints available.
