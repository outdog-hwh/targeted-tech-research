# Targeted Technical Solution Deep-Dive Research Skill

An AI agent skill for comprehensive deep technical research on vendor-specific technical solutions and products.

## What It Does

Performs structured technical research covering four core modules:
- **Hardware Breakdown** - Module-level component analysis
- **Software Breakdown** - Layered architecture and algorithm analysis
- **Hardware-Software Co-Design** - Full-link closed-loop principles
- **Technical Benchmarking** - Feature extraction and industry comparison

## Key Features

- **Fact/Derivation Distinction** - Every claim is annotated as `[Public: Source]`, `[Derived]`, or `[Info Missing]`
- **Progressive Deep-Dive** - 5-step workflow from reconnaissance to benchmarking
- **Credibility Scorecard** - Auto-generated fact-to-derivation ratio per chapter
- **Smart Scraping** - Auto-selects between static scraping and Playwright based on target site
- **Zero-LLM Enhancements** - Researcher's narrative, reproducible recipes, and evidence packages generated deterministically

## Quick Start

```
research [Vendor Full Name] [Solution Full Model] [Application Scenario] --quick
```

Example:
```
research Framatome "Reactor Pressure Vessel Bolt Tensioning Robot System" "Nuclear Refueling Outage" --quick
```

## Project Structure

```
targeted-tech-research/
├── SKILL.md                          # Main skill file (workflow + rules)
├── scripts/
│   ├── compress_content.py           # HTML cleaning & content compression
│   └── generate_narrative.py         # Researcher's narrative generator (zero LLM)
├── references/
│   ├── prompts.md                    # LLM prompt templates for each step
│   ├── rules.md                      # Execution rules & exception handling
│   └── dynamic_sites_whitelist.json  # Dynamic site whitelist for Playwright
├── hooks/
│   └── pre_flight_check.py           # Input validation & questionnaire
└── assets/
    └── report_template.md            # Report output template
```

## Dependencies

This skill delegates scraping tasks to:
- `web-scraper` - Lightweight static HTML scraping
- `playwright-scraper` - Dynamic/JavaScript-rendered page scraping

Both must be available in your agent environment.

## Output Format

Generates a structured Markdown report:
```
# [Vendor] - [Solution Model] Technical Research Report
├── Executive Summary (≤100 words)
├── Chapter 1: Overall Architecture & Information Boundaries
├── Chapter 2: Hardware System Deep-Dive
├── Chapter 3: Software System Deep-Dive
├── Chapter 4: Hardware-Software Co-Design Principles
├── Chapter 5: Technical Features & Benchmarking (incl. Credibility Scorecard)
├── Appendix A: Information Gaps
├── Appendix B: Reproducible Research Recipe
├── Appendix C: Researcher's Narrative
└── Appendix D: Source Attribution Summary
```

## Design Principles

Follows Harness Engineering principles:
- **Reliability** - Pre-flight validation, graceful degradation
- **Controllability** - User-configurable granularity, terminology depth, research priority
- **Measurability** - Execution metadata, credibility scoring, gap tracking

## License

MIT License - see [LICENSE](LICENSE) for details.
