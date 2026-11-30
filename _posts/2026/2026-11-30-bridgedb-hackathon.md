---
layout: post
title: Enabling interoperability between BridgeDb and SSSOM
date: 2026-11-15 10:40:00 +0100
author: Charles Tapley Hoyt
tags:
  - NFDI
  - NFDI4Chem
  - WikiPathways
  - BridgeDb
  - SSSOM
---

Last week, I joined long-time collaborators
[Egon Willighagen](https://github.com/egonw) and
[Denise Slenter](https://github.com/DeniseSl22) at the
[Department of Translational Genomics](https://www.maastrichtuniversity.nl/research/translational-genomics)
of Maastricht University quarterly hackathon to improve interoperability between
[BridgeDb](https://bridgedb.org) and the
[Simple Standard for Sharing Ontological Mappings (SSSOM)](https://mapping-commons.github.io/sssom).
This post gives some background on BridgeDb,
some of my thoughts on how it could evolve towards a more SSSOM-like data model,
and a demonstration of the hackathon results to do lossy round-trip exchange to SSSOM

BridgeDb is a framework for
semantic mappings between biomedical entities including genes, proteins, protein
complexes, metabolites, reactions, diseases, and publications.

## BridgeDb Schema v4

notes on how it's quite old, way predating SSSOM by almost ten years

BridgeDb was originally implemented using [Apache Derby](https://db.apache.org/derby),
which I found to be difficult to approach, especially working from languages outside
the Java virtual machine (JVM). Regardless, the project was discontinued in Fall 2025,
and BridgeDb is now in the process of migrating towards using [DuckDb](https://duckdb.org/)

```mermaid
erDiagram
    datanode ||--o{ link : "idLeft and<br>codeLeft"
    datanode ||--o{ link : "idRight and<br>codeRight"
    link {
        VARCHAR(50) idLeft
        VARCHAR(50) codeLeft
        VARCHAR(50) idRight
        VARCHAR(50) codeRight
    }
    datanode {
        VARCHAR(50) id
        VARCHAR(50) code
        SMALLINT isPrimary
    }
    datanode ||--o{ attribute : id
    attribute {
        VARCHAR(50) id
        VARCHAR(50) code
        SMALLINT isPrimary
        VARCHAR(50) attrname
        VARCHAR(255) attrvalue
    }
    info {
        integer schemaversion
        VARCHAR BUILDDATE
        VARCHAR DATASOURCENAME
        VARCHAR DATASOURCEVERSION
        VARCHAR DATATYPE
        VARCHAR SERIES
    }
```

BridgeDb is currently in the process of updating its schema from using Apache
Derby to using a SQL database (distributed as DuckDB), where it can hopefully
converge towards using more SSSOM-like fields (see
also `sssom_pydantic.database.sql_database`). Despite it's currently
limitations, SSSOM Pydantic implements lossy export to BridgeDB and import from
BridgeDb, demonstrated below. Further discussion can be found here:
<https://github.com/cthoyt/sssom-pydantic/issues/180>.

Compared to SSSOM, BridgeDb has a relatively simple model for semantic mappings
that only includes the identity of the subject and object. Therefore, conversion
from SSSOM to BridgeDb is lossy, and conversion from BridgeDb to SSSOM assigns
the least precise mapping type `oboInOwl:hasDbXref` and unknown mapping
justification `semapv:UnspecifiedMatching`.

BridgeDb uses a [void](https://semantic.farm/void)-based data model for
describing the datasets from which its mappings were derived (e.g., Wikidata),
but this does not yet map cleanly onto SSSOM's notion of
[mapping source](https://w3id.org/sssom/mapping_source) nor
[mapping set](https://w3id.org/sssom/MappingSet) metadata.

## Questions

- How to determine which chemicals are "isPrimary"? should this be done based on the contents of a given SSSOM file, or should it pull in extra information from external resources? If the information isn't available, what should be put in this field (unclear if it's nullable)
- What to do for mappings that don't have a corresponding BridgeDB data source? For now, they are dropped
- What goes in the bridge field of the links table?
- How should we expect to find metadata?

Some ideas for extending the BridgeDB schema to better support SSSOM interoperability and improve mapping fairness:

- Add a source table that each record in the links table points to with a foreign key

## I/O for SSSOM

To construct a BridgeDb-compatible from a SSSOM file, such as `Biomappings
<https://github.com/biopragmatics/biomappings>`_, use:

```python
import sssom_pydantic
from sssom_pydantic.contrib.bridgedb import to_bridgedb

url = "https://w3id.org/biopragmatics/biomappings/sssom/biomappings.sssom.tsv"
mappings, _converter, metadata = sssom_pydantic.read(url)
to_bridgedb(mappings, "biomappings.bridge.duckdb", metadata=metadata)
```

To construct a BridgeDb-compatible database of semantic mappings imported from
Wikidata, use
[`to_bridgedb`](https://sssom-pydantic.readthedocs.io/en/latest/api/sssom_pydantic.contrib.bridgedb.to_bridgedb.html):

```python
from sssom_pydantic.contrib.wikidata import get_mappings_by_prefix
from sssom_pydantic.contrib.bridgedb import to_bridgedb

mappings = get_mappings_by_prefix("chebi")
to_bridgedb(mappings, "wikidata-chebi.bridge.duckdb")
```

### Import from BridgeDb

To import mappings from a BridgeDb file, such as the example amino acids mapping
database used in the SSSOM Pydantic testing suite, use
[`from_bridgedb`](https://sssom-pydantic.readthedocs.io/en/latest/api/sssom_pydantic.contrib.bridgedb.from_bridgedb.html):

```python
import bioregistry
from sssom_pydantic import SemanticMapping
from sssom_pydantic.contrib.bridgedb import from_bridgedb

# Internally, BridgeDb uses the Bioregistry default prefixes
converter = bioregistry.get_preferred_converter()

bridgedb_url = "https://raw.githubusercontent.com/cthoyt/sssom-pydantic/refs/heads/main/tests/test_contrib/test_bridgedb/aminoacids_duckdb_db4.bridge"
mappings, metadata = from_bridgedb(bridgedb_url)
sssom_pydantic.write(
    mappings,
    "aminoacids.sssom.tsv",
    metadata=metadata,
    converter=converter,
)
```

By default, mappings are assigned `oboInOwl:hasDbXref` as a mapping predicate
and `semapv:UnspecifiedMatching` as a mapping justification.
