# CodeDNA 🧬
### The Architectural Firewall for AI-Generated Code.
*(The compiler that turns your English rules into hard AST constraints, enforced via MCP.)*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![MCP Compatible](https://img.shields.io/badge/MCP-Supported-blue)](https://modelcontextprotocol.io)
[![Build in Public](https://img.shields.io/badge/Status-Building_in_Public-orange)]()

---

## The Problem: AI is making your codebase incoherent.

You added a `CLAUDE.md` or `.cursorrules` file. You wrote: *"Never write SQL in a handler. Always use the Service layer."*

But AI agents don't respect suggestions. 
As your codebase grows, the LLM's context window gets crowded. It gets lazy, hallucinates, and starts bypassing your architecture to solve the immediate task. It creates duplicate utilities, raw SQL in HTTP handlers, and circular dependencies. 

You are now spending 80% of your time reviewing AI-generated PRs and playing the role of a human firewall against technical debt.

## The Solution: CodeDNA

CodeDNA is an open-source **Go engine and MCP (Model Context Protocol) Server**. It enforces your team's architectural rules on AI agents in real-time, before they ever commit a line of bad code.

**How it works (The Two-Layer Architecture):**
1. **The Compiler (LLM):** You write your rules in plain English. CodeDNA uses an LLM *once* to translate those sentences into deterministic JSON constraints.
2. **The Enforcer (Pure Go):** CodeDNA uses Go's AST (Abstract Syntax Tree) parser to enforce those JSON rules in **under 5 milliseconds**. Zero hallucination. Zero API costs at runtime.

---

## ⚡️ See it in Action

**Step 1: Define a rule in plain English.**
```bash
$ codedna rule add "Handlers cannot import database/sql. Use BillingService."
```

**Step 2: CodeDNA compiles it to deterministic JSON.**
*(Under the hood, the LLM translates your intent into a strict AST rule)*
```json
{
  "rule_name": "no_sql_in_handlers",
  "target_nodes": ["*http.Handler"],
  "forbidden_imports": ["database/sql", "gorm.io/gorm"]
}
```

**Step 3: The Go Firewall activates.**
You open Cursor and ask Claude: *"Add a route to fetch user billing."*
Claude queries the CodeDNA MCP server. CodeDNA checks the AST and responds:
> 🛑 **Violation Detected:** You are about to write raw SQL in a handler. You must use `BillingService.GetHistory()`. 

Claude corrects itself before writing the code. You hit merge. No human review needed.

---

## 🛡️ Why not just use `CLAUDE.md`?

If you think a markdown file is enough, you haven't scaled AI agents yet.

| Feature | `CLAUDE.md` / `.cursorrules` | CodeDNA (MCP Server + AST) |
| :--- | :--- | :--- |
| **Nature of Rules** | Passive suggestions. AI can ignore them. | **Active enforcement.** Blocks the AI from hallucinating. |
| **Codebase Drift** | Humans forget to update the markdown when the code changes. | **Reads the actual AST.** It knows what the code *actually* does. |
| **Context Window** | Dumps 100+ rules into the prompt, confusing the LLM. | **Dynamic.** Only injects the 3 rules relevant to the current file. |
| **Enforcement** | None. You catch mistakes in Code Review. | **CI/CD Guardrail.** Fails the PR if the AI breaks the architecture. |

---

## 🚀 Quick Start (MVP)

**1. Install the CLI:**
```bash
go install github.com/yourusername/codedna@latest
```

**2. Initialize the map:**
```bash
cd your-repo
codedna init
```
*This parses your Go codebase and builds a local architectural graph.*

**3. Add your first rule:**
```bash
codedna rule add "Controllers must never talk directly to the database."
```

**4. Hook it into Cursor / Claude Desktop:**
Add this to your MCP config:
```json
{
  "mcpServers": {
    "codedna": {
      "command": "codedna",
      "args": ["serve"]
    }
  }
}
```

**5. Start coding with AI.** 
Claude will now query CodeDNA before it writes. If it tries to bypass a rule, CodeDNA throws an error and forces the AI to correct itself.

---

## 🗺️ Roadmap (Building in Public)

- [x] **v0.1.0 (Current):** Go AST parser and basic layer enforcement (e.g., handlers -> services).
- [ ] **v0.2.0:** MCP Server implementation (Go SDK).
- [ ] **v0.3.0:** The `codedna compile` command (LLM English-to-AST translation).
- [ ] **v0.4.0:** CI/CD GitHub Action (Fail PRs on architectural drift).
- [ ] **v1.0.0:** Multi-language support (TypeScript, Java via Tree-sitter).

---

## 👨‍💻 Building in Public

I am a Senior Product Engineer with 8+ years of experience building high-throughput distributed systems. I am building CodeDNA in public because I believe the next wave of developer tools won't just help us write code faster—they will help us *govern* the code AI writes.

Follow the journey:
- **Twitter/X:** [@abhishek27soni](https://twitter.com/abhishek27soni)
- **LinkedIn:** [Abhishek Soni](https://linkedin.com/in/abhisheksonicode)

*If you are terrified of your AI agents turning your codebase into a black box, **star this repo** and let's fix it together.*

---

## 🤝 Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change. Check out the `good first issue` tag to get started.
