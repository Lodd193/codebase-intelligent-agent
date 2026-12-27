# Codebase Intelligence Agent

A learning project. I'm planning an AI agent that answers questions about how a codebase fits together.

**Status:** planned. The plan and the command line are in place, but the features aren't built yet. Each command currently prints a placeholder message.

## What it will do

- Answer questions about a codebase, with file and line references.
- Check pull requests against the patterns the codebase already uses.
- Draft documentation from the code.

## How it should work

1. Read the repository and split the code into functions and classes with tree-sitter.
2. Store an embedding of each piece in ChromaDB, on your own computer.
3. Find the pieces most relevant to a question.
4. Send only those pieces to a language model, and return an answer that points to the files it used.

This is retrieval-augmented generation (RAG) applied to code.

## Progress

- [x] Project plan
- [x] Command line outline
- [ ] Indexing
- [ ] Questions and answers
- [ ] Pull request checks
- [ ] Documentation

The detail is in [PROJECT-PLAN.md](./PROJECT-PLAN.md). Its costs, timings and accuracy figures are early targets, not results.

## Planned tools

Python, Typer, tree-sitter, ChromaDB, OpenAI embeddings and the Claude API.

## Licence

MIT. See [LICENSE](./LICENSE).
