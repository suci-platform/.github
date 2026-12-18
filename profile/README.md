<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suci-platform/.github/main/profile/assets/suci-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/suci-platform/.github/main/profile/assets/suci-logo-light.svg" alt="Sūci: Every answer has a Call Number." width="520">
  </picture>
</p>

<h3 align="center">Every answer has a Call Number.</h3>
<p align="center"><b>Find it. Prove it.</b></p>

---

**Sūci** (सूचि: *index, catalogue, a precision needle*) is an AI-native knowledge platform for **regulated banks**. It organises an
enterprise's knowledge like a grand library:

- **Every document, fact and graph lives at a Call Number**, a directory path that carries its access rules.
- **Every version is an immutable, signed Edition.**
- **Every AI answer is grounded claim by claim**, authorised for its reader, signed with an **Answer Receipt**, and replayable for a
  regulator years later.

Sūci is built to meet or exceed **EU, US and Canadian** banking regulation (DORA, EU AI Act, GDPR, BCBS 239, SR 11-7, SEC 17a-4,
NYDFS 500, OSFI E-23, B-13, Quebec Law 25 and more).

<p align="center"><img src="https://raw.githubusercontent.com/suci-platform/.github/main/profile/assets/suci-banner.svg" alt="Sūci" width="100%"></p>

## What makes Sūci different

| | |
|---|---|
| 🕰️ **Time Machine** | Ask anything *as of* any past date: content, permissions, ontology and graphs are all bitemporal |
| 🧾 **Answer Receipts** | Every AI answer signed (post-quantum ML-DSA + Ed25519), logged in a Merkle tree, replayable |
| 🔐 **Access at every hop** | Permissions enforced before ranking and at every graph hop; a leakage suite that must show zero disclosures before release |
| 🧠 **Ontology-driven knowledge graphs** | LinkML / OWL / SHACL, validated at write time; several ontologies per document; focus groups across nodes and ontologies |
| ⚖️ **Regulation-as-Code and the Exam Room** | Obligations → policies → controls → evidence as a graph; a bounded, logged workspace for examiners |
| 🔁 **Impact Ripple and Stale-Answer Recall** | When a policy changes, Sūci finds what depended on it, including earlier AI answers |
| 🗄️ **Open at rest** | Content in Delta Lake or Iceberg (Parquet), graphs in RDF; graph store in PostgreSQL or a plugin (Neo4j, Neptune, …) |
| 🤖 **Agents, governed** | A native MCP server (Java): an agent never sees more than the person it acts for |

## Repositories

| Repository | What it is |
|---|---|
| [**suci-platform**](https://github.com/suci-platform/suci-platform) | Start here: the platform index, versions, build order, clone and build scripts |
| [**suci-docs**](https://github.com/suci-platform/suci-docs) | Product document, sprint plan, feature list, user journeys, test strategy, figures and logo |
| [**suci-server**](https://github.com/suci-platform/suci-server) | The Java 25 back end: Directory, ingestion, query, graph, trust, records, RBAC, MCP |
| [**suci-lake**](https://github.com/suci-platform/suci-lake) | Sūci's own lakehouse library: immutable Editions in Delta, Iceberg and files (Java 25 + Python) |
| [**suci-tools**](https://github.com/suci-platform/suci-tools) | Shared, domain-free Java 25 utilities |
| [**suci-ui**](https://github.com/suci-platform/suci-ui) | The user interface: a FastAPI back-end-for-frontend with Rachana Sutras and Drishti Elements |
| [**suci-ml**](https://github.com/suci-platform/suci-ml) | Stateless model workers (extraction, embeddings, re-ranking) over gRPC |
| [**suci-packs**](https://github.com/suci-platform/suci-packs) | Regulatory Readiness Packs for EU, US and Canadian banking |
| [**suci-testdata**](https://github.com/suci-platform/suci-testdata) | Test ontology (with ERM), *Bank of Example* fictional documents, golden scenarios, scale generator |

## Read more

- 📘 [Product Document](https://github.com/suci-platform/suci-docs/blob/main/product/Suci_Product_Document.md): vision, features, competitive analysis, requirements, architecture, roadmap
- ✨ [Feature list](https://github.com/suci-platform/suci-docs/blob/main/product/Suci_Feature_List.md): every feature, with an asterisk where Sūci leads
- 👥 [User journeys](https://github.com/suci-platform/suci-docs/blob/main/product/Suci_User_Journeys.md): how analysts, curators, compliance, agents, administrators and examiners use Sūci
- 🗓️ [Sprint plan](https://github.com/suci-platform/suci-docs/blob/main/product/Suci_Sprint_Plan.md): Release 1 (alpha) in Q1 2027 to general availability in Q4 2027
- 🧪 [Test strategy](https://github.com/suci-platform/suci-docs/blob/main/product/Suci_Test_Strategy.md)

## Built with

Java 25 · PostgreSQL (ltree, pgvector) · Delta Lake and Apache Iceberg · RDF, SPARQL, SHACL, LinkML · MCP · Python FastAPI ·
Drishti Rachana and Drishti Elements · Maven

## Status and licence

Sūci is **in development**: Sprint 1 of the [sprint plan](https://github.com/suci-platform/suci-docs/blob/main/product/Suci_Sprint_Plan.md)
is complete. All repositories are **proprietary**: © 2026 Ashutosh Sinha, all rights reserved. They are visible, but no licence to use,
copy or distribute them is granted. See each repository's `LICENSE`.
