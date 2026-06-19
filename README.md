# Apache Hop Development Skill

An AI-agent skill for building, modifying, and optimizing Apache Hop Workflows (`.hwf`) and Pipelines (`.hpl`). Contains exact XML schemas, structures, and integration patterns for all Apache Hop transforms and actions.

## Installation

This skill can be installed using the `skills` package manager:

```bash
npx skills install debortoliwines/skill-apache-hop-development
```

### Manual installation

For shared/global use across multiple agents or harnesses, clone the repository into a central skills directory, then symlink it into the skill directory used by your agent or harness global config:

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/debortoliwines/skill-apache-hop-development.git ~/.agents/skills/apache-hop-development

# Replace <harness-skills-dir> with the global skills directory for your agent or harness.
ln -s ~/.agents/skills/apache-hop-development <harness-skills-dir>/apache-hop-development
```

Alternatively, if you only want this skill available to one agent or harness, clone it directly into that harness's skills directory:

```bash
git clone https://github.com/debortoliwines/skill-apache-hop-development.git <harness-skills-dir>/apache-hop-development
```

## Usage

Ask your coding agent to use this skill when creating, editing, debugging, or reviewing Apache Hop workflows (`.hwf`) and pipelines (`.hpl`). The skill provides XML structure references, transform/action examples, and project standards so agents can produce Hop files that match expected layouts.

Example prompts:

- "Create an Apache Hop pipeline that reads a CSV, validates required fields, and writes clean rows to PostgreSQL."
- "Review this `.hpl` file for missing metadata, invalid transform structure, and naming issues."
- "Add error handling to this Hop workflow and route failures to a notification action."
- "Restructure this Hop pipeline to fit to the skill's standards"

## Features

- **Precise XML Generation**: Complete, tested XML structure references for all 114 Apache Hop transforms and actions.
- **Workflow & Pipeline Orchestration**: Step-by-step checklists for generating valid, production-ready `.hpl` and `.hwf` skeletons.
- **Bundled Reference Documentation**:
  - Apache Hop official user manual guides (as AsciiDoc).
  - Comprehensive suites of official integration test cases for transforms, databases, parameters, and workflow actions.
- **Standards Enforcement**: Guidelines for environment variables (e.g., `${PROJECT_HOME}`), metadata, logging, and naming conventions.

> **Note:** Standards listed in `STANDARDS.md` are defaults. Users are welcome to change them to suit their own work environment.
>
> **Development aid:** This skill is intended as a tool to speed up user development, not replace it. AI-generated Hop files and changes can be wrong, incomplete, or misaligned with project requirements. Users should always review changes made by AI before using them.

## License and third-party content

This project is licensed under the Apache License, Version 2.0. See `LICENSE`.

Original project content includes:

- `README.md`
- `SKILL.md`
- `STANDARDS.md`

Except for Apache Hop-derived or redistributed content identified below, all files in this repository are owned by De Bortoli Wines Pty Limited and are licensed under the Apache License, Version 2.0.

Generated reference guides derived from Apache Hop materials include:

- `REFERENCE.md`
- `TRANSFORMS_INPUT_OUTPUT.md`
- `TRANSFORMS_TRANSFORMS.md`
- `TRANSFORMS_LOOKUPS_JOINS.md`
- `TRANSFORMS_SCRIPTING_UTILS.md`

De Bortoli Wines Pty Limited owns original additions, organization, and generated commentary in these reference guides. Apache Hop-derived portions remain subject to the Apache License, Version 2.0 and the Apache Hop notice in `NOTICE`.

Redistributed Apache Hop content includes:

- `hop-user-manual/`
- `hop-actions-documentation/`
- `hop-database-documentation/`
- `hop-http-documentation/`
- `hop-parameters-documentation/`
- `hop-transform-documentation/`

Apache Hop content is licensed under the Apache License, Version 2.0 and retains its original ASF license headers where present. See `NOTICE`.

Apache Hop is an Apache Software Foundation project: <https://hop.apache.org/>  
Original source: <https://github.com/apache/hop>

## Structure

```
apache-hop-development/
├── SKILL.md                          # Main skill instructions for agents
├── STANDARDS.md                      # Structural layouts & development standards
├── REFERENCE.md                      # Complete structural references
├── TRANSFORMS_INPUT_OUTPUT.md        # Input & Output transform schemas
├── TRANSFORMS_TRANSFORMS.md          # Formatting & data transform schemas
├── TRANSFORMS_LOOKUPS_JOINS.md       # Lookup & join schemas
├── TRANSFORMS_SCRIPTING_UTILS.md     # Utility & scripting schemas
├── hop-user-manual/                  # Official user manual docs (AsciiDoc)
└── hop-*-documentation/              # Official integration test reference cases
```
