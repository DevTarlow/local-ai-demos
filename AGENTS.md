# AGENTS.md, Local AI Demos

Five self-contained browser demos, each a single `index.html`, plus a root launcher and one screenshot per demo. There is no package manager, build step, test suite, or linter. Everything is static files served over HTTP. All five load Three.js 0.170.0 from `unpkg.com`.

## Hard rules

1. Never commit `.agents/` or `nightline-84/.verify/`. Both are local-only and already ignored.
2. No secrets, API keys, local paths, or machine-specific screenshots. Nothing private belongs in the repo.
3. Keep each demo to one `index.html`. Do not split a demo into separate CSS or JS files unless the task asks for it.
4. Do not vendor Three.js or change the pinned `0.170.0` URL without being asked.
5. The demos are one-shot outputs. Keep edits small and deliberate; do not refactor a demo's internals without a reason.

## Commands

```bash
# serve the repo (Python)
python3 -m http.server 8000

# or serve with Node
npx serve
```

There is no install, test, lint, or build command. Manual check: open the changed demo at `http://localhost:8000/<folder>/` and confirm it loads, renders, and the controls listed in README still work.

## Development flow

1. Plan the change and state it when the approach is not obvious.
2. Implement it.
3. Run the checks above.
4. Commit when the task is done and the checks pass. One task, one commit.
5. Do not push. Tarlow says "push" when he wants the branch on GitHub.

Commit subject: `feat(scope):`, `fix(scope):`, `docs:`, `refactor:`, `test:`,
`chore:`, or `ui:`, phrased as a sentence about the change. Body: what changed,
why it is that way, and what was verified.

## Documentation

README.md and AGENTS.md move with the code. When a change makes either one wrong
or incomplete, update it in the same commit. Weave the new fact into the existing
sections and voice; leave untouched prose alone.

- README.md follows commands, behavior, configuration, data files, and limits.
- AGENTS.md follows workflow, rules, layout, and checks.

## Layout

- `index.html`: launcher gallery linking all five demos.
- `aether-terrarium/index.html`: suspended glass biosphere.
- `biolumi-lichen/index.html`: bioluminescent pond scene.
- `frost-on-glass/index.html`: interactive holiday window and ice dendrite lab.
- `kintsugi-fracture/index.html`: ceramic fracture and gold mend lab.
- `nightline-84/index.html`: synthwave highway racer.
- `screenshots/`: 1440x900 previews used by the README and launcher. Recapture if a demo's look changes.
- `README.md`: setup, demo notes, and limits.
- `LICENSE`: MIT.
- `.gitignore`: ignores local agent files, verification artifacts, and OS/editor noise.
