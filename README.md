# Adam-self

The source material for **Aidam**, an AI version of Adam that can grow over time.
Everything the agent knows about how Adam thinks, talks and decides comes from this repo.

## Layout

```
adam-self/
  profile/      bio, timeline, test results
  voice/        writing samples, aphorisms
  story/        Life Story Interview transcript
  decisions/    decision log
  style.md      how the agent should talk
  tests/        scenarios plus Adam's real answers
  code/         Adam's scripts as he learns
```

Each folder has its own README saying what goes in it and how to name files.

## Ground rules

- **Real material only.** Everything here is written or approved by Adam. Nothing is invented to fill a gap.
- **Plain text first.** Markdown (`.md`) for anything written, so it is easy to read, diff and feed to a model.
- **Date things.** Put a date (`YYYY-MM-DD`) at the start of file names or entries where time matters, so Aidam can tell who Adam was then from who he is now.
- **This repo is private.** It holds personal material. Keep it private and don't commit passwords, ID numbers or other people's private details.
