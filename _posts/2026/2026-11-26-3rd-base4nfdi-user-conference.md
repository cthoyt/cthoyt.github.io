---
layout: post
title: Summary of the 3rd Base4NFDI User Conference
date: 2026-11-26 10:52:00 +0100
author: Charles Tapley Hoyt
tags:
  - NFDI
  - Base4NFDI
---

The [3<sup>rd Base4NFID User Conference](https://events.gwdg.de/event/1337)
took place at the Stadtbibliothek in Berlin on November 24-25<sup>th</sup>, 2026.

## Poster

I presented [Operationalizing identifier interoperability across the NFDI with the Semantic Farm](https://doi.org/10.5281/zenodo.24449850)
on behalf of [NFDI Section Metadata Working Group on Ontology Harmonization and Mapping](https://github.com/nfdi-de/section-metadata-wg-onto/).

![](/img/3rd-base4nfdi-poster.jpg)

## SST proposal



## KGI4NFDI

talked with:

- [Lozana Rossenova](https://github.com/lozanaross) and [Daniel Viladrich Herrmannsdoerfer](https://github.com/danielviladrich) from KGI4NFDI
https://github.com/biopragmatics/bioregistry/issues/2225


## MaRDI, MathModDB, and Plasma-O

[Aurela Shehu](https://github.com/AurelaShehu) (Weierstrass Institute for Applied Analysis and Stochastics) 
presented on recent work from the [Mathematical Research Data Initiative (MaRDI)](https://www.mardi4nfdi.de/)
on [MathModDB](https://github.com/MaRDI4NFDI/MathModDB), a database of mathematical models
and formulae.


They were interested in mapping between MathModDB and the 
[Plasma Ontology](https://github.com/plasma-mds/plasma-ontology), a domain-specific ontology for
low-temperature plasma science and technology.

I added it to the Semantic Farm in
[biopragmatics/bioregistry#2243](https://github.com/biopragmatics/bioregistry/pull/2243)

It turns out there's an issue with OWLAPI/ROBOT that refuses
to handle OWL individuals when outputting OBO and OBO Graph JSON. Since PyOBO
currently depends on this workflow for reading ontologies, this means
that the SSSOM Curator workflow, which uses PyOBO, didn't work.

This meant I had to crete a custom workflow. Luckily, there were already some
primitives for extracting literals from RDF in the SSSLM package, but
I had to make a few generalizations to improve the developer experience in
https://github.com/cthoyt/ssslm/pull/48.

## re3data

Discussions w/ Matthias Lange 

re3data is also a large part of the first NFDI metadata standard (presented by Cord).
they are currently thinking of implenenting a resolver that duplicates some Semantic Farm functionalities,
e.g., nmrxiv identifiers, so I reached out to Robert Ulrich (who is one of the editors of re3data that I
already know through his participation in Section Int. WG Landscape)

I already have an idea on making a companion proposal for registering namespaces
(which covers ontologies, databases, and schemas).

## GND

Thomas Bauer

## What I missed

- I didn't get to talk to any PID4NFDI nor DMP4NFDI people.
- PID4NFDI hasn't been extended, so I think that actually enables Semantic Farm to be in a position to help dictate
