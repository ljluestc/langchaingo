# PR Description — Add NotionDB document loader

## Summary
This PR adds a NotionDB document loader to LangChainGo, similar to LangChain Python’s NotionDB loader, so users can ingest Notion database rows/pages into `schema.Document` for retrieval and downstream LLM workflows.

Closes #290.

## Motivation
Many users keep structured knowledge in Notion databases. A native NotionDB loader removes repetitive integration code and provides a consistent path from Notion content to LangChainGo pipelines.

## Problem
At present, Notion database ingestion requires custom client code and manual mapping into `schema.Document`, which causes inconsistent metadata schemas and duplicated effort.

## Proposed Changes
1. Add a dedicated NotionDB loader under document loaders.
2. Support common query options:
   - database ID selection
   - filters/sorts
   - pagination
3. Convert Notion rows/pages into `schema.Document`:
   - page content from configured fields
   - metadata containing page ID, URL, timestamps, properties, and optional tags
4. Add resilient request handling with retries/backoff for transient Notion API errors.
5. Provide usage examples for loading full database content and filtered subsets.

## Scope
- In scope:
  - NotionDB loader implementation
  - document/metadata normalization
  - tests and examples
- Out of scope:
  - Notion write-back/edit APIs
  - generalized Notion workspace sync engine
  - non-database Notion source types beyond this loader’s contract

## Compatibility
- Additive feature, no breaking API changes.
- Existing loaders and chains are unaffected unless users opt into this loader.

## Risk Assessment
- **Risk**: Notion API rate limits and transient failures.
  - **Mitigation**: bounded retries with backoff and clear error surfaces.
- **Risk**: variability in Notion property types causing inconsistent text extraction.
  - **Mitigation**: explicit mapping rules and stable metadata schema.
- **Risk**: large databases causing memory pressure.
  - **Mitigation**: paginated fetch and optional incremental processing patterns.

## Validation Plan
- Unit tests:
  - request/query option handling
  - property-to-document mapping correctness
  - metadata completeness and stability
- Integration tests (mocked Notion responses):
  - pagination across multiple pages
  - filter/sort behavior
  - retry behavior under transient errors
- Manual validation:
  1. load a sample Notion database,
  2. verify generated document count and metadata,
  3. run through splitter/retriever flow.

## Rollout
- Merge as an opt-in loader.
- Update docs/examples and mention in release notes under new document loaders.

## Checklist
- [x] Full local PR description drafted.
- [ ] Functional loader implementation completed.
- [ ] Tests added/updated and passing.
- [ ] Documentation/examples updated.
