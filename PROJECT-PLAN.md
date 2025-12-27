# Codebase Intelligence Agent — Project Plan

## Executive Summary

A cost-effective AI agent that understands your codebase and provides intelligent assistance through semantic search, code analysis, and LLM-powered reasoning. Designed to minimize API costs while maximizing developer productivity.

**Developer:** Richard
**Target completion:** 4-6 weeks (weekends)
**Estimated monthly cost:** £1-4 (usage-dependent, can be £0)
**Tech stack:** Python, ChromaDB, Claude API, tree-sitter, Typer

---

## 1. Project Goals

### Primary Objectives
1. Enable semantic Q&A about codebase architecture and patterns
2. Automate PR reviews against existing codebase patterns
3. Generate and maintain up-to-date documentation automatically
4. Minimize API costs through smart caching and local-first design
5. Build a portfolio-worthy project demonstrating agent architecture

### Success Criteria
- Answers architectural questions in <15 seconds
- Correctly identifies pattern violations in PR reviews >80% accuracy
- Index a 50K LOC codebase for <£0.50
- Monthly cost stays under £5 with regular usage
- Can run on its own repository (meta demonstration)

### Non-Goals (MVP)
- Real-time code completion (use Copilot for this)
- Multi-repository support (single repo focus)
- Web interface (CLI is sufficient)
- Multi-user support (single developer tool)

---

## 2. Core Value Proposition

### The Problem
Developers waste time:
- Searching for "how we implemented X"
- Understanding architectural decisions
- Remembering project conventions
- Reviewing PRs against inconsistent patterns
- Maintaining outdated documentation

### Current Solutions & Limitations
| Tool | Limitation |
|------|-----------|
| grep/ripgrep | Text search only, no semantic understanding |
| GitHub search | Keyword matching, no architectural reasoning |
| ChatGPT | Doesn't know your specific codebase |
| Copilot | Code completion, not code understanding |
| Static docs | Outdated, manual effort to maintain |

### This Solution
An agent that:
- ✅ Understands code semantically (embeddings + AST)
- ✅ Explores codebase autonomously (agentic reasoning)
- ✅ Learns project-specific patterns
- ✅ Costs almost nothing (local-first, API on-demand)
- ✅ Always up-to-date (re-index on demand)

---

## 3. Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    CLI Interface (Typer)                │
│  $ agent index                                          │
│  $ agent ask "how does auth work?"                      │
│  $ agent review PR#42                                   │
│  $ agent docs --generate                                │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                  Agent Orchestrator                     │
│  ┌────────────────────────────────────────────┐        │
│  │  1. Parse user intent                      │        │
│  │  2. Plan execution steps                   │        │
│  │  3. Select tools (search, read, analyze)   │        │
│  │  4. Execute with LLM reasoning             │        │
│  │  5. Format response                        │        │
│  └────────────────────────────────────────────┘        │
└─────────────────────────────────────────────────────────┘
          │               │              │
          ▼               ▼              ▼
    ┌──────────┐   ┌───────────┐   ┌──────────┐
    │  Vector  │   │    AST    │   │  GitHub  │
    │  Store   │   │  Parser   │   │   API    │
    │(ChromaDB)│   │(tree-sit) │   │          │
    │  LOCAL   │   │   LOCAL   │   │   FREE   │
    └──────────┘   └───────────┘   └──────────┘
          │               │              │
          └───────────────┴──────────────┘
                          │
                          ▼
                   ┌──────────────┐
                   │  Claude API  │
                   │ (on-demand)  │
                   │   PAID ££    │
                   └──────────────┘
```

### Key Design Principles

1. **Local-First:** Store embeddings, AST, metadata locally
2. **On-Demand API:** Only call Claude when user triggers action
3. **Smart Caching:** Cache LLM responses for repeated queries
4. **Incremental Updates:** Re-index only changed files
5. **Fail-Fast:** Clear error messages, no silent failures

---

## 4. Technology Stack

| Component | Technology | Justification | Cost |
|-----------|-----------|---------------|------|
| **CLI Framework** | Typer + Rich | Beautiful CLI, easy progress bars | Free |
| **Vector Database** | ChromaDB | Embeds locally, no server needed | Free |
| **Embeddings** | OpenAI text-embedding-3-small | Cheap, good quality (1536 dims) | £0.02/1M tokens |
| **LLM** | Claude Haiku/Sonnet | Haiku for simple, Sonnet for complex | £0.25-£3/1M tokens |
| **AST Parser** | tree-sitter | Multi-language, battle-tested | Free |
| **Git Integration** | GitPython | Read repo, diffs, history | Free |
| **GitHub API** | PyGithub | PR reviews, issues | Free (5K req/hr) |
| **HTTP Client** | httpx | Async support for API calls | Free |
| **Config** | python-dotenv | Environment management | Free |

### Language Support (MVP)
- Python (.py)
- TypeScript/JavaScript (.ts, .tsx, .js, .jsx)
- SQL (.sql)

Extensible to: Rust, Go, Java, etc. (tree-sitter supports 40+ languages)

---

## 5. Data Model

### 5.1 Local Storage Structure

```
~/.codebase-agent/
├── config.json              # User preferences
├── cache/
│   └── llm_responses.db     # SQLite cache of LLM responses
└── repos/
    └── {repo-hash}/
        ├── metadata.json    # Repo info, last indexed, file count
        ├── embeddings/      # ChromaDB storage
        │   └── chroma.sqlite3
        ├── ast/             # Parsed AST structures
        │   └── structures.json
        └── patterns.json    # Learned patterns (future enhancement)
```

### 5.2 Embedding Strategy

**What to embed:**
- File-level: Entire file content (for small files <500 lines)
- Chunk-level: Split large files into logical chunks (functions, classes)
- Metadata: File path, language, last modified, imports

**Embedding format:**
```json
{
  "id": "file:src/auth.ts:function:validateUser",
  "content": "function validateUser(credentials) { ... }",
  "metadata": {
    "file_path": "src/auth.ts",
    "type": "function",
    "name": "validateUser",
    "start_line": 23,
    "end_line": 45,
    "language": "typescript",
    "imports": ["bcrypt", "jsonwebtoken"]
  }
}
```

### 5.3 AST Storage

**Purpose:** Enable precise code navigation without re-parsing

```json
{
  "src/auth.ts": {
    "functions": [
      {
        "name": "validateUser",
        "params": ["credentials"],
        "return_type": "Promise<User>",
        "line": 23,
        "calls": ["bcrypt.compare", "jwt.sign"],
        "called_by": ["loginHandler"]
      }
    ],
    "classes": [],
    "imports": [
      {"module": "bcrypt", "items": ["compare"]},
      {"module": "jsonwebtoken", "items": ["sign"]}
    ],
    "exports": ["validateUser", "createSession"]
  }
}
```

### 5.4 LLM Response Cache

**Cache key:** `hash(query + relevant_files + model_version)`

```sql
CREATE TABLE llm_cache (
    cache_key TEXT PRIMARY KEY,
    query TEXT NOT NULL,
    response TEXT NOT NULL,
    model TEXT NOT NULL,
    tokens_used INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_accessed TIMESTAMP,
    access_count INTEGER DEFAULT 1
);

-- Invalidate cache when repo changes
CREATE INDEX idx_cache_created ON llm_cache(created_at);
```

**Cache invalidation:** Clear when repo is re-indexed

---

## 6. Core Features Specification

### 6.1 Indexing (`agent index`)

**Command:**
```bash
$ agent index [--force] [--incremental]
```

**Process:**
1. ✓ Detect git repository root
2. ✓ Read .gitignore to exclude files
3. ✓ Scan for supported file types
4. ✓ Parse each file with tree-sitter
5. ✓ Extract functions, classes, imports
6. ✓ Generate embeddings (batch API calls)
7. ✓ Store in ChromaDB
8. ✓ Save AST metadata
9. ✓ Generate summary report

**Output:**
```
Indexing repository: /path/to/repo

Scanning files...
├── Found 247 files (Python: 123, TypeScript: 98, SQL: 26)
├── Excluded: node_modules, .git, __pycache__ (12,847 files)
└── Total size: 45,892 lines

Parsing AST...
[████████████████████] 247/247

Generating embeddings...
├── Batching 247 files into 3 API calls
├── Tokens: 148,293
├── Cost: £0.29
└── [████████████████████] 100%

Storing in vector database...
✓ Indexed 247 files, 1,834 code blocks

Summary:
├── Functions: 456
├── Classes: 89
├── Imports analyzed: 1,247
└── Total cost: £0.29

Index saved to: ~/.codebase-agent/repos/abc123/

Next: Try 'agent ask "how does authentication work?"'
```

**Incremental indexing:**
```bash
$ agent index --incremental

Checking for changes since last index...
├── Modified: 3 files
├── Added: 1 file
├── Deleted: 0 files
└── Re-indexing 4 files only

Cost: £0.02
```

### 6.2 Q&A (`agent ask`)

**Command:**
```bash
$ agent ask "how does authentication work?"
$ agent ask "where is the user profile saved?" --verbose
```

**Agentic Process:**
1. ✓ Embed user query
2. ✓ Semantic search in ChromaDB (top 10 results)
3. ✓ Load AST metadata for context
4. ✓ Build context prompt with relevant code
5. ✓ Call Claude with structured prompt
6. ✓ Parse and format response
7. ✓ Cache response

**Prompt Template:**
```
You are a code analysis assistant helping a developer understand their codebase.

Repository: {repo_name}
Question: {user_query}

Relevant code blocks found:
{code_blocks_with_metadata}

AST context:
{function_calls_and_dependencies}

Instructions:
1. Answer the question concisely (2-3 paragraphs max)
2. Reference specific files and line numbers
3. Explain the flow or pattern
4. Suggest related areas to explore
5. Format with markdown

Response format:
# Summary
[2-3 sentence overview]

# Details
[Explanation with code references]

# Key Files
- file.ts:line - description
- other.ts:line - description

# Related
[What else might be relevant]
```

**Output Example:**
```bash
$ agent ask "how does authentication work?"

Analyzing codebase for: authentication

# Summary
Authentication uses NextAuth.js with a custom JWT strategy. Users
authenticate via email/password, receive a JWT token stored in an
HTTP-only cookie, and protected routes verify the token via middleware.

# Details
The authentication flow starts at the login API route
(src/app/api/auth/login/route.ts:12) which accepts credentials.

The credentials are validated using the validateUser function
(src/lib/auth.ts:23-45) which:
1. Queries the database for user by email
2. Compares password hash using bcrypt
3. Returns user object or null

If valid, a JWT token is created (src/lib/auth.ts:52) with a 7-day
expiration and returned to the client. The token is stored in an
HTTP-only cookie for security.

Protected routes are guarded by middleware (src/middleware.ts:8-24)
which verifies the JWT signature on every request.

# Key Files
- src/app/api/auth/login/route.ts:12 - Login endpoint
- src/lib/auth.ts:23 - Credential validation
- src/lib/auth.ts:52 - JWT token creation
- src/middleware.ts:8 - Route protection

# Related
- User model: src/lib/database/models/User.ts:5
- Session storage: In-memory (no database persistence)
- Token refresh: Not implemented (consider adding for better UX)

💡 Tip: Token expiry is configured at src/lib/auth.ts:55

[Tokens used: 2,847 | Cost: £0.08 | Cached: No]
```

### 6.3 PR Review (`agent review`)

**Command:**
```bash
$ agent review PR#42
$ agent review --diff main..feature-branch
$ agent review --files src/auth.ts src/middleware.ts
```

**Process:**
1. ✓ Fetch PR diff via GitHub API (or git diff)
2. ✓ Parse changed files and hunks
3. ✓ For each changed file:
   - Find similar files in codebase
   - Extract patterns (imports, error handling, structure)
4. ✓ Build comparison prompt
5. ✓ Call Claude for analysis
6. ✓ Format findings by severity

**Prompt Template:**
```
You are a code reviewer analyzing a PR against existing codebase patterns.

PR: #{pr_number}
Files changed: {file_count}

Changed code:
{diff_with_context}

Existing patterns in similar files:
{pattern_examples}

Review for:
1. Pattern consistency (does it match existing code style?)
2. Missing patterns (error handling, validation, logging)
3. Potential bugs (type errors, null checks, edge cases)
4. Architecture violations (wrong layer, tight coupling)

Severity levels:
- 🔴 Critical: Bugs, security issues, breaks patterns significantly
- ⚠️ Warning: Pattern violations, missing best practices
- ℹ️ Info: Suggestions, optimizations

Output format:
{
  "summary": "Brief PR assessment",
  "issues": [
    {
      "severity": "warning",
      "file": "src/auth.ts",
      "line": 23,
      "issue": "Missing error handling",
      "suggestion": "Add try/catch like similar file X",
      "example_file": "src/users.ts:45"
    }
  ],
  "good_patterns": ["List things done well"],
  "overall_risk": "low|medium|high"
}
```

**Output Example:**
```bash
$ agent review PR#42

Reviewing PR #42: "Add user profile settings"
Files changed: 5 (+247, -89)

🔍 Analysis Results

Pattern Violations:
🔴 Critical: Direct database access in component
   File: src/components/ProfileForm.tsx:67
   Issue: Database call in component (await db.users.update(...))
   Pattern: API routes for DB operations (see src/components/ProductCard.tsx:23)
   Fix: Move logic to /api/profile/route.ts

⚠️ Warning: Inconsistent error handling
   File: src/app/api/profile/route.ts:34
   Issue: Throws generic Error, not ApiError
   Pattern: We use ApiError class with status codes (see src/app/api/users/route.ts:15)
   Fix: throw new ApiError('Invalid profile data', 400)

⚠️ Warning: Missing input validation
   File: src/app/api/profile/route.ts:12
   Issue: No request body validation before DB update
   Pattern: Use Zod schemas (see src/lib/validators/user.ts:8)
   Fix: Validate with profileUpdateSchema

ℹ️ Info: Inline styles used
   File: src/components/ProfileForm.tsx:34-37
   Issue: Style object defined inline
   Pattern: Tailwind utility classes (see src/components/Button.tsx:8)
   Suggestion: Replace with className="flex flex-col gap-4"

Good Patterns Found:
✓ TypeScript types properly defined
✓ React hooks used correctly
✓ Proper loading state management
✓ Accessible form labels

Overall Risk: Medium
Reason: Works but violates architectural patterns. Database logic in
component is the main concern - could cause inconsistent data handling.

Recommendation: Request changes
Priority fixes:
1. Move DB logic to API route
2. Add input validation
3. Use ApiError pattern

[Tokens used: 4,521 | Cost: £0.13]
```

### 6.4 Documentation Generation (`agent docs`)

**Command:**
```bash
$ agent docs --generate
$ agent docs --format markdown
$ agent docs --sections architecture,api,setup
```

**Process:**
1. ✓ Analyze entire codebase structure
2. ✓ Identify architectural patterns
3. ✓ Map dependencies and data flow
4. ✓ Generate Mermaid diagrams
5. ✓ Create structured documentation
6. ✓ Write to docs/ folder

**Generated Docs:**
```
docs/
├── ARCHITECTURE.md      # System overview, patterns, diagrams
├── API.md               # API endpoints, parameters, examples
├── SETUP.md             # Installation, configuration
└── COMPONENTS.md        # Component hierarchy, props
```

**Output:**
```bash
$ agent docs --generate

Analyzing codebase architecture...

Scanning structure...
├── Entry points: 3
├── API routes: 12
├── Components: 47
├── Utilities: 23
└── Database models: 8

Identifying patterns...
✓ Framework: Next.js 14 (App Router)
✓ State: Zustand + React Context
✓ Styling: Tailwind CSS
✓ Database: Supabase PostgreSQL
✓ Auth: NextAuth.js

Generating documentation...
├── ARCHITECTURE.md (2,847 tokens)
├── API.md (1,923 tokens)
├── SETUP.md (1,234 tokens)
└── COMPONENTS.md (3,456 tokens)

✓ Documentation generated in docs/

Preview: docs/ARCHITECTURE.md
[Shows first 20 lines]

[Total cost: £0.27]
```

---

## 7. Cost Analysis (Realistic Numbers)

### One-Time Indexing Costs

| Repo Size | Files | LOC | Tokens | Embedding Cost | Initial Analysis | Total |
|-----------|-------|-----|--------|----------------|------------------|-------|
| Small | 50 | 5K | 15K | £0.003 | £0.05 | **£0.05** |
| Medium | 250 | 50K | 150K | £0.03 | £0.15 | **£0.18** |
| Large | 1000 | 200K | 600K | £0.12 | £0.40 | **£0.52** |

### Per-Use Costs

| Action | Avg Tokens | Haiku Cost | Sonnet Cost | Recommended Model |
|--------|-----------|-----------|-------------|-------------------|
| Simple Q&A | 3K | £0.001 | £0.009 | Haiku |
| Complex Q&A | 8K | £0.002 | £0.024 | Sonnet |
| PR Review (small) | 5K | £0.001 | £0.015 | Sonnet |
| PR Review (large) | 15K | £0.004 | £0.045 | Sonnet |
| Doc generation | 10K | £0.003 | £0.030 | Sonnet |

### Monthly Cost Scenarios

**Light usage** (5 questions, 2 PR reviews):
- 5 × £0.009 + 2 × £0.015 = **£0.08/month**

**Medium usage** (20 questions, 5 PR reviews, 1 doc gen):
- 20 × £0.009 + 5 × £0.015 + 1 × £0.030 = **£0.29/month**

**Heavy usage** (50 questions, 10 PR reviews, 4 doc gens):
- 50 × £0.009 + 10 × £0.015 + 4 × £0.030 = **£1.02/month**

**With 50% cache hit rate:** Divide by 2 = **£0.04 - £0.51/month**

### Cost Optimizations

1. **Cache aggressively:** 50-70% hit rate expected
2. **Use Haiku for simple queries:** 10x cheaper
3. **Batch embeddings:** £0.02/1M tokens
4. **Local-first:** Vector search costs £0
5. **Smart chunking:** Only send relevant code to LLM

---

## 8. Development Phases

### Phase 1: Foundation (Week 1-2)
**Goal:** Index a codebase and search it

- [ ] Set up Python project structure
- [ ] Implement file scanner with .gitignore support
- [ ] Integrate tree-sitter for AST parsing (Python, TypeScript)
- [ ] Set up ChromaDB local storage
- [ ] Implement batch embedding generation
- [ ] Build basic CLI with Typer
- [ ] Test indexing on a small repo (<100 files)

**Deliverable:** Can run `agent index` successfully

**Time estimate:** 8-12 hours
**Risk:** Low - well-established libraries

---

### Phase 2: Q&A Feature (Week 3)
**Goal:** Ask questions and get answers

- [ ] Implement semantic search over embeddings
- [ ] Build context assembly from search results
- [ ] Design prompt templates for Q&A
- [ ] Integrate Claude API with retry logic
- [ ] Format responses with Rich
- [ ] Add response caching (SQLite)
- [ ] Test with 10 sample questions

**Deliverable:** Can run `agent ask "question"` and get relevant answers

**Time estimate:** 6-10 hours
**Risk:** Medium - prompt engineering required

---

### Phase 3: PR Review (Week 4-5)
**Goal:** Review code changes

- [ ] Integrate GitHub API (PyGithub)
- [ ] Implement git diff parsing
- [ ] Extract patterns from existing code
- [ ] Build comparison prompts
- [ ] Parse structured review output (JSON)
- [ ] Format review with severity levels
- [ ] Test on 3-5 real PRs

**Deliverable:** Can run `agent review PR#123`

**Time estimate:** 10-14 hours
**Risk:** Medium - pattern extraction is complex

---

### Phase 4: Documentation Generator (Week 6)
**Goal:** Auto-generate docs

- [ ] Analyze codebase architecture
- [ ] Identify framework/patterns
- [ ] Generate Mermaid diagrams
- [ ] Create documentation templates
- [ ] Write markdown files
- [ ] Test on own repository

**Deliverable:** Can run `agent docs --generate`

**Time estimate:** 8-12 hours
**Risk:** Low - straightforward LLM task

---

### Phase 5: Polish & Optimization (Week 7-8)
**Goal:** Production-ready

- [ ] Add comprehensive error handling
- [ ] Implement incremental indexing
- [ ] Add progress bars and better UX
- [ ] Write tests (pytest)
- [ ] Optimize prompt tokens
- [ ] Add configuration file support
- [ ] Write project README
- [ ] Document API usage

**Deliverable:** Ready for public GitHub release

**Time estimate:** 12-16 hours
**Risk:** Low - polish work

---

## 9. Error Handling Strategy

### Design Principles
1. **Fail fast with clear messages** - No silent failures
2. **Graceful degradation** - Work offline when possible
3. **Retry with backoff** - Handle transient API errors
4. **User-actionable errors** - Tell users how to fix

### Error Scenarios

| Error | Cause | Handling |
|-------|-------|----------|
| **API key missing** | No .env file | Show setup instructions, exit |
| **API rate limit** | Too many requests | Retry with exponential backoff, show wait time |
| **API timeout** | Network/service issue | Retry 3 times, fall back to cached response if available |
| **Malformed LLM response** | JSON parsing fails | Log raw response, retry with adjusted prompt |
| **No git repo** | Not in a git directory | Clear error: "Run from git repository root" |
| **Unsupported file type** | .go, .java, etc. | Skip with warning, continue indexing |
| **Corrupted index** | ChromaDB data corrupt | Offer to rebuild: `agent index --force` |
| **Large file** | >10K lines | Chunk into smaller pieces, warn if >50K lines |

### Implementation

```python
# Example error handling pattern
from tenacity import retry, stop_after_attempt, wait_exponential
from anthropic import APIError, RateLimitError

@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=2, max=10),
    retry=retry_if_exception_type(RateLimitError)
)
def call_claude(prompt: str) -> str:
    try:
        response = client.messages.create(...)
        return parse_response(response)
    except RateLimitError as e:
        console.print(f"[yellow]Rate limited, retrying in {e.retry_after}s...")
        raise  # Trigger retry
    except APIError as e:
        console.print(f"[red]API error: {e}")
        # Check cache for this query
        if cached := get_cache(prompt):
            console.print("[yellow]Using cached response")
            return cached
        raise
    except json.JSONDecodeError:
        console.print("[red]Invalid response format, retrying...")
        raise
```

---

## 10. Testing Strategy

### Unit Tests
```python
# tests/test_parser.py
def test_parse_python_functions():
    code = "def foo(): pass"
    ast = parse_file(code, "python")
    assert len(ast.functions) == 1
    assert ast.functions[0].name == "foo"

# tests/test_embeddings.py
def test_batch_embeddings():
    texts = ["code block 1", "code block 2"]
    embeddings = generate_embeddings(texts)
    assert len(embeddings) == 2
    assert len(embeddings[0]) == 1536  # text-embedding-3-small

# tests/test_cache.py
def test_cache_hit():
    cache_set("key", "value")
    assert cache_get("key") == "value"
    assert cache_hit_rate() > 0
```

### Integration Tests
```python
# tests/integration/test_indexing.py
def test_index_sample_repo(tmp_path):
    # Create fake repo
    repo = create_test_repo(tmp_path)

    # Index it
    result = index_repository(repo)

    assert result.files_indexed > 0
    assert result.embeddings_created > 0
    assert result.cost < 0.10

# tests/integration/test_qa.py
def test_ask_question_with_context():
    # Index test repo
    index_repository(TEST_REPO)

    # Ask question
    response = ask("how does authentication work?")

    assert "auth" in response.lower()
    assert len(response.key_files) > 0
    assert response.tokens_used > 0
```

### Manual Testing Checklist
- [ ] Index a fresh repo (no prior data)
- [ ] Re-index same repo (incremental)
- [ ] Ask 5 different question types
- [ ] Review a PR with pattern violations
- [ ] Generate docs for unknown codebase
- [ ] Test with no API key (should error clearly)
- [ ] Test with malformed .env (should error clearly)
- [ ] Test with 10K+ line file (should chunk)
- [ ] Test offline mode (cache hits)
- [ ] Test on Windows, Mac, Linux

---

## 11. Security & Privacy

### API Keys
```bash
# .env file (gitignored)
ANTHROPIC_API_KEY=sk-ant-xxxxx
OPENAI_API_KEY=sk-xxxxx
GITHUB_TOKEN=ghp_xxxxx  # Optional, for higher rate limits
```

**Security measures:**
- Store in .env, never commit
- Validate on startup
- Mask in logs/errors
- Use environment variable override

### Data Privacy

**What leaves your machine:**
- Code snippets sent to LLM (only relevant blocks, not entire files)
- File paths and metadata (for context)
- Embeddings (sent to OpenAI, not stored by them per policy)

**What stays local:**
- All embeddings (ChromaDB)
- AST structures
- Full codebase
- LLM response cache

**Sensitive code handling:**
```python
# Config: Exclude sensitive patterns
EXCLUDED_PATTERNS = [
    "**/.env*",
    "**/secrets/**",
    "**/credentials/**",
    "**/*.key",
    "**/*.pem"
]
```

### GitHub Token Scopes
```
Required: public_repo (for public repos)
Optional: repo (for private repos - user choice)
```

---

## 12. Configuration

### User Config File
```json
// ~/.codebase-agent/config.json
{
  "default_model": "claude-sonnet-4-20250514",
  "fallback_model": "claude-haiku-4-20250514",
  "max_context_tokens": 8000,
  "embedding_model": "text-embedding-3-small",
  "cache_ttl_days": 7,
  "excluded_patterns": [
    "**/node_modules/**",
    "**/.git/**",
    "**/dist/**",
    "**/build/**"
  ],
  "languages": {
    "python": { "enabled": true, "max_file_size": 50000 },
    "typescript": { "enabled": true, "max_file_size": 50000 },
    "javascript": { "enabled": true, "max_file_size": 50000 },
    "sql": { "enabled": true, "max_file_size": 10000 }
  },
  "review": {
    "severity_threshold": "warning",
    "include_suggestions": true,
    "compare_similar_files": true
  },
  "docs": {
    "generate_diagrams": true,
    "output_dir": "docs/",
    "sections": ["architecture", "api", "setup", "components"]
  }
}
```

### Per-Repo Config
```json
// .codebase-agent.json (in repo root)
{
  "name": "My Project",
  "exclude_additional": [
    "legacy/**",
    "deprecated/**"
  ],
  "custom_patterns": {
    "error_handling": "Use ApiError class",
    "validation": "Use Zod schemas",
    "database": "Use service classes, no direct queries"
  }
}
```

---

## 13. File Structure

```
codebase-intelligent-agent/
├── README.md
├── PROJECT-PLAN.md           # This file
├── pyproject.toml            # Poetry dependencies
├── .env.example              # Template for API keys
├── .gitignore
│
├── src/
│   ├── __init__.py
│   ├── main.py               # CLI entry point
│   │
│   ├── agent/
│   │   ├── __init__.py
│   │   ├── orchestrator.py  # Main agent logic
│   │   ├── tools.py          # Tool implementations
│   │   └── prompts.py        # LLM prompt templates
│   │
│   ├── indexing/
│   │   ├── __init__.py
│   │   ├── scanner.py        # File system scanner
│   │   ├── parser.py         # Tree-sitter AST parsing
│   │   ├── embeddings.py     # Embedding generation
│   │   └── storage.py        # ChromaDB interface
│   │
│   ├── qa/
│   │   ├── __init__.py
│   │   ├── search.py         # Semantic search
│   │   ├── context.py        # Context assembly
│   │   └── formatter.py      # Response formatting
│   │
│   ├── review/
│   │   ├── __init__.py
│   │   ├── github.py         # GitHub API client
│   │   ├── differ.py         # Git diff parsing
│   │   ├── patterns.py       # Pattern extraction
│   │   └── analyzer.py       # Review generation
│   │
│   ├── docs/
│   │   ├── __init__.py
│   │   ├── analyzer.py       # Codebase analysis
│   │   ├── generator.py      # Doc generation
│   │   └── templates/        # Markdown templates
│   │
│   ├── llm/
│   │   ├── __init__.py
│   │   ├── client.py         # Claude/OpenAI clients
│   │   ├── cache.py          # Response caching
│   │   └── prompts.py        # Prompt engineering
│   │
│   └── utils/
│       ├── __init__.py
│       ├── config.py         # Config management
│       ├── errors.py         # Custom exceptions
│       └── console.py        # Rich console utilities
│
├── tests/
│   ├── unit/
│   │   ├── test_parser.py
│   │   ├── test_embeddings.py
│   │   └── test_search.py
│   ├── integration/
│   │   ├── test_indexing.py
│   │   ├── test_qa.py
│   │   └── test_review.py
│   └── fixtures/
│       └── sample_repo/      # Test repository
│
├── docs/                     # Generated by agent on itself
│   ├── ARCHITECTURE.md
│   ├── API.md
│   └── SETUP.md
│
└── scripts/
    ├── setup.sh              # Initial setup
    └── demo.sh               # Demo commands
```

---

## 14. Success Metrics

### Technical Metrics
- **Indexing speed:** <30 seconds for 250 files
- **Query response time:** <15 seconds for complex questions
- **Cache hit rate:** >50% for repeated queries
- **Categorization accuracy:** >80% (Q&A relevance)
- **Pattern detection:** >80% (PR review accuracy)

### Cost Metrics
- **Initial index:** <£0.50 for 50K LOC
- **Per query:** <£0.15 average
- **Monthly usage:** <£5 with regular use
- **Incremental re-index:** <£0.05

### User Experience Metrics
- **Time saved per query:** 10-20 minutes (vs manual search)
- **PR review time:** 5 minutes (vs 20-30 minutes manual)
- **Doc generation:** 10 minutes (vs 2-3 hours manual)

### Portfolio Metrics
- ✅ Demonstrates RAG architecture
- ✅ Shows agent reasoning (tool use, multi-step planning)
- ✅ Real developer tooling (not toy project)
- ✅ Cost optimization (important for production AI)
- ✅ Can demo live (on this repo itself)

---

## 15. Future Enhancements (Post-MVP)

### Phase 2 Features
1. **Multi-repo support:** Analyze across multiple related repos
2. **Pattern learning:** Learn from user corrections
3. **Custom rules:** User-defined review rules
4. **Web UI:** Simple web interface for non-CLI users
5. **CI/CD integration:** Auto-review PRs in GitHub Actions
6. **Slack/Discord bot:** Ask questions from chat
7. **Code refactoring suggestions:** Not just review, but propose changes
8. **Dependency analysis:** Visualize call graphs

### Advanced Features
1. **Local LLM support:** Ollama integration for £0 cost
2. **Incremental learning:** Improve embeddings based on usage
3. **Team features:** Shared knowledge base
4. **Performance profiling:** Identify slow functions
5. **Security scanning:** Pattern-based vuln detection
6. **Migration assistant:** "How would I migrate from X to Y?"

---

## 16. Competitive Analysis

| Tool | Strength | Weakness | This Agent's Edge |
|------|----------|----------|-------------------|
| **GitHub Copilot** | Code completion, inline suggestions | Doesn't understand architecture, expensive ($10/mo) | Understands YOUR patterns, 10x cheaper |
| **Cursor AI** | AI-powered IDE | Requires IDE switch, $20/mo | CLI works with any editor |
| **ChatGPT Code Interpreter** | General coding help | No codebase context, must paste code | Knows your entire codebase |
| **Amazon CodeWhisperer** | AWS integrated | Generic suggestions, no codebase learning | Learns your specific patterns |
| **Sourcegraph Cody** | Enterprise search | Complex setup, expensive for teams | Simple CLI, single developer |
| **Tabnine** | Autocomplete | No reasoning/Q&A | Conversational understanding |

**Unique Position:** Only tool that combines codebase understanding + autonomous reasoning + sub-£5/month cost

---

## 17. Demo Script (For Portfolio)

```bash
# 1. Clone this repo
git clone https://github.com/yourusername/codebase-intelligent-agent
cd codebase-intelligent-agent

# 2. Install
pip install -e .
cp .env.example .env
# Add your API keys to .env

# 3. Index this repository (meta!)
agent index

# Output shows:
# ✓ Indexed 45 files, 234 code blocks
# Cost: £0.12

# 4. Ask about the codebase
agent ask "how does the indexing process work?"

# Output explains the multi-step indexing with file references

# 5. Review a sample PR
agent review PR#1  # Pre-created demo PR

# Output shows pattern-based review

# 6. Generate documentation
agent docs --generate

# Creates docs/ folder with architecture, API docs

# 7. Try it on your own code!
cd ~/your-project
agent index
agent ask "how does X work?"
```

---

## 18. Definition of Done (MVP)

The project is complete when:

1. ✅ Can index a 50K LOC codebase in <60 seconds for <£0.50
2. ✅ Can answer architectural questions with relevant file references
3. ✅ Can review PRs and identify pattern violations
4. ✅ Can generate basic documentation (README, architecture)
5. ✅ Has error handling for common failures (no API key, network errors)
6. ✅ Has basic caching to reduce repeated API costs
7. ✅ Works on this repository itself (self-referential demo)
8. ✅ Has README with setup instructions and examples
9. ✅ Is published on GitHub with MIT license
10. ✅ Monthly cost <£5 with regular usage

---

## 19. Risk Assessment

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|-----------|
| **API costs exceed budget** | Medium | High | Implement aggressive caching, use Haiku for simple tasks, set spending alerts |
| **LLM responses low quality** | Medium | High | Iterate on prompts, use examples, implement response validation |
| **Slow indexing on large repos** | Low | Medium | Implement incremental indexing, parallel processing, show progress |
| **tree-sitter parsing errors** | Low | Low | Fallback to basic text extraction, skip unparseable files |
| **Cache invalidation bugs** | Medium | Low | Clear cache on re-index, add manual cache clear command |
| **GitHub API rate limits** | Low | Medium | Cache PR data, use authenticated API (5K vs 60 req/hr) |
| **User adoption (portfolio)** | Low | High | Excellent docs, live demo, demo video, blog post |

---

## 20. Learning Outcomes

Building this project demonstrates:

1. **RAG (Retrieval-Augmented Generation):** Core AI engineering pattern
2. **Vector databases:** Embeddings, semantic search, ChromaDB
3. **Agent architecture:** Tool use, multi-step reasoning, orchestration
4. **LLM engineering:** Prompt design, response parsing, cost optimization
5. **AST parsing:** Code analysis, tree-sitter, multi-language support
6. **API integration:** Claude API, GitHub API, error handling
7. **CLI development:** Typer, Rich, user experience
8. **Cost optimization:** Caching, batching, local-first design

**Portfolio value:** Shows you can build production-grade AI tooling, not just use AI APIs

---

## References

- **Claude API:** https://docs.anthropic.com/
- **OpenAI Embeddings:** https://platform.openai.com/docs/guides/embeddings
- **ChromaDB:** https://docs.trychroma.com/
- **tree-sitter:** https://tree-sitter.github.io/tree-sitter/
- **Typer:** https://typer.tiangolo.com/
- **PyGithub:** https://pygithub.readthedocs.io/

---

*Document version: 1.0*
*Created: December 2024*
*Author: Richard*
*Estimated completion: 4-6 weeks*
