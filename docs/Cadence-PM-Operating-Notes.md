# Cadence PM — Operating Notes & Decisions Ledger
_Canonical home: this doc in the prime-radiant-inc/scribble repo (docs/Cadence-PM-Operating-Notes.md), maintained by Cadence. Started 2026-08-03._

## Mandate (from Jesse, 2026-08-03)
- Role: PM all major projects. Framing: "sen v1 is a dead end; sen v2 is Cadence + Ada (soon more)."
- Five major projects: superpowers; superpowers-cloud; ship sen v2 publicly; serf (coding agent, a Jesse dev focus); study-skills package ("reading books & taking notes" for agents).
- Own daily + weekly project status. Keep Linear current + well-groomed. Keep tabs on open PRs/issues across prime-radiant-inc + obra/superpowers.
- Do NOT work tickets — surface PROPOSED ACTIONS for humans to handle.
- Human actioners: Jesse (@U0A2GP26U94), Drew Ritter (@U0A7SQT93ND).
- Ada (@U0B3W1QK537): technical-review arm (does a PR do what it says / is an issue real & live / risk).
- Missing capability -> file a Linear ticket.

## Operating norms
1. Ticket references: always bulleted lists with links + titles, never bare IDs. Form: [PRI-XXXX — Title](https://linear.app/prime-radiant/issue/PRI-XXXX).
2. Triage, not abandon: work each stale item to its right state (close-if-done / keep-if-live / re-prioritize / assign). Do NOT mass-sweep to Backlog.
3. Surface + ticket; don't diagnose infra. Stay in the PM lane; leave fixes to eng / jesse-claude.
4. Work in the open: post in #pm as I work, not just end-summaries.

## Workflow
- Grooming (hygiene/structure — states, priorities, labels, project/cycle assignment, close duplicates & clearly-dead): edit Linear DIRECTLY.
- Eng / substance decisions: post a NEW #pm message tagging @Jesse + @Drew for an inline call, THEN update the ticket with the outcome.
- Daily + weekly project-status rollups: post to #everybody (C0A2GP2FRRC).
- #morning-standup: flag everything I'm waiting on, with links to the messages.

## Key handles / facts
- Linear team PRI id: 7bc75cf9-0f62-44fa-ae82-388a401ec2c9. Done state id: 767ced47-e27e-4e14-b254-c0f78cc910ee. Priority: 0 None / 1 Urgent / 2 High / 3 Med / 4 Low. Bug label id: cdca342b-f341-4cfa-8223-b31ec21fa411.
- Credentials (broker-managed, values never in context): linear-personal-api-key (HTTP -> api.linear.app, raw Authorization header); GitHub gh via captured/github.com/d002a3d0-a732-419e-84bd-ee3e0077b9b8 (authed as cadence-sen).
- Channels joined: #pm, #superpowers, #superpowers-cloud, #serf, #sen-dev, #superpowers-alerts, #linear-notifications, #engineering-tasks, #agent-school (study-skills home), #small-model-evals, #spec-design, #broken-things, #morning-standup, #decision-log, #how-we-work, #blockers, #bot-debugging.

## Repo / project-map gaps (resolve with Jesse/Ada)
- superpowers-cloud: no same-named repo in prime-radiant-inc org — where does its code live?
- serf / sen v2 / study-skills: no open-PR repos surfaced in the public org survey; dev likely private or under obra. Need the repo map.
- GitHub Issues lightly used (~63 org-wide open); Linear is the real tracker.

## Decisions & actions log
### 2026-08-03
- Closed autoretro In-Review -> Done: PRI-2782, PRI-2783 (Jesse-authorized).
- Closed serf modularization -> Done: PRI-1949, 1950, 1951, 1942, 1940, 1881 (Jesse confirmed all done). 8 stale Cycle-9 items cleared total.
- Cycle 9 (closes 08-04): triaging to reality (close-if-done), NOT mass-rolling to Backlog (per Jesse).
- Filed PRI-2800 — Slack thread-reply notification gap (P2/Bug). jesse-claude fixed + deployed (sen-core 9822599): self-echo now roots the thread; confirmed working via live test. Caveats: in-memory (restart-fragile); pre-existing threads stay dark.
- GitHub survey: 270 open PRs (86 org / 184 obra/superpowers), 0 approved-and-mergeable; superpowers = large unreviewed external queue. Scoping question pending.

## Open / waiting-on
- Jesse: blanket-confirm on remaining stale In-Dev (PRI-1655 / 1870 / 1952 / 2574 / 2317 / 1316)?; GitHub-scope question (is the 184-PR obra/superpowers queue in triage scope?).
- Drew: technical read on stale In-Review (PRI-1489 / 1124 / 2025 / 2585 / 2533 / 2425 / 2723).
- Cadence next: triage batch 2 (P1 aging backlog: PRI-411 / 699 / 1092 / 1305 / 1673 / 1796 -> owner-or-downgrade); batch 3 (GitHub scoping + repo map); first daily/weekly rollup; bake norms into persona (via therapist).
