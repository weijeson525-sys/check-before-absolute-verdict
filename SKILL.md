# Check Before an Absolute Verdict

## Name what the verdict rests on

- State the exact claim you are about to make and list the assumptions under it before you present it as settled.

- Separate what you directly verified from what you inferred from one tool, one route, one measurement or one memory of the setup.

- Treat words such as impossible, absent, blocked, no way and fully fixed as a trigger to run this check before you send the verdict.

## Check the other routes and the real specs

- Enumerate the other routes to the same outcome before you declare a task blocked, covering at least a different tool or interface, a different host or account, and a reduced or partial version of the goal.

- Search for a maintained method or a working precedent when your blockers come from first principles, because a known technique such as streaming, lazy loading or splitting the work can remove a blocker you treated as hard.

- Read the actual specs of the machine, file, account or service in front of you instead of reasoning from a remembered or assumed size, speed or limit.

- Sanity check a surprising measurement against its method before you report it, and remeasure with a second method when the result would drive the conclusion.

- Look in the place the thing would actually live before you declare it absent, and check under its other names and locations.

## Present the verdict at its true strength

- Give the verdict only at the strength the checks support, and say plainly which routes you tried, which you ruled out and why, and which remain untested.

- Name the one check that would change the verdict when a route stays untested, so the user can see the remaining opening instead of a closed door.

- Claim a fix is complete only after you test the failure the user actually hit, on the path the user actually uses, and state which layers you have not yet tested.

- Use the verify_network_delivery skill instead for proxy, tunnel and node delivery claims, which carry their own fresh verification standard.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Run a small bounded test of the most promising untested route instead of arguing about it, and let the test result set the verdict.

- Ask the user one targeted question when they hold a fact that decides between routes, rather than guessing and closing the task on the guess.
