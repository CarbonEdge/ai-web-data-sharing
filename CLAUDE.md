# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains the WKGS (Web Knowledge Graph Standard) proposal—a white paper proposing that websites expose their content as RDF knowledge graphs with SPARQL endpoints for AI agent consumption.

## Key Files

- `proposal.md` - The main white paper document

## Core Concept

WKGS proposes that websites expose:
1. **Knowledge Graph**: RDF graph of entities and relationships (articles, people, organizations, topics)
2. **SPARQL Endpoint**: Queryable interface at `/.well-known/sparql`
3. **Permissions Layer**: JSON file controlling agent access and usage rights

## Technical Stack

- **Data format**: RDF (Turtle, JSON-LD)
- **Query language**: SPARQL 1.1
- **Vocabulary**: Schema.org + custom `wkgs:` namespace
- **Discovery**: `/.well-known/sparql` endpoint metadata
