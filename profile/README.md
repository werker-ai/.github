# Werker

Say what you want done. Werker builds the agents and the workflow for
it, then runs them in a sandbox where they can run code and produce
files.

## How a run goes

1. **You describe the work** in plain words. There are no blocks to
   wire together.
2. **Werker builds what it needs**: one agent for a single job, or a
   workflow of several agents when the work has stages. Both are saved.
3. **It runs in a sandbox.** Each run gets its own container, where
   agents run commands and keep files.
4. **It asks when it needs you.** A step that needs something only you
   can give pauses the run, and continues from that step once answered.
5. **You run it again**: edit the saved agent or workflow, rerun it,
   or put it on a schedule.

## Where it stands

Werker is early. It works end to end on one machine and is not
hardened for public deployment.

Works today:

- Agents and workflows built from a description
- Runs that resume after a crash without redoing finished steps
- A sandbox per run, with keys kept outside it
- Schedules: every hour, day or week
- Connections to model providers, GitHub, HTTP APIs and MCP servers
- Sign-in, tenants and roles

Not built yet:

- Billing and credits
- The hosted cloud
- Hardening for a public deployment
- Most automated backend tests

## Planned

- Open source under the MIT licence, self-hosting first. The source
  is not published yet.
- A public site at werker.cloud. It is not live yet.
