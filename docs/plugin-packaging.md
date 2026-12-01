# Packaging skills and connectors

A **skill-only package** supplies instructions and optional helper files. It does not create a running connector, authenticate to an account, or guarantee that an execution host can see its helper files. Document where helpers run, what dependencies they require, and what to report if those dependencies or files are missing.

A **live connector** exposes tools backed by a service. Keep its configuration and authorization separate from skill installation. Test the intended account, allowed tool scope, and a minimal read before reporting it ready. A read test does not verify that writes are supported or authorized.

## Package verification

1. Check the manifest and archive layout against the target installer's current format. Extract a fresh copy and verify that files referenced by the skill are present.
2. Review the staged archive, not just the source directory. Keep out credentials, private URLs and machine paths, account identifiers, user files, and generated caches. Use synthetic fixtures in examples and tests.
3. Exercise the documented commands from the extracted package with synthetic input. Check failure behavior as well, such as an absent dependency or an existing output file. State which dependencies and commands were actually tested.
4. Record artifact validation, installation, skill discovery, command execution, and live access as separate results. An upload or catalog entry alone does not prove that a skill ran or a connector reached the service.

## Promote in stages

- Check for an existing skill or plugin before creating one. Record the target surface and the exact version you verified so upgrades don't turn into duplicate installs.
- In the target assistant, find the skill in its catalog and load its instructions. If the skill needs an external service, test an authorized read separately. A skill that delegates to a connected computer is not a direct cloud connector; name the required computer without disclosing private host details.
- If the workspace blocks an app, stop live verification and use synthetic fixtures to test what you can offline. Keep the connection marked unverified. Don't create a duplicate app or change access merely to make a test pass.
