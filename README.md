# Congera — Scientific Knowledge Assistant Concept

Congera is a project concept for exploring how an AI-assisted research tool might organise scientific ideas, connect related concepts and keep track of questions that need further evidence.

## Intended direction

The proposed system would combine:
- Scientific text extraction.
- A graph of concepts and relationships.
- Links to supporting passages and source documents.
- A record of assumptions, open questions and revisions.
- Follow-up questions that help a researcher inspect gaps in the material.

## Current status

This repository currently contains this project description and a license file. It does not yet contain the application code, paper-ingestion pipeline, knowledge graph, reasoning engine, memory store or evaluation tests described in the proposal.

The technologies listed in the original concept (for example, language models, NLP libraries and graph databases) are possible implementation choices, not components that are currently integrated.

## Next steps

A first working version should start with a small set of public scientific papers, extract concepts and source passages, store them in a simple graph and let a user inspect every relationship against its source. Any hypothesis generation should be presented as a suggestion for human review, not as verified scientific discovery.
