# tutorme-rewamp

Next.js (TypeScript) public site for Tuition Lanka. Data comes from `tutorme-api`.

## Most important

**Please don't break any existing functionalities while you doing bug fixing or improvements.**

- Before changing shared code, find every place that uses it and check each one still works.
- Keep the current behaviour, design and data unless the task asks to change them.
- Run the checks under "Commands" before saying a task is done, and say what you did not test.

## Tasks

- When given a requirement document, break it into tasks with a clear "done when" for each.
- Do only the tasks assigned to the person you are working with. Leave a teammate's tasks unless asked.
- Work on a new branch, one task at a time.
- If the task is in the team's task sheet, set it to `In progress` when you start, `In review` when it is ready and `Done` after the commit.
- Tell me when a task is ready. I review and approve it before you commit.

## Git

- Branch from an up-to-date `main` (`feat/...`, `fix/...`, `docs/...`, `chore/...`). Pull requests target `main`.
- Do not commit, push or open a pull request unless asked. I push manually unless I ask you to.
- Commit as me: the configured Git user only, with no `Co-Authored-By` or "Generated with" lines, in commits or pull requests.
- Use conventional commit messages, for example `feat: add ...`.

## Deployment

- Give me the commands and let me run them, unless I ask you to run them.
- Say clearly when a step will change production.

## Code

- Make the smallest change that does the whole job.
- Reuse existing components, helpers and patterns before adding new ones. Do not add dependencies without asking.
- Never print or commit values from `.env`.

## Talking to me

- When asked to run the apps, give me the localhost links.
- When asked for today's update, write `Today's Update - <name>` followed by one flat list of points, with no sub-points.

## Commands

- Install: `pnpm install --frozen-lockfile`
- Run locally (port 4000): `pnpm dev`
- Type-check: `npx tsc --noEmit`
- Lint: `npx eslint <changed files>`

## Safety

- Before running locally, point `NEXT_PUBLIC_API_URL` at the local API. Do not assume your `.env` is local.
- This repository is public. Do not add internal URLs, credentials or notes about weaknesses.

## Conventions

- Text shown to users goes through `next-intl`. Update `messages/en.json`, `si.json` and `ta.json` together.
- Shared form controls are in `src/components/form-controls` and upload components in `src/components/upload`.
- API calls and state are in `src/store`.
