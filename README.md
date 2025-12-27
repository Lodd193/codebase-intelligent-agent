# Codebase Intelligence Agent

> An AI-powered assistant that understands your codebase and helps you ship faster.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)

## What is this?

An agentic AI tool that learns your codebase once, then helps you:

- 🔍 **Understand architecture** - "How does authentication work?"
- 👀 **Review PRs** - Catches pattern violations automatically
- 📚 **Generate docs** - Always up-to-date documentation
- 💰 **Stay under budget** - £1-4/month, not £10-30/month

## Why build this?

**The problem:** You join a new codebase (or return to your own after 6 months). Finding how things work takes hours of grepping and reading files.

**Current solutions:**
- ❌ grep: Finds keywords, not concepts
- ❌ ChatGPT: Doesn't know YOUR code
- ❌ Copilot: Code completion, not code understanding
- ❌ Documentation: Outdated or doesn't exist

**This solution:**
- ✅ Understands your specific codebase
- ✅ Answers architectural questions in seconds
- ✅ Reviews code against YOUR patterns
- ✅ Costs almost nothing (local-first + smart caching)

## Quick Start

```bash
# Install
pip install -e .

# Set up API keys
cp .env.example .env
# Edit .env with your ANTHROPIC_API_KEY and OPENAI_API_KEY

# Index your codebase (one-time cost ~£0.50)
agent index

# Ask questions
agent ask "how does authentication work?"

# Review a PR
agent review PR#42

# Generate documentation
agent docs --generate
```

## Features

### 🧠 Codebase Q&A

Ask natural language questions, get precise answers with file references.

```bash
$ agent ask "where is user data saved?"

# Summary
User data is persisted in two locations:
1. PostgreSQL database via Supabase (primary storage)
2. Local Zustand store for UI state (temporary)

# Details
The user save flow starts at the ProfileForm component
(src/components/ProfileForm.tsx:56) which calls the API route
at /api/profile (src/app/api/profile/route.ts:12).

The API route validates input using Zod schema (lib/validators/user.ts:8)
then calls the UserService.update() method (lib/database/UserService.ts:23)
which executes the database query.

# Key Files
- src/components/ProfileForm.tsx:56 - Form submission
- src/app/api/profile/route.ts:12 - API endpoint
- lib/database/UserService.ts:23 - Database logic

[Tokens: 2,847 | Cost: £0.08]
```

### 🔍 Intelligent PR Reviews

Compares PRs against your existing patterns, not generic best practices.

```bash
$ agent review PR#42

Reviewing PR #42: "Add user settings"
Files changed: 5 (+247, -89)

Pattern Violations:
⚠️ Missing input validation
   File: src/app/api/settings/route.ts:12
   Pattern: We use Zod schemas (see src/lib/validators/)
   Fix: Add settingsSchema validation

⚠️ Direct database access in component
   File: src/components/Settings.tsx:67
   Pattern: Database logic in service classes (see UserService.ts)
   Fix: Move to API route

Good Patterns:
✓ TypeScript types properly defined
✓ Error boundaries implemented
✓ Loading states handled

Overall Risk: Medium
Recommendation: Request changes

[Cost: £0.13]
```

### 📚 Auto-Generated Documentation

Analyzes your codebase and generates up-to-date docs.

```bash
$ agent docs --generate

Analyzing codebase...
✓ Framework: Next.js 14 (App Router)
✓ Database: Supabase PostgreSQL
✓ State: Zustand + React Context

Generated:
├── docs/ARCHITECTURE.md
├── docs/API.md
├── docs/SETUP.md
└── docs/COMPONENTS.md

[Cost: £0.27]
```

## How It Works

```
Your Question
    ↓
1. Semantic Search (local ChromaDB)
    ↓
2. Find Relevant Code (AST + embeddings)
    ↓
3. Build Context (only relevant files)
    ↓
4. Ask Claude (with your code as context)
    ↓
5. Get Answer (with file references)
```

**Key insight:** Most of the work happens locally (free). Only the final reasoning step uses the API (cheap).

## Cost Breakdown

| Action | Cost | Notes |
|--------|------|-------|
| **Index 50K LOC** | £0.18 | One-time per repo |
| **Simple question** | £0.01 | Uses Claude Haiku |
| **Complex question** | £0.09 | Uses Claude Sonnet |
| **PR review** | £0.15 | Average |
| **Generate docs** | £0.27 | Full analysis |

**Monthly estimate:**
- 20 questions + 5 PR reviews + 2 doc updates = **£2-4/month**
- With caching: **£1-2/month**

Compare to:
- GitHub Copilot: $10/month
- Cursor AI: $20/month
- ChatGPT Plus: $20/month

## Architecture

```
CLI (Typer)
    ↓
Agent Orchestrator
    ↓
┌─────────┬──────────┬─────────┐
│ Vector  │   AST    │ GitHub  │
│  DB     │  Parser  │  API    │
│ (local) │ (local)  │ (free)  │
└─────────┴──────────┴─────────┘
    ↓
Claude API (on-demand, paid)
```

**Local-first design:**
- Embeddings stored locally (ChromaDB)
- AST cached locally (tree-sitter)
- Only reasoning uses API
- Aggressive response caching

## Tech Stack

- **LLM:** Claude Sonnet/Haiku (Anthropic)
- **Embeddings:** OpenAI text-embedding-3-small
- **Vector DB:** ChromaDB (local)
- **AST Parser:** tree-sitter
- **CLI:** Typer + Rich
- **Languages:** Python, TypeScript, JavaScript, SQL

## Development Status

🚧 **Status:** Planning / Early Development

See [PROJECT-PLAN.md](./PROJECT-PLAN.md) for detailed implementation roadmap.

**Current Phase:** Foundation (Week 1-2)
- Setting up project structure
- Implementing file scanner
- Integrating tree-sitter
- Setting up ChromaDB

**Next Phase:** Q&A Feature (Week 3)

## Roadmap

- [x] Project planning
- [ ] Foundation (indexing, parsing, embedding)
- [ ] Q&A feature
- [ ] PR review feature
- [ ] Documentation generator
- [ ] Polish and optimization
- [ ] Public release

**Target completion:** 4-6 weeks

## Contributing

This is a personal learning project, but suggestions welcome! Open an issue if you have ideas.

## Why This Exists

Built to demonstrate:
- RAG (Retrieval-Augmented Generation) architecture
- Agent design (multi-step reasoning, tool use)
- Vector database integration
- Cost-effective AI engineering
- Real developer tooling

Perfect for portfolio because:
- Solves a real problem
- Shows production AI patterns
- Demonstrates cost optimization
- Can demo live (run it on this repo!)

## License

MIT License - see [LICENSE](./LICENSE)

## Author

Richard - [GitHub](https://github.com/yourusername)

---

**Status:** Under active development. Watch this space!
