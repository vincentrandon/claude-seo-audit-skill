# SEO Audit Skill for Claude Code

A comprehensive SEO audit skill for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that performs full-stack website analysis — from keyword research to technical SEO — and generates a prioritized action plan with automated implementation.

## What It Does

When you say `/seo-audit` or ask Claude Code to audit your site's SEO, this skill orchestrates a multi-phase analysis:

1. **Data Collection** (parallel subagents)
   - Google Search Console analysis (top pages, queries, quick wins)
   - SerpAPI keyword research (8-12 queries across languages)
   - Codebase content inventory (meta tags, schemas, URL structure)

2. **Report Generation** — produces a comprehensive `seo-audit-report.md` with:
   - Executive summary
   - GSC performance analysis
   - Competitor landscape from SerpAPI
   - Technical SEO audit (meta, canonical, schema, hreflang, GEO)
   - 4-tier content strategy with keyword gap analysis
   - Prioritized action plan with KPI targets

3. **Implementation** (after your approval) — spawns a team of agents to fix issues in parallel:
   - `meta-optimizer` — rewrites all meta titles/descriptions
   - `technical-fixer` — fixes canonical URLs, hreflang, sitemaps
   - `schema-builder` — adds FAQ schemas, JSON-LD, GEO optimization
   - `content-creator` — creates new pages for keyword gaps

## Prerequisites

### Required MCP Servers

This skill relies on MCP (Model Context Protocol) servers for live data:

| MCP Server | Purpose | Required? |
|------------|---------|-----------|
| [SerpAPI](https://serpapi.com/) | Keyword research, competitor analysis, SERP data | **Yes** |
| [Google Search Console](https://search.google.com/search-console) | Live ranking data, impressions, CTR, quick wins | Recommended |
| Chrome DevTools | Visual page crawling | Optional |
| Google Analytics | Traffic and conversion data | Optional |

### Setting Up MCP Servers

**SerpAPI** (required):
```bash
# Get your API key at https://serpapi.com/
claude mcp add serpapi -- npx -y @anthropic/serpapi-mcp-server --api-key YOUR_SERPAPI_KEY
```

**Google Search Console** (recommended):
```bash
# Follow setup instructions for your GSC MCP server
claude mcp add gsc -- npx -y @anthropic/gsc-mcp-server --credentials /path/to/credentials.json
```

> Without SerpAPI, the skill will refuse to run — keyword research is foundational to the entire analysis.

## Installation

### Option 1: Install as a user-level skill (available in all projects)

```bash
# Clone the repo
git clone https://github.com/vincentrandon/claude-seo-audit-skill.git

# Copy the skill to your Claude Code skills directory
mkdir -p ~/.claude/skills/seo-audit
cp claude-seo-audit-skill/SKILL.md ~/.claude/skills/seo-audit/SKILL.md
```

### Option 2: Install as a project-level skill (available only in one project)

```bash
# Clone the repo
git clone https://github.com/vincentrandon/claude-seo-audit-skill.git

# Copy the skill to your project's skills directory
mkdir -p .claude/skills/seo-audit
cp claude-seo-audit-skill/SKILL.md .claude/skills/seo-audit/SKILL.md
```

### Option 3: Direct download (no git required)

```bash
# User-level
mkdir -p ~/.claude/skills/seo-audit
curl -o ~/.claude/skills/seo-audit/SKILL.md \
  https://raw.githubusercontent.com/vincentrandon/claude-seo-audit-skill/main/SKILL.md

# Or project-level
mkdir -p .claude/skills/seo-audit
curl -o .claude/skills/seo-audit/SKILL.md \
  https://raw.githubusercontent.com/vincentrandon/claude-seo-audit-skill/main/SKILL.md
```

## Usage

Once installed, start Claude Code in your project and run:

```
/seo-audit
```

Or simply ask:

```
Audit my website's SEO
```

```
Run an SEO audit on my site
```

```
Analyze my search rankings and suggest improvements
```

Claude Code will:
1. Check which MCP tools are available
2. Spawn parallel data collection agents
3. Generate a comprehensive report
4. Ask for your approval before implementing any changes
5. Spawn an implementation team to fix issues

## Output

The skill creates an `seo_audit/` directory in your project:

```
seo_audit/
├── data/
│   ├── gsc-pages.md          ← GSC top pages analysis
│   ├── gsc-queries.md        ← GSC top queries analysis
│   ├── gsc-quick-wins.md     ← Quick win opportunities
│   ├── serpapi-results.md     ← Full keyword research
│   └── content-inventory.md   ← Codebase SEO inventory
└── seo-audit-report.md       ← The main deliverable
```

> Add `seo_audit/` to your `.gitignore` — this is analysis data, not source code.

## How It Works

The skill uses Claude Code's agent orchestration to parallelize work:

```
Phase 0: Prerequisites check (verify MCP tools)
    │
    ├── Phase 1A: GSC subagent (writes gsc-*.md)
    ├── Phase 1B: SerpAPI subagent (writes serpapi-results.md)
    └── Phase 1C: Inventory subagent (writes content-inventory.md)
         │
Phase 2: Report generation (reads data/, writes report)
         │
Phase 3: User review & approval
         │
Phase 4: Implementation team (4 parallel agents)
```

Each phase runs in isolated subagents to manage context window limits — the lead agent only reads summaries, never raw MCP data.

## Customization

The skill is a single `SKILL.md` file. You can customize it by:

- **Adjusting the number of SerpAPI queries** (default: 8-12) in the Phase 1B section
- **Adding/removing report sections** in the Phase 2 report template
- **Changing the implementation agents** in the Phase 4 team structure
- **Modifying enforcement rules** (e.g., making GSC required instead of recommended)

## Compatibility

- **Claude Code**: Any version that supports skills (`.claude/skills/`)
- **MCP Servers**: Any SerpAPI and GSC MCP server implementations
- **Frameworks**: Works with any web framework (Django, Next.js, Rails, etc.) — the content inventory adapts to your codebase

## License

MIT
