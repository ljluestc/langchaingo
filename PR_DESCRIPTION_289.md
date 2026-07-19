# PR Description — Add blockchain document loader

## Summary
This PR adds a blockchain document loader to LangChainGo, similar in spirit to LangChain Python’s blockchain loader, enabling users to ingest blockchain transaction/block data into `schema.Document` for downstream retrieval, summarization, and analysis pipelines.

Closes #289.

## Motivation
Users want first-class support for blockchain-native data ingestion without writing custom glue code for each chain/provider. A built-in loader improves:
- developer productivity,
- consistency of metadata structure,
- interoperability with existing splitter/vector store/retriever components.

## Problem
Today, blockchain data ingestion requires ad-hoc client code and manual normalization into documents. This leads to inconsistent document formats, duplicated logic, and harder maintenance.

## Proposed Changes
1. Add a new blockchain document loader package under document loaders.
2. Provide a configurable loader interface supporting:
   - network/chain configuration,
   - block range or cursor-based fetch,
   - transaction/event inclusion controls.
3. Normalize output into `schema.Document` with predictable fields:
   - page content (human-readable summary),
   - structured metadata (chain, block number, tx hash, timestamp, address/topic context).
4. Add robust paging/retry behavior for provider APIs.
5. Include examples for typical usage in loading recent blocks and loading a bounded historical range.

## Scope
- In scope:
  - blockchain loader abstraction and implementation
  - document mapping/normalization
  - tests and docs for usage
- Out of scope:
  - on-chain indexing service implementation
  - multi-chain full historical backfill optimization
  - smart-contract ABI decoding framework redesign

## Compatibility
- Additive feature, no breaking changes to existing loaders.
- Existing applications remain unaffected unless they opt into the new loader.

## Risk Assessment
- **Risk**: provider rate limits or transient API failures.
  - **Mitigation**: configurable retry/backoff and bounded concurrency.
- **Risk**: inconsistent data shape across chains/providers.
  - **Mitigation**: strict normalization contract and metadata field guarantees.
- **Risk**: large range loads causing memory pressure.
  - **Mitigation**: incremental pagination and optional streaming/partial emission.

## Validation Plan
- Unit tests:
  - request parameter handling
  - mapping from raw blockchain payloads to `schema.Document`
  - metadata completeness guarantees
- Integration tests (mock provider):
  - pagination across multiple blocks
  - retry on transient failures
  - deterministic ordering for reproducibility
- Manual validation:
  1. load a small block range,
  2. verify document count and metadata correctness,
  3. pass results into a splitter/retriever flow.

## Rollout
- Merge as an opt-in loader.
- Document API and examples in loader docs/readme.
- Add release note entry under new loader capabilities.

## Checklist
- [x] Full local PR description drafted.
- [ ] Functional loader implementation added.
- [ ] Tests added/updated and passing.
- [ ] Documentation/examples updated.
