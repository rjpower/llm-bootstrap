# llm-bootstrap

Structured instruction templates for guiding LLMs through common software development workflows.

## Usage

Reference a template when starting work to provide the LLM with a structured workflow. Each template contains checkbox steps that the LLM works through systematically.

## Available Templates

| Template | Category | Description |
|----------|----------|-------------|
| [research.md](templates/research.md) | research | Evaluate and compare toolkits/libraries for a project |
| [design.md](templates/design.md) | design | Create implementation design incorporating research findings |
| [implementation.md](templates/implementation.md) | implementation | Execute staged TDD implementation from design |
| [issue-fix.md](templates/issue-fix.md) | issue | Systematically diagnose and fix a reported bug |

## Template Format

Each template includes:
- YAML front matter with metadata (name, description, category)
- Structured sections with checkbox items
- Validation checkpoints before proceeding to next stages
