# Vibe Security Skills

Two lightweight agent skills for building more secure AI-assisted software:

**These skills are made for vibe coders. If you aren't a vibe coder, don't use
them.**

- **Forge** helps an agent apply secure coding practices at the start of a task.
- **Specter** reviews changes for security risks after implementation, or
  performs a broader review when asked.

Together they cover common risks such as broken authorization, unsafe JWT
handling, exposed secrets, insecure password and token storage, vulnerable
dependencies, and injection.

## Installation

Install with the [Skills CLI](https://github.com/vercel-labs/skills) from
your project directory (requires Node.js 22.20 or later):

```sh
npx skills add wavedevgit/vibe-security-skill
```

Choose Forge and/or Specter and the agents to install them for. Add `-g` to
install globally.

OpenCode can discover the skills by their descriptions; you can also request
them explicitly with `@forge` or `@specter`.

## Structure

```text
forge/SKILL.md    Secure coding guidance
specter/SKILL.md  Security review guidance
```

Adapt the instructions to your projects and test them against your workflow.
These skills are aids, not a substitute for security testing or a guarantee
that software is secure.
