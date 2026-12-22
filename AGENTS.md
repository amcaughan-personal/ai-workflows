# Instructions for agents

Read `README.md` first: it says what this project is and how to run it. Update it when that changes.

- Never commit secrets or personal details, even in a private repo: git history keeps them.
- Generated files go in `out/`, private or very large ones in `private/`, credentials in
  `.env`. All are gitignored. Commit everything else the project can't run without.
- Tool versions live in `.tool-versions` (Python: `.python-version`) and nowhere else.
- Before writing CI, check the org's `shared-workflows`. Pin every action to a full commit SHA.
- Keep it simple: don't add tooling, CI or structure the project doesn't need yet.

## This project

<!-- Only what an agent can't work out from the code. Delete what doesn't apply. -->

- Test with:
- Don't touch:
- Surprising things:
