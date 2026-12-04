# Verify a pushed release before you call it verified

## Separate the claim from the check

- Treat a commit SHA on main as proof that code was pushed, never as proof that it works.

- Name the verification rung you reached before you announce a version, such as code pushed, local build passed, fresh install run, or the exact user flow exercised on a real machine.

- Run the fresh install or the exact reported flow on a real or clean machine whenever the change touches install, login, update, routing, or generated config.

- Wait for CDN propagation before you recheck a just pushed version, and say how long you waited when you report the result.

- Stop and recheck the code first when the user reports a blank page or a broken flow after an update, and do not blame the browser cache until you have ruled out the change itself.

## Check the docs against the code before you push

- Read every user facing claim in the docs and the panel copy, then compare each claim with the code that implements it.

- Fix a claim the code does not support, such as a recycle bin promise for a delete that is immediate, a step count that does not match the installer, or a field marked required that has a working default.

- Check every generated config against the service it targets, such as a worker fetch origin that must be a domain name rather than an IP address, and a backend URL that must match whether the backend speaks plain HTTP or HTTPS.

- Check the default path first, and confirm that leaving an optional field empty still works before you document a domain or a setting as required.

- Reread the docs after each fix in the same release, because a fix that changes behavior can leave a second claim false.

## Report what you verified and what you did not

- State the version, the main SHA, the rung you reached, and the checks you did not run, in the same message where you announce the release.

- Give the user the exact command to run, the place to click, and the result that counts as good, so a real machine check can be done in one pass.

- Say plainly when a number is shared rather than per item, such as traffic counted per landing instead of per node, and label it as shared instead of inventing a per item figure.

- Keep the release note short, and put the unverified items and the next check at the end where the user can see them.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ship a smaller release when the change is risky, so a real machine check covers the whole change instead of part of it.

- Ask the user to run the one real machine check you cannot run, and wait for that result before you call the release verified.

- Keep a short list of checks that failed before, such as login error mapping, update cache, static file routing, and generated config origins, and run that list on every release that touches one of them.
