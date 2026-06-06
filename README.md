# My Articles

A personal repository for writing and publishing tech articles. Each article lives in its own self-contained folder under `technical-articles/`.

## Articles

| Article | Status | Platform |
|---------|--------|----------|
| [Codified Governance: Building Software the Correct Way with AI-Native SDLC](technical-articles/2026-06-codified-governance-ai-sdlc/codified-governance-ai-sdlc.md) | Draft | Medium |
| [Monitoring Open Banking & Open Finance Systems](technical-articles/2026-06-open-banking-observability-series/open-banking-observability-series.md) | In Progress (1/5 parts) | Medium |

## Structure

```
my-articles/
├── technical-articles/          # All published and in-progress articles
│   └── YYYY-MM-article-slug/   # One folder per article
│       ├── article-slug.md     # The article (with YAML frontmatter)
│       ├── 01-discovery/       # Research notes and brain dumps
│       ├── 02-architecture/    # Outline and design decisions
│       └── 03-review/          # Feedback and style guides
└── templates/
    └── _template/              # Copy this to start a new article
```

## Starting a New Article

1. Copy `templates/_template/` and rename it to `YYYY-MM-your-slug`
2. Move it into `technical-articles/`
3. Fill in the frontmatter in `article-slug.md`
4. Create a branch: `git checkout -b draft/your-slug`
