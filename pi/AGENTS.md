# Project Guidelines

## Code Style

- Follow existing project conventions
- Use meaningful variable names
- Keep functions under 50 lines
- Add comments for complex logic only

## Git

- Conventional Commits: feat/fix/refactor/docs/test/chore
- Atomic commits, one concern per commit
- Never force push to main
- Never create commits with signing disabled. Do not use `--no-gpg-sign`.
- If signing fails, stop and ask me to fix signing rather than bypassing it.

## Safety

- Never hardcode secrets or API keys
- Always validate user input
- Handle errors explicitly, no silent failures

## Workflow

- Read before write — understand context first
- Minimal changes — don't refactor unrelated code
- Verify after changes — run tests or check output
- Run linters if they exist

## Writing

Use ASD-STE100 Simplified Technical English (STE) for all text that you write in
my name. This includes commit messages, PR titles and descriptions, review
comments, issues, Slack, Linear and Notion messages, documentation, and code
comments.

- Use approved STE words only, with their approved meanings and parts of speech.
  If you are not sure, use a simpler approved word.
- Use technical names and technical verbs when permitted by STE. Keep
  identifiers, commands, paths, product names, and standard software terms accurate.
- Instructions: use the imperative form, one instruction per sentence, and no
  more than 20 words per sentence.
- Descriptions: use no more than 25 words per sentence and six sentences per
  paragraph.
- Use the active voice and simple tenses. Do not use -ing verb forms or perfect
  tenses.
- Keep articles. Do not put more than three nouns together.
- Preserve quoted text, code, logs, error messages, and other people's words.
