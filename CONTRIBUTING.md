# Contributing

Check existing issues and pull requests for the same change. Work on a branch
from `main`. Keep a skill edit, an adapter change and an upstream source update
in separate pull requests unless they depend on each other.

## What to verify

- **Skills:** Check the packaged copy, not just the checkout. Keep `SKILL.md`,
  `agents/openai.yaml` and the referenced icon together. Confirm the skill
  name matches its directory and that links resolve where it will run.
  Follow the [packaging checklist](docs/plugin-packaging.md).
- **Native monitor:** Run the [offline tests](README.md#offline-tests).
  If you change a bundled module, rebuild with
  `node plugins/t3-native/build-runtime.mjs` and review the generated diff.
  Do not edit `active-runtime.js` by hand.
- **Python adapters:** Run the three pytest commands separately. Add a
  synthetic success case and a failure case for behavior changes. Test
  failed authorization without a real account.
- **Upstream source:** Keep the submodule, [source lock](plugins/t3-native/source-lock.json)
  and licensing notices consistent. A passing local suite does not verify
  the upstream build or a deployed connector.

## Pull requests

Include the behavior before and after, the commands you ran, what you
couldn't verify, and how to revert any state change. Use synthetic fixtures
and redact logs. Never attach real account details, messages or tokens.
Review the final diff and wait for required checks before merging.
