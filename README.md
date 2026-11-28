# Breville Barista Pro skill

A [Claude skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that coaches you through using a **Breville (Sage) Barista Pro (BES878)** espresso machine:

- **Diagnosing shots**: dialing in, sour/bitter/fast/slow shots, channeling, grind size and the inner burr.
- **Making drinks**: espresso to mocha, milk steaming, alternative milks, latte art, iced drinks.
- **Cleaning and maintenance**: daily-to-yearly schedule, cleaning cycle, grinder, descaling, water filter, steam wand, gaskets, troubleshooting.

## Layout

```
barista-pro/
  SKILL.md                         machine facts, workflow, starting recipe
  references/shot-diagnosis.md
  references/drinks.md
  references/cleaning-maintenance.md
```

## Install

- **Claude.ai / Claude desktop:** zip the `barista-pro/` folder (or download `barista-pro.skill` from Releases) and upload it under Settings → Capabilities → Skills.
- **Claude Code:** copy `barista-pro/` into `~/.claude/skills/` (personal) or `.claude/skills/` in a project.

## Caveats

Written from general knowledge of the machine, not from Breville's manual. Button sequences and menu names can differ by firmware and region; your machine's screen prompts and manual win. Not affiliated with or endorsed by Breville or Sage.

## Releases

Download `barista-pro.skill` from [Releases](https://github.com/jerdog/breville-baristapro-skill/releases) once one is published, or build it yourself:

```bash
zip -r barista-pro.skill barista-pro -x '*/.*'
```
