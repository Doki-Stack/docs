# docs — High-Level Design

## Overview

The documentation website serves as the primary resource for users, contributors, and enterprise customers.

## Architecture

```
docs/
├── mkdocs.yml                 # MkDocs configuration
├── docs/
│   ├── index.md               # Landing page
│   ├── getting-started/
│   │   ├── quickstart.md
│   │   ├── installation.md
│   │   └── first-task.md
│   ├── architecture/
│   │   ├── overview.md
│   │   ├── mcp-servers.md
│   │   ├── agents.md
│   │   └── data-flow.md
│   ├── guides/
│   │   ├── building-mcp.md
│   │   ├── deployment.md
│   │   └── configuration.md
│   ├── api/
│   │   └── reference.md       # Auto-generated from OpenAPI
│   ├── enterprise/
│   │   ├── features.md
│   │   ├── licensing.md
│   │   └── support.md
│   └── contributing/
│       ├── guide.md
│       └── code-of-conduct.md
├── requirements.txt           # mkdocs-material, pymdown-extensions
└── README.md
```

## Documentation Sections

| Section | Audience | Content |
|---------|----------|---------|
| Getting Started | New users | Quickstart, installation, first task |
| Architecture | Engineers | System overview, data flow, components |
| Guides | Developers | Building MCPs, deployment, configuration |
| API Reference | Integrators | Auto-generated OpenAPI docs |
| Enterprise | Buyers | EE features, licensing, support |
| Contributing | Contributors | How to contribute, code standards |
