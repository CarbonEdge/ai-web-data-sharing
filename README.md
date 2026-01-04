# Semantic Web for AI

**A proposal to revive the Semantic Web vision for the AI agent era.**

Websites today are designed for human browsers—AI agents must crawl, parse HTML, and infer relationships. This project proposes the **Web Knowledge Graph Standard (WKGS)**: a framework for websites to expose their content as queryable RDF knowledge graphs via SPARQL endpoints.

## The Idea

Every website exposes:

```
/.well-known/sparql          → SPARQL endpoint metadata
/.well-known/wkgs-permissions.json → Access control for AI agents
/sparql                      → Queryable knowledge graph
```

AI agents can then:
- **Query** for exactly what they need (not crawl entire sites)
- **Traverse** relationships (citations → authors → organizations → topics)
- **Federate** queries across multiple sites in a single request
- **Respect** granular permissions (index yes, train no)

## Why Now?

The Semantic Web (RDF, SPARQL, OWL) was ahead of its time. Search engines couldn't reason over graphs—they just indexed keywords.

AI agents change everything:
- They can generate SPARQL from natural language
- They can reason over graph structures
- They can synthesize information across federated sources
- **AI referral traffic grew 357% YoY**—sites have incentive to be AI-discoverable

## Read the Proposal

See [proposal.md](proposal.md) for the full white paper including:
- Problem statement and rationale
- Technical specification (schema, SPARQL requirements, permissions)
- Example graphs and queries
- Implementation guidance (from static files to full SPARQL endpoints)
- Adoption path and governance model

## Quick Example

A news site's knowledge graph:

```turtle
:article/ai-regulation a schema:NewsArticle ;
    schema:headline "New AI Regulation Proposed" ;
    schema:author :person/jane-smith ;
    schema:about :topic/ai-policy ;
    schema:citation :article/previous-coverage ;
    wkgs:verifiedBy :org/factcheck-partner .

:person/jane-smith a schema:Person ;
    schema:worksFor :org/news-example ;
    wkgs:expertiseArea :topic/ai-policy .
```

AI agent query:

```sparql
SELECT ?article ?headline ?author
WHERE {
    ?article schema:about :topic/ai-policy ;
             schema:headline ?headline ;
             schema:author/schema:name ?author .
}
```

## Status

**Draft proposal** — seeking feedback from:
- Website owners and publishers
- AI companies building agents
- Semantic web community
- Standards bodies (W3C, IETF)

## License

CC BY 4.0 — open for discussion and iteration.
