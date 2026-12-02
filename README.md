# Event Architecture Blueprint

An Agent Skill for designing and reviewing producer/consumer contracts and delivery. Define what fact an event reports, when it can be published, how consumers handle failure, and how both sides evolve. A transport acknowledgement is not a business outcome.

## Installation

```bash
npx skills add happycloudwtf/event-architecture-blueprint
```

For manual installation, copy `SKILL.md` and `references/` into a folder named `event-architecture-blueprint` in your client's skills directory, such as `.agents/skills/`, `.claude/skills/`, or `.github/skills/` where supported. No broker, schema registry, or runtime is needed to use the skill.

## Usage

> Use Event Architecture Blueprint to review our shipment events. Show what happens if the publisher or consumer crashes, how to replay safely, and how to roll out the new contract without breaking existing consumers. Keep the current database and worker.

See the [skill](SKILL.md) for the design process and research sources, and the [manual scenarios](references/manual-scenarios.md) for failure and compatibility checks. Use [Workflow Blueprint](https://github.com/happycloudwtf/workflow-blueprint) for business states, guards, timers, and compensation. Browse the [Blueprint collection](https://github.com/happycloudwtf/codebase-blueprint/blob/main/BLUEPRINTS.md) for related skills.

## License

[MIT](LICENSE)
