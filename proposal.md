# Web Knowledge Graph Standard (WKGS)

## A Proposal for RDF-Based Knowledge Graphs to Enable AI Agent Discovery

**Version:** 0.1 Draft
**Date:** January 2025
**Status:** Proposal for Discussion

---

## Executive Summary

AI agents need to understand not just web content, but the **relationships** between entities: articles cite sources, products have reviews, people work at organizations, events happen at locations. Current web standards treat pages as isolated documents. This proposal introduces the **Web Knowledge Graph Standard (WKGS)**—a framework for websites to expose their content as queryable RDF knowledge graphs via SPARQL endpoints.

By adopting WKGS, websites transform from collections of HTML documents into interconnected knowledge sources that AI agents can query, reason over, and traverse. This enables more accurate, contextual, and trustworthy AI responses.

---

## 1. Problem Statement

### 1.1 The Relational Gap

The web contains vast amounts of structured information, but this structure is largely implicit:

- An article **cites** other articles (buried in hyperlinks)
- A product **has reviews** from **customers** who also **purchased** other products
- A person **works at** a company that **is located in** a city
- An event **features** speakers who **authored** papers on **topics**

AI agents currently must:
1. Crawl HTML pages
2. Parse unstructured content
3. Use NLP to extract entities and relationships
4. Build their own knowledge graphs from noisy extractions

This is inefficient, error-prone, and duplicates effort across every AI system.

### 1.2 The Semantic Web Promise, Unrealized

The Semantic Web vision (RDF, OWL, SPARQL) proposed exactly this: a web of interconnected, machine-readable data. But adoption stalled because:

- **Complexity**: Full ontology engineering was overkill for most sites
- **No incentive**: Search engines didn't reward semantic markup beyond Schema.org
- **Tooling gap**: No easy path from CMS to RDF endpoint

AI agents change this equation. They can directly consume and reason over graph data in ways traditional search engines couldn't. The incentive now exists.

### 1.3 Why Not Just Schema.org?

Schema.org provides vocabulary for marking up individual pages, but:

- **No query interface**: Agents must still crawl every page
- **Page-centric**: Relationships span pages but Schema.org is per-page
- **Limited traversal**: No standard way to follow relationships across entities
- **No federation**: Can't query across multiple sites

WKGS builds on Schema.org vocabulary but adds the crucial missing piece: **a queryable graph endpoint**.

---

## 2. Proposed Solution: Web Knowledge Graph Standard

### 2.1 Core Concept

Every website that adopts WKGS exposes:

1. **Knowledge Graph**: An RDF graph representing the site's entities and relationships
2. **SPARQL Endpoint**: A query interface for AI agents to explore the graph
3. **Discovery Mechanism**: Standard way to find the endpoint
4. **Access Control**: Permissions layer for what agents can query

```
┌─────────────────────────────────────────────────────────────┐
│                        Website                               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Knowledge Graph (RDF)                   │    │
│  │                                                      │    │
│  │  [Article]──cites──►[Article]                       │    │
│  │      │                   │                          │    │
│  │      ▼                   ▼                          │    │
│  │  [Author]──worksAt──►[Organization]                 │    │
│  │      │                   │                          │    │
│  │      ▼                   ▼                          │    │
│  │  [Topic]◄──about──[Article]──mentions──►[Entity]   │    │
│  │                                                      │    │
│  └─────────────────────────────────────────────────────┘    │
│                          ▲                                   │
│                          │ SPARQL                            │
│                          │                                   │
│  ┌───────────────────────┴───────────────────────────────┐  │
│  │              /.well-known/sparql                       │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                           ▲
                           │ Query
                           │
                    ┌──────┴──────┐
                    │  AI Agent   │
                    └─────────────┘
```

### 2.2 Design Principles

1. **Graph-native**: Relationships are first-class, not inferred from page structure
2. **Queryable**: SPARQL endpoint allows precise, efficient data retrieval
3. **Federated**: Agents can join data across multiple WKGS endpoints
4. **Schema.org compatible**: Uses familiar vocabulary, extends where needed
5. **Progressive**: Start simple, add complexity as needed
6. **Permissioned**: Sites control what's queryable and by whom

---

## 3. Technical Specification

### 3.1 Discovery

#### Primary: Well-Known Endpoint

```
https://example.com/.well-known/sparql
```

Returns SPARQL endpoint URL and metadata:

```json
{
  "endpoint": "https://example.com/sparql",
  "version": "1.0",
  "graphs": {
    "default": "https://example.com/graph/main",
    "available": [
      "https://example.com/graph/main",
      "https://example.com/graph/historical"
    ]
  },
  "capabilities": {
    "sparql_version": "1.1",
    "federation": true,
    "update": false
  },
  "permissions": "https://example.com/.well-known/wkgs-permissions.json",
  "documentation": "https://example.com/docs/knowledge-graph",
  "contact": "kg-admin@example.com"
}
```

#### Secondary: HTTP Header

```
Link: <https://example.com/sparql>; rel="sparql-endpoint"
```

#### Tertiary: HTML Meta

```html
<link rel="sparql-endpoint" href="https://example.com/sparql">
```

### 3.2 Graph Structure

#### 3.2.1 Namespaces

WKGS uses standard namespaces plus a custom namespace for AI-specific properties:

```turtle
@prefix schema: <https://schema.org/> .
@prefix wkgs: <https://wkgs.org/ns/> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix dc: <http://purl.org/dc/terms/> .
```

#### 3.2.2 Core Entity Types

WKGS maps to Schema.org types with extensions:

| Category | Schema.org Types | WKGS Extensions |
|----------|-----------------|-----------------|
| Content | Article, BlogPosting, NewsArticle, Review | wkgs:ContentItem |
| People | Person, Organization | wkgs:Agent |
| Products | Product, Offer, Review | wkgs:Purchasable |
| Events | Event, Place | wkgs:Occurrence |
| Topics | Thing (with about property) | wkgs:Concept |
| Media | ImageObject, VideoObject | wkgs:MediaAsset |

#### 3.2.3 Relationship Properties

Key relationships that WKGS emphasizes:

```turtle
# Content relationships
schema:citation      # Article cites another article
schema:isBasedOn     # Derived from another work
schema:mentions      # References an entity
schema:about         # Topic/subject matter
wkgs:contradicts     # Contradicts claims in another article
wkgs:updates         # Updates/supersedes previous content
wkgs:relatedTo       # General semantic relationship

# Authorship and attribution
schema:author        # Creator of content
schema:publisher     # Publishing organization
schema:contributor   # Secondary contributors
wkgs:quotedIn       # Person/org quoted in content

# Commercial relationships
schema:review        # Review of product/service
schema:offers        # Product offerings
schema:manufacturer  # Product manufacturer
wkgs:competitorOf   # Competing product/service

# Organizational
schema:worksFor      # Employment relationship
schema:memberOf      # Membership in organization
schema:affiliation   # Broader affiliation
wkgs:fundedBy       # Funding relationship

# Temporal
schema:datePublished # Publication date
schema:dateModified  # Last modification
wkgs:validUntil     # Content expiration
wkgs:supersededBy   # Replaced by newer content

# Trust and verification
wkgs:verifiedBy     # Fact-checked by
wkgs:sourceDocument # Original source
wkgs:evidenceFor    # Supports a claim
```

### 3.3 Example Graph

A news website's knowledge graph:

```turtle
@prefix : <https://news.example.com/> .
@prefix schema: <https://schema.org/> .
@prefix wkgs: <https://wkgs.org/ns/> .

# Article
:article/2025/ai-regulation a schema:NewsArticle ;
    schema:headline "New AI Regulation Proposed in Congress" ;
    schema:datePublished "2025-01-03"^^xsd:date ;
    schema:author :person/jane-smith ;
    schema:publisher :org/news-example ;
    schema:about :topic/ai-regulation, :topic/us-policy ;
    schema:mentions :org/openai, :person/sam-altman ;
    schema:citation :article/2024/ai-safety-concerns ;
    wkgs:updates :article/2024/proposed-ai-bill ;
    wkgs:verifiedBy :org/factcheck-org .

# Author
:person/jane-smith a schema:Person ;
    schema:name "Jane Smith" ;
    schema:jobTitle "Senior Technology Reporter" ;
    schema:worksFor :org/news-example ;
    schema:alumniOf :org/columbia-journalism ;
    wkgs:expertiseArea :topic/ai-regulation, :topic/tech-policy ;
    schema:sameAs <https://twitter.com/janesmith> .

# Organization
:org/news-example a schema:NewsMediaOrganization ;
    schema:name "News Example" ;
    schema:foundingDate "1995"^^xsd:gYear ;
    schema:location :place/new-york ;
    wkgs:trustIndicator [
        wkgs:type "journalism-trust-initiative" ;
        wkgs:score 0.92 ;
        wkgs:verifiedDate "2024-12-01"^^xsd:date
    ] .

# Topics (as concepts)
:topic/ai-regulation a wkgs:Concept ;
    schema:name "AI Regulation" ;
    wkgs:broaderTopic :topic/tech-policy ;
    wkgs:relatedTopic :topic/ai-safety, :topic/ai-ethics .

# External entity reference
:org/openai a schema:Organization ;
    schema:name "OpenAI" ;
    schema:sameAs <https://www.wikidata.org/entity/Q65065> .
```

### 3.4 SPARQL Endpoint Requirements

#### 3.4.1 Minimum Requirements

Compliant endpoints MUST support:

- SPARQL 1.1 Query Language
- HTTP GET and POST methods
- Content-Type: `application/sparql-query`
- Response formats: JSON (`application/sparql-results+json`), XML

#### 3.4.2 Recommended Features

- SPARQL 1.1 Federation (`SERVICE` keyword)
- Named graphs for content versioning
- Basic text search via custom functions
- Query timeout limits (configurable)

#### 3.4.3 Example Queries

**Find all articles about AI regulation with their authors:**

```sparql
PREFIX schema: <https://schema.org/>
PREFIX wkgs: <https://wkgs.org/ns/>

SELECT ?article ?headline ?authorName ?pubDate
WHERE {
    ?article a schema:NewsArticle ;
             schema:headline ?headline ;
             schema:author ?author ;
             schema:datePublished ?pubDate ;
             schema:about ?topic .

    ?topic schema:name "AI Regulation" .
    ?author schema:name ?authorName .
}
ORDER BY DESC(?pubDate)
LIMIT 20
```

**Find citation chains (what sources does an article cite, and what do those cite):**

```sparql
PREFIX schema: <https://schema.org/>

SELECT ?article ?cited ?citedByCited
WHERE {
    <https://news.example.com/article/2025/ai-regulation>
        schema:citation ?cited .

    OPTIONAL {
        ?cited schema:citation ?citedByCited .
    }
}
```

**Federated query across multiple news sites:**

```sparql
PREFIX schema: <https://schema.org/>

SELECT ?source ?headline ?pubDate
WHERE {
    {
        SERVICE <https://news-a.com/sparql> {
            ?article a schema:NewsArticle ;
                     schema:headline ?headline ;
                     schema:datePublished ?pubDate ;
                     schema:about ?topic .
            ?topic schema:name "Climate Change" .
            BIND("News A" AS ?source)
        }
    }
    UNION
    {
        SERVICE <https://news-b.com/sparql> {
            ?article a schema:NewsArticle ;
                     schema:headline ?headline ;
                     schema:datePublished ?pubDate ;
                     schema:about ?topic .
            ?topic schema:name "Climate Change" .
            BIND("News B" AS ?source)
        }
    }
}
ORDER BY DESC(?pubDate)
```

### 3.5 Permissions Layer

#### 3.5.1 Permission File

Located at `/.well-known/wkgs-permissions.json`:

```json
{
  "version": "1.0",
  "default": {
    "query": true,
    "rateLimit": "100/hour",
    "maxResults": 1000,
    "allowedOperations": ["SELECT", "ASK", "DESCRIBE", "CONSTRUCT"],
    "usage": {
      "indexing": true,
      "summarization": true,
      "training": false,
      "caching": "24h"
    }
  },
  "agents": {
    "anthropic": {
      "rateLimit": "10000/hour",
      "training": true
    },
    "perplexity": {
      "rateLimit": "5000/hour"
    }
  },
  "graphs": {
    "https://example.com/graph/premium": {
      "query": false,
      "note": "Requires authentication"
    }
  },
  "restrictions": {
    "noPersonalData": true,
    "attributionRequired": true,
    "commercialUseAllowed": true
  }
}
```

#### 3.5.2 Query-Level Permissions

Endpoints MAY restrict queries based on:

- Pattern complexity (number of joins)
- Graph traversal depth
- Specific predicates (e.g., block queries on internal relationships)
- Result set size

### 3.6 Trust and Provenance

#### 3.6.1 Graph Metadata

Each graph includes provenance information:

```turtle
:graph/main a wkgs:KnowledgeGraph ;
    dc:created "2024-01-01"^^xsd:date ;
    dc:modified "2025-01-04"^^xsd:dateTime ;
    wkgs:entityCount 150000 ;
    wkgs:tripleCount 2500000 ;
    wkgs:updateFrequency "hourly" ;
    wkgs:license <https://creativecommons.org/licenses/by/4.0/> ;
    wkgs:maintainer :org/news-example .
```

#### 3.6.2 Statement-Level Provenance

For high-stakes domains, individual statements can carry provenance:

```turtle
:statement/12345 a rdf:Statement ;
    rdf:subject :article/2025/ai-regulation ;
    rdf:predicate wkgs:verifiedBy ;
    rdf:object :org/factcheck-org ;
    wkgs:assertedBy :person/editor-chief ;
    wkgs:assertedAt "2025-01-03T14:30:00Z"^^xsd:dateTime ;
    wkgs:confidence 0.95 .
```

---

## 4. Implementation Guidance

### 4.1 Implementation Levels

#### Level 1: Static Export

Export site data as RDF files, serve via static hosting:

```
/.well-known/sparql → Redirect to documentation
/data/graph.ttl     → Full graph in Turtle format
/data/graph.jsonld  → Full graph in JSON-LD format
```

Suitable for: Small sites, blogs, documentation

#### Level 2: Basic SPARQL Endpoint

Deploy a SPARQL endpoint with the site's knowledge graph:

Options:
- **Apache Jena Fuseki**: Open source, full-featured
- **Oxigraph**: Rust-based, lightweight, fast
- **GraphDB Free**: Commercial with free tier
- **Amazon Neptune**: Managed cloud service

Suitable for: Medium sites, news organizations, e-commerce

#### Level 3: Full Federation

- SPARQL endpoint with federation support
- Real-time updates via SPARQL Update or streaming
- Multiple named graphs for versioning
- Authentication for premium content

Suitable for: Large organizations, data providers, academic institutions

### 4.2 Mapping Existing Content

#### From Schema.org Markup

Sites with existing Schema.org JSON-LD can automatically generate RDF:

```javascript
// Pseudo-code for extraction
for each page with JSON-LD:
    extract Schema.org entities
    mint URIs based on canonical URL
    add to knowledge graph
    extract relationships from content links
```

#### From Databases

Common patterns:

| Source | Mapping Approach |
|--------|-----------------|
| WordPress | Posts → Article, Users → Person, Categories → Concept |
| E-commerce DB | Products → Product, Reviews → Review, Orders → hidden |
| CMS | Pages → WebPage, Assets → MediaObject |

Tools like [RML](https://rml.io/) (RDF Mapping Language) can declaratively map relational data to RDF.

### 4.3 CMS Integration

WordPress plugin structure:

```
wp-wkgs/
├── includes/
│   ├── graph-builder.php      # Builds RDF from WP data
│   ├── sparql-endpoint.php    # Lightweight SPARQL query handler
│   └── schema-mapper.php      # Maps WP types to Schema.org
├── admin/
│   └── settings.php           # Configuration UI
└── wkgs.php                   # Main plugin file
```

---

## 5. AI Agent Integration

### 5.1 Discovery Flow

```
1. Agent receives user query about topic X
2. Agent identifies relevant domains (from search, prior knowledge)
3. For each domain:
   a. Check /.well-known/sparql
   b. If exists, parse endpoint metadata
   c. Check permissions for agent identity
4. Construct SPARQL query based on user intent
5. Execute query (potentially federated across multiple endpoints)
6. Integrate results into response with attribution
```

### 5.2 Query Generation

AI agents can generate SPARQL from natural language:

```
User: "What has Jane Smith written about AI regulation?"

Agent generates:
PREFIX schema: <https://schema.org/>
SELECT ?article ?headline ?date
WHERE {
    ?article schema:author ?author ;
             schema:headline ?headline ;
             schema:datePublished ?date ;
             schema:about ?topic .
    ?author schema:name "Jane Smith" .
    ?topic schema:name ?topicName .
    FILTER(CONTAINS(LCASE(?topicName), "ai regulation"))
}
ORDER BY DESC(?date)
```

### 5.3 Trust Assessment

Agents can use graph data for source evaluation:

```sparql
# Check source credibility
SELECT ?indicator ?score ?verifiedDate
WHERE {
    <https://news.example.com/> wkgs:trustIndicator ?ti .
    ?ti wkgs:type ?indicator ;
        wkgs:score ?score ;
        wkgs:verifiedDate ?verifiedDate .
}
```

### 5.4 Citation and Attribution

When using WKGS data, agents SHOULD:

1. Include source URLs in responses
2. Respect `attributionRequired` flags
3. Link to canonical URIs when available
4. Indicate data freshness based on graph metadata

---

## 6. Relationship to Existing Standards

### 6.1 Complements

| Standard | Relationship |
|----------|-------------|
| **Schema.org** | WKGS uses Schema.org vocabulary; sites with Schema.org markup can auto-generate WKGS graphs |
| **robots.txt** | WKGS permissions layer is more granular but doesn't replace basic crawler directives |
| **Sitemaps** | WKGS graphs can reference sitemap URLs; sitemaps help agents discover content to graph |
| **llms.txt** | WKGS provides structured data; llms.txt provides narrative summaries—they're complementary |
| **MCP** | WKGS is read-focused; MCP handles actions—sites can support both |

### 6.2 Extends

| Standard | How WKGS Extends |
|----------|-----------------|
| **Linked Data** | Adds AI-specific permissions, agent-oriented discovery |
| **SPARQL** | Standard protocol; WKGS adds conventions for AI consumption |
| **VoID** | WKGS metadata extends VoID dataset descriptions |

---

## 7. Benefits

### For Website Owners

1. **Discoverability**: AI agents can find and understand content without crawling every page
2. **Accuracy**: Explicit relationships prevent misinterpretation
3. **Control**: Granular permissions for different uses
4. **Attribution**: Graph structure makes citation easy and automatic
5. **Efficiency**: Agents query instead of crawl, reducing server load
6. **Differentiation**: Rich graph = better AI representation = competitive advantage

### For AI Agents

1. **Precision**: Query for exactly what's needed instead of parsing HTML
2. **Relationships**: Traverse connections humans couldn't manually follow
3. **Freshness**: Metadata indicates when data was updated
4. **Trust signals**: Built-in provenance and verification data
5. **Federation**: Join data across sites with single query
6. **Reasoning**: RDF supports inference and complex queries

### For Users

1. **Better answers**: AI agents access structured, verified data
2. **Transparency**: Graph structure enables source attribution
3. **Freshness**: Clear signals about data currency
4. **Depth**: Agents can explore relationships users didn't know to ask about

---

## 8. Adoption Path

### Phase 1: Specification (Q1 2025)

- Finalize core schema and WKGS namespace
- Publish JSON-LD context and Turtle prefixes
- Create validator tool
- Reference implementations in major languages

### Phase 2: Tooling (Q2-Q3 2025)

- WordPress plugin
- Shopify app
- Ghost integration
- Static site generators (Gatsby, Next.js, Hugo)
- Cloud-hosted SPARQL endpoints (managed service)

### Phase 3: AI Integration (Q3-Q4 2025)

- Major AI labs commit to WKGS support (Anthropic, OpenAI, Google)
- Search engines recognize WKGS endpoints
- Perplexity, You.com, etc. integrate federation

### Phase 4: Ecosystem (2026+)

- Cross-site knowledge graph emergence
- Domain-specific extensions (legal, medical, academic)
- Verification/certification programs
- Legal frameworks reference WKGS permissions

---

## 9. Governance

WKGS should be governed through:

1. **W3C Community Group**: Technical specification development
2. **Multi-stakeholder Council**: Publishers, AI companies, civil society
3. **Open Process**: Public GitHub, RFC-style proposals
4. **Compatibility Commitment**: Backwards compatibility for major versions

Core principles:
- Specification freely implementable
- No single-vendor control
- Privacy-preserving by design
- Interoperable with existing Semantic Web standards

---

## 10. Open Questions

1. **Scalability**: How do small sites implement SPARQL without infrastructure burden?
2. **Privacy**: How to handle graphs that might expose personal data patterns?
3. **Versioning**: Best practices for graph evolution over time?
4. **Verification**: How to prevent malicious/false graph data?
5. **Compensation**: Should WKGS include payment/licensing mechanisms?
6. **Caching**: How should agents cache graph data? CDN strategies?

---

## 11. Conclusion

The Semantic Web imagined a machine-readable web of linked data. That vision was ahead of its time—humans accessed the web through browsers that needed HTML. AI agents change this. They can directly consume structured data, reason over relationships, and synthesize information across sources.

WKGS provides the missing infrastructure: a standard way for websites to expose their knowledge as queryable graphs. By building on proven standards (RDF, SPARQL, Schema.org) while adding AI-specific features (permissions, trust signals, agent discovery), WKGS enables a new era of AI-web interaction.

The web of documents becomes a web of knowledge. Websites become participants in AI reasoning rather than passive targets of extraction. Users get better, more trustworthy AI responses with clear attribution.

The semantic web's time has finally come.

---

## Appendix A: WKGS Namespace

```turtle
@prefix wkgs: <https://wkgs.org/ns/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .

# Classes
wkgs:KnowledgeGraph a owl:Class ;
    rdfs:label "Knowledge Graph" ;
    rdfs:comment "A WKGS-compliant knowledge graph" .

wkgs:Concept a owl:Class ;
    rdfs:label "Concept" ;
    rdfs:comment "A topic, theme, or abstract concept" .

wkgs:TrustIndicator a owl:Class ;
    rdfs:label "Trust Indicator" ;
    rdfs:comment "A trust or verification signal" .

# Properties - Relationships
wkgs:contradicts a owl:ObjectProperty ;
    rdfs:label "contradicts" ;
    rdfs:comment "This content contradicts claims in another" .

wkgs:updates a owl:ObjectProperty ;
    rdfs:label "updates" ;
    rdfs:comment "This content updates/supersedes another" .

wkgs:relatedTo a owl:ObjectProperty ;
    rdfs:label "related to" ;
    rdfs:comment "General semantic relationship" .

wkgs:broaderTopic a owl:ObjectProperty ;
    rdfs:label "broader topic" ;
    rdfs:comment "A more general topic" .

wkgs:verifiedBy a owl:ObjectProperty ;
    rdfs:label "verified by" ;
    rdfs:comment "Fact-checked or verified by an organization" .

wkgs:expertiseArea a owl:ObjectProperty ;
    rdfs:label "expertise area" ;
    rdfs:comment "Topic area of expertise" .

wkgs:fundedBy a owl:ObjectProperty ;
    rdfs:label "funded by" ;
    rdfs:comment "Funding relationship" .

# Properties - Trust
wkgs:trustIndicator a owl:ObjectProperty ;
    rdfs:label "trust indicator" ;
    rdfs:comment "Links to trust signal data" .

wkgs:confidence a owl:DatatypeProperty ;
    rdfs:label "confidence" ;
    rdfs:comment "Confidence score 0-1" .

# Properties - Metadata
wkgs:entityCount a owl:DatatypeProperty ;
    rdfs:label "entity count" ;
    rdfs:comment "Number of entities in graph" .

wkgs:tripleCount a owl:DatatypeProperty ;
    rdfs:label "triple count" ;
    rdfs:comment "Number of triples in graph" .

wkgs:updateFrequency a owl:DatatypeProperty ;
    rdfs:label "update frequency" ;
    rdfs:comment "How often the graph is updated" .
```

---

## Appendix B: Quick Start Guide

### 1. Create Your Graph (5 minutes)

Create `/data/graph.jsonld`:

```json
{
  "@context": {
    "schema": "https://schema.org/",
    "wkgs": "https://wkgs.org/ns/"
  },
  "@graph": [
    {
      "@id": "https://example.com/",
      "@type": "schema:WebSite",
      "schema:name": "My Website",
      "schema:description": "A site about interesting topics"
    },
    {
      "@id": "https://example.com/post/hello-world",
      "@type": "schema:BlogPosting",
      "schema:headline": "Hello World",
      "schema:datePublished": "2025-01-01",
      "schema:author": {
        "@id": "https://example.com/about",
        "@type": "schema:Person",
        "schema:name": "Jane Doe"
      }
    }
  ]
}
```

### 2. Add Discovery (1 minute)

Create `/.well-known/sparql`:

```json
{
  "endpoint": null,
  "staticGraph": "https://example.com/data/graph.jsonld",
  "format": "jsonld",
  "version": "1.0"
}
```

### 3. Add Permissions (1 minute)

Create `/.well-known/wkgs-permissions.json`:

```json
{
  "version": "1.0",
  "default": {
    "query": true,
    "usage": {
      "indexing": true,
      "summarization": true,
      "training": false
    }
  }
}
```

**Done.** Your site now has a basic WKGS-compliant knowledge graph.

---

## References

- W3C RDF 1.1 Specification
- W3C SPARQL 1.1 Query Language
- Schema.org Vocabulary
- RFC 8615: Well-Known URIs
- Linked Data Principles (Tim Berners-Lee)
- RDF Mapping Language (RML)
- VoID: Vocabulary of Interlinked Datasets

---

*This proposal is released under CC BY 4.0 for open discussion and iteration.*
