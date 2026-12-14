---
layout: post
title: Highlights from the 3rd Base4NFDI User Conference
date: 2026-12-14 13:59:00 +0100
author: Charles Tapley Hoyt
tags:
  - NFDI
  - Base4NFDI
---

I recently attended the
[3<sup>rd</sup> Base4NFDI User Conference](https://events.gwdg.de/event/1337) at
the Stadtbibliothek in Berlin from November 24-25<sup>th</sup>, 2026 on behalf
of [NFDI4Chem](https://nfdi4chem.de) and the
[NFDI Section Metadata Working Group on Ontology Harmonization and Mapping](https://github.com/nfdi-de/section-metadata-wg-onto/)
where I presented a poster about the [Semantic Farm](https://semantic.farm) and
an organization-wide strategy for identifiers and semantic interoperability.
This post highlights the poster, some of the interesting discussions I had in
Berlin, and some of the ideas for follow-up.

## Background on the Semantic Farm

The [Semantic Farm](https://semantic.farm) is a registry and set of tools to
support semantic interoperability, data integration, and FAIR data. This means
it's a:

1. Registry - collection of ontologies, controlled vocabularies, databases,
   schemas, and their associated metadata
2. Metaregistry - maps between 30+ external registries
3. Resolver - converts between CURIEs and URIs, and redirects to human-readable
   webpages
4. Open - open code, open data, and open infrastructure enables anyone to
   suggest improvements (see
   [repository](https://github.com/biopragmatics/bioregistry))
5. Community-oriented - governed by well-defined contribution guidelines, code
   of conduct, and project governance
6. Domain Agnostic - evolution of the [Bioregistry](https://bioregistry.io)
   project past biology domain

## Poster Presentation

I presented a poster
[Operationalizing identifier interoperability across the NFDI with the Semantic Farm](https://doi.org/10.5281/zenodo.24449850)
on behalf of
[NFDI Section Metadata Working Group on Ontology Harmonization and Mapping](https://github.com/nfdi-de/section-metadata-wg-onto/).
It highlighted three things:

1. The need for standardized prefixes, CURIEs, and URIs to support semantic
   interoperability across organizations within the NFDI
2. Recent developments of the Semantic Farm to achieve goals of the Working
   Group
3. Existing usages of the Semantic Farm in base services and several prospective
   use cases

![](/img/3rd-base4nfdi-poster.jpg)

### NFDI Section Metadata Usage

The Semantic Farm is now the primary deliverable for the working group's
_Objective E - NFDI's Used Terminologies_ (see
[website](https://nfdi-de.github.io/section-metadata-wg-onto/objective/E/) and
[current discussions](https://github.com/nfdi-de/section-metadata-wg-onto/issues?q=is%3Aissue+state%3Aopen+label%3A%22NFDI%E2%80%99s+Used+Terminologies%22)).
We captured the collections of ontologies (and related terminology artifacts)
used across each thematic NFDI consortium in collaboration with consortium
members and made them available through an NFDI-specific dashboard in the
Semantic Farm itself at <https://semantic.farm/nfdi> (rejuvenating the working
group's initial efforts from 2023). Next, we will use these collections to
perform
[more comprehensive analyses](https://github.com/nfdi-de/section-metadata-wg-onto/issues/85)
of which formats, modeling paradigms, and upper-level ontologies are used across
consortia as well as where thematic overlaps occur.

### Base4NFDI Existing Integrations

The Semantic Farm has already been integrated in the
[TS4NFDI](https://base4nfdi.de/projects/ts4nfdi) terminology service in several
ways. First, TS4NFDI uses both the flagship instance of the
[Ontology Lookup Service](https://www.ebi.ac.uk/ols4/) (hosted by the European
Bioinformatics Institute) and the
[TIB Terminology Service](https://terminology.tib.eu/ts/) instance, which both
use the Semantic Farm for URI compression, CURIE expansion, and generation of
web links for database cross-references. Second, the TS4NFDI uses the Semantic
Farm's API to look up metadata about the resources it indexes as well as
collections that it reuses. There are many other opportunities for integration -
at meetings like this, I get to talk to Roman Baum in person (which is funny,
because we both sit in Bonn and see each other more often while traveling). For
example, I prepared an API earlier this year for Susanne Arndt to ingest
collections out of the Semantic Farm and prepare metadata for ingesting new
resources into the TS4NFDI terminology service - therefore reducing the burden
on the TIB team to maintain their own metadata in parallel that is already more
comprehensive in the Semantic Farm.

### Base4NFDI Integration Opportunities

There are several opportunities for the integration of the Semantic Farm for
other base services to bolster semantic interoperability (both from a technical
and philosophical perspective) such as
[DMP4NFDI](https://base4nfdi.de/projects/dmp4nfdi),
[PID4NFDI](https://base4nfdi.de/projects/pid4nfdi),
and [KGI4NFDI](https://base4nfdi.de/projects/kgi4nfdi).

#### DMP4NFDI

While data management
plans (DMPs) are becoming a more frequent nominal requirement from many European
funding agencies like the DFG, in practice, researchers writing grants do not
yet know how to effectively manage data nor write a data management plan. This
is a complex problem that the Semantic Farm can help alleviate to a small degree
by supporting researchers in finding the correct ontologies and controlled
vocabularies for annotating their data and the correct repositories for
depositing their data (when applicable). Some journals, such as the
[Open Research Europe (ORE)](https://ore.eu), also provide similar
[guidelines](https://zenodo.org/records/13919643/files/ANNEX%201%20-%20Inventory%20of%20identified%20trusted%20repositories.xlsx?download=1),
but in an _ad hoc_ way. I envision the Semantic Farm can be a more structured
way to encode such guidelines _post-facto_ by
[creating a collection in the Semantic Farm](https://github.com/biopragmatics/bioregistry/issues/2131)
and eventually in a more proactive way where the Semantic Farm is a toolkit for
constructing these guides from the start, e.g., as part of tools and guidelines
developed by DMP4NFDI.

#### PID4NFDI

PID4NFDI only concerns itself with a very narrow set of popular semantic
spaces (e.g., DOI, ORCiD, ROR, Handles; see
[here](https://semantic.farm/collection/0000044)) and could benefit from the
Semantic Farm as a tool for communicating best practices for minting and
reusing (persistent) identifiers for _all_ data modalities. For example, when
referring to a protein, one should use a
[UniProt](https://semantic.farm/uniprot) identifier, not mint a new DOI.

I didn't have a chance to talk with the DMP4NFDI nor PID4NFDI folks at the
conference, but I did have a more substantial discussion with the KGI4NFDI folks
which I'll summarize in the next section. From my understanding, PID4NFDI won't
receive and extension to its Base4NFDI grant, so this could also lead to further
opportunities to consolidate efforts going forward.

## Concrete Outcome with KGI4NFDI

The poster summarized three scenarios where the semantics of various artifacts
can be checked for standardization against the Semantic Farm:

1. LinkML schemas can be checked to use correct CURIE prefixes and URI prefixes,
   see this [previous post]({% post_url
   2026/2026-01-06-bioregistry-linkml-validation %}).
2. Prefix maps in triple stores, such as the NFDI4Culture
   [Culture Knowledge Graph](https://nfdi4culture.de/services/details/culture-knowledge-graph.html),
   can be contextualized and checked for standard CURIE prefix usage, see this
   [previous post]({% post_url 2025/2025-09-11-nfdi4culture-prefix-validation
   %}).
3. Turtle (and other RDF) artifacts, such as those produced for SKOS
   vocabularies and knowledge graphs, can be validated similarly, see this
   [previous post]({% post_url 2025/2025-09-04-bioregistry-turtle-validation
   %}).

The poster the suggested that such workflows could be applied to the knowledge
graphs and SPARQL endpoints in the KGI4NFDI
[KGI Registry](https://kgi.services.base4nfdi.de/kg_registry/). I talked with
[Lozana Rossenova](https://github.com/lozanaross) and
[Daniel Viladrich Herrmannsdoerfer](https://github.com/danielviladrich) from the
KGI4NFDI team, and we were quickly able to adapt these ideas into a proposal for
a KGI4NFDI incubator to do the following:

1. Harden the workflow for checking prefix definitions in SHACL in a given
   SPARQL endpoint (see
   [blog post](https://cthoyt.com/2025/09/11/nfdi4culture-prefix-validation.html)
   on a workflow I previously developed and applied to the NFDI4Culture SPARQL
   endpoint). In some cases (e.g., Virtuoso services), there are other ways to
   get prefix definitions as well.
2. Apply the workflow to all SPARQL endpoints listed by the
   KGI4NFDI [KGI Registry](https://kgi.services.base4nfdi.de/kg_registry/)
3. Build a dashboard for results that can live inside KGI4NFDI which includes
   high-level indicators for standarization and includes the actionable feedback
   provided by the workflow, such that the KG creators can use the feedback to
   improve their KGs
4. Create documentation/training plans for KG creators on how to make their KGs
   fair/useful by standardizing CURIEs/URIs

We had further discussion on an issue on the Semantic Farm's
[issue tracker](https://github.com/biopragmatics/bioregistry/issues/2225) and
already created a tiny demo
<https://github.com/cthoyt/sparql-endpoint-assessment> to demonstrate how the
[KGI's (in-development) dashboard](https://kgi-monitor.portal.mardi4nfdi.de/endpoints)
could be extended.

## Needs of the Users

Given the nature of the Base4NFDI conference, the users of base services like
the Semantic Farm are often developers of base services themselves, developers
of user facing tools, and highly technical researchers. I want to highlight
three discussions I had with these kinds of people:

### MaRDI, MathModDB, and Plasma-O

[Aurela Shehu](https://github.com/AurelaShehu) (Weierstrass Institute for
Applied Analysis and Stochastics) presented on recent work from the
[Mathematical Research Data Initiative (MaRDI)](https://www.mardi4nfdi.de/)
consortium on [MathModDB](https://github.com/MaRDI4NFDI/MathModDB), a database
of mathematical models and formulae.

Her team was interested in curating entity mappings between terms in MathModDB
and the
[Plasma Ontology (PLSMO)](https://github.com/plasma-mds/plasma-ontology), a
domain-specific ontology for low-temperature plasma science and technology. They
had issues with Cocoda, so I suggested we try using the [SSSOM Curator] I
suggested we use [SSSOM Curator](https://github.com/cthoyt/sssom-curator) to
generate semantic mappings using lexical matching that can be curated in a
semi-automated workflow.

MathModDB was already in the Semantic Farm (and part of MaRDI's collection), but
I had to add PLSMO in
[biopragmatics/bioregistry#2243](https://github.com/biopragmatics/bioregistry/pull/2243).

Unfortunately, it turns out that MathModDB models many of its terms as
instances, and the OWLAPI/ROBOT tool refuses to handle them when outputting OBO
and OBO Graph JSON as part of the SSSOM Curator workflow (via PyOBO). This meant
I had to crete a custom workflow. Luckily, there were already some primitives
for extracting literals from RDF in the [SSSLM](https://github.com/cthoyt/ssslm)
package, but I had to make a few generalizations to improve the developer
experience in <https://github.com/cthoyt/ssslm/pull/48>. Yes, I recognize
there's a bit of acronym soup here. This is because I have built a highly
modular architecture for my semantic stack over the last ten years to support
exactly these kinds of situations you can see how they're all connected
[here](https://docs.google.com/drawings/d/e/2PACX-1vS3dvIX5EScSb9aIcjRmArJevZQEgKl2-mRbvcGwwmzAwyLUoBRltyKfTVYwsEMQOLMe3zHFxM3Ycfw/pub?w=2888&h=1722).

Ultimately, I prepared the script in
<https://gist.github.com/cthoyt/c729eb1199540409aaa1dec744f8c7a0> which showed
that MathModDB and PLSMO don't actually have any overlap. This is because PLSMO
mostly has text-based predicates, and MathModDB has information about constants
and equations appearing as entities. Aurela and I decided it might make more
sense to map MathModDB to QUDT and other resources that cover units (see
<https://semantic.farm/keyword/unit>) and will be follow-ing up for doign other
semantic mappings.

### Deutsche National Bibliothek

I talked with Thomas Bauer of the Deutsche National Bibliothek (DNB) about some
of his current pain points. The DBN constructs a knowledge graph from many
independent modules (maintained by different people) that can ultimately be
queried through [this SPARQL endpoint](https://sparql.dnb.de/). One of the pain
points is that the SPARQL endpoint isn't able to self-report which ontologies
and controlled vocabularies are used, therefore making it difficult for users to
know how to query it. The other issue is that some independent modules use
different identifier standards for the same entities from the same resources
(like using http vs https). Luckily, at the end of this discussion, Thomas was
pretty excited that the Semantic Farm can be used as an actionable standard
during the pre-processing phases of the DBN knowledge graph construction to make
it overall more consistent and usable.

### re3data

I discussed the
[Registry of Research Data Repositories (re3data)](https://www.re3data.org/)
with Matthias Lange - he made me aware that re3data is currently thinking about
implementing an identifier resolver in re3data that duplicates functionality in
the Semantic Farm. He wasn't aware of Semantic Farm, and luckily, identifier
resolver functionality can be directly reused and customized from Semantic Farm,
especially because Semantic Farm already maps its records to re3data (as well as
FAIRsharing, PathGuide, TogoID, and several other registries of databases). I am
already in contact with one of the co-leads for re3data, Robert Ulrich, through
our work together in the NFDI Section International Engagement Working Group
Landscaping, so we will have a follow-up on this soon.

In addition, Cord Wiljes gave a presentation at the conference regarding the
first NFDI Metadata Standard proposal which suggests that databases produced by
NFDI consortia and its members are registered in re3data. Given I've already
thought about the relationship between re3data records (which describe
databases) and Semantic Farm records (which describe semantic spaces), I
prepared a graphic that outlines what could be a companion NFDI Metadata
Standard around registered semantic spaces (e.g., that are induced by databases,
ontologies, schemas, etc.)

![](/img/semantic-farm-and-re3data.svg)

## Base4NFDI Service Support Track

While Base4NFDI has currently closed applications for funding for new base
services, they are experimenting with an alternate mechanism called the
[Service Support Track](https://base4nfdi.de/process/service-support-track)
which will not give funding for development nor maintenance, but can instead
support services in running trainings, events, etc.

Given the high focus on software development excellence, governance, and
sustainability from the beginning, the Semantic Farm effectively does not need
any budget to continue existing (besides a few Euros per month for hosting
costs, soon to be taken care of in-kind by my department at RWTH Aachen
University). Of course, there are many things that would only be possible with
funding, but for now, getting the support of Base4NFDI in outreach and
communication would be a big step. I got good feedback from the Base4NFDI
executive manager Najla Rettberg on these possibilities.

---

Overall, I was very pleased with the results of the Base4NFDI user conference.
It's also a good reminder that the most important work for a resource like the
Semantic Farm is the social work of finding users, talking with them, and
supporting them - technical excellence and high quality content are a necessary
but not sufficient condition.
