# Moved

This plugin now lives in [ChrisHonniball/claude-plugins](https://github.com/ChrisHonniball/claude-plugins), the single marketplace for all of Chris's Claude plugins, at `plugins/chat-questions/`. This repo is archived and kept only for its history.

---

# Chat questions plugin for Claude

A Claude plugin that changes how Claude asks questions in chat. Instead of questions written into the reply, Claude shows an interactive widget: each question has clickable options, a note box, and one button sends every answer back at once. Questions left open carry over automatically the next time Claude asks.

Modeled on the [testing-checklist plugin](https://github.com/ChrisHonniball/claude-plugin-testing-checklist), and built the same way.

Status: v0.1.0, scaffolding only. The skill (`plugins/chat-questions/skills/chat-questions/SKILL.md`) is not written yet.

## What's in this repo

```
.claude-plugin/
  marketplace.json                   Lists the plugins in this repo (the marketplace "chrishonniball-chat-questions")
plugins/
  chat-questions/
    .claude-plugin/plugin.json       Plugin manifest: name, version, description
    skills/chat-questions/SKILL.md   The skill: instructions plus the widget template (not written yet)
scripts/
  build-zip.sh                       Builds dist/chat-questions.plugin and dist/chat-questions.zip
```

## Plan

- Use the widget every time Claude has questions and a widget is available. Where there is no widget (Claude Code in a terminal), fall back to the plain text question format.
- Chris's must-follow question rules stay as they are until this plugin is built and tested.
