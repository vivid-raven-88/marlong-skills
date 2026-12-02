# Classifier Safe Live Probing

## Separate recon from live probes

- Read the program scope receipt and the program page first and keep the scope line in the working notes.

- Do read-only recon and documentation review as the first pass and record what each check can and cannot prove.

- Choose live probes only from what recon justifies and list the exact probes before you run any of them.

- Get user approval for each batch of live probes before you run it.

## Probe directly in small batches

- Run live probes yourself in the main session instead of a swarm of subagents.

- Run one small batch at a time and check its result before you start the next batch.

- Run local model or tool probes one at a time instead of in parallel when they share one database or lock.

- Use verification language in the brief and cite the program scope and safe harbor line when one exists.

- Test only with accounts you control and stop the moment the impact is proven.

## Report methods and observed responses

- Write the method and the observed response in the evidence notes instead of a verbatim exploit payload.

- Record the request, the response and the state before and after for each probe in its evidence folder.

- Report a deleted output to the user at once with what was lost and what still stands from earlier rounds.

## Stop when output is deleted

- Stop probing at once when any output is deleted and do not redispatch the same content.

- Wait until the cooldown is clearly over before you probe again and tell the user why you are waiting.

- Resume with a smaller direct batch only after the user approves the next batch.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Start with a fork or a local replica when the program allows it so the first proof needs no live probe at all.

- Ask the program team for a test account or a staging environment when live probing needs a second identity.
