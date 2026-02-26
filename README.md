# Considra Official Templates

A [Considra](https://github.com/db207/considra) template tap providing pre-built governance templates for common organizational patterns.

## Installation

```bash
# Add this tap
considra tap-add db207/considra-templates

# List available templates
considra tap-templates

# Install a template pack
considra tap-install db207/considra-templates/startup-governance
```

## Available Templates

### startup-governance
Governance essentials for early-stage startups.
- **Personas**: Founder, Advisor
- **Processes**: Weekly Review, Decision-Making

### solo-dev
Lightweight governance for solo developers and indie hackers.
- **Personas**: Solo Developer
- **Processes**: Code Review, Release Process

### team-decision-making
Structured decision-making framework for teams.
- **Personas**: Facilitator, Devil's Advocate
- **Processes**: Structured Decision, Retrospective
- **Fleet Plans**: Decision Sprint (multi-agent coordination)

## Creating Your Own Tap

Any Git repository can be a Considra tap. Structure:

```
your-tap/
  considra-tap.yaml          # Tap metadata (name, author, description)
  templates/
    your-template/
      template.yaml           # Template manifest (name, description, version)
      personas/*.yaml          # Persona definitions
      processes/*.yaml         # Process definitions
      fleet-plans/*.yaml       # Fleet plan definitions
      constraints/*.md         # Constraint bundles
```

See the [Considra docs](https://github.com/db207/considra) for the full template specification.

## License

MIT
