Web app: https://github.com/Obitotobi1/statusgate-app (live: https://obitotobi1.github.io/statusgate-app/)

# StatusGate

An on-chain answer to **"are the services I depend on up right now?"**, written as a GenLayer Intelligent Contract.

You register a service and the public URL of its status page (for example a Statuspage JSON endpoint such as `https://www.githubstatus.com/api/v2/status.json`). Anyone can then call `check()`: GenLayer validators read the page and copy the overall status sentence the page itself shows (for example "All Systems Operational"). They must agree before the result is stored.

## Model reads, code decides

The model only **extracts** two things: the status sentence and a quote copied from the page. Plain Python in the contract decides everything else:

| Rule | Done by |
| --- | --- |
| The quote really appears on the page (whitespace- and case-insensitive) | code |
| The status sentence sits inside that quote | code |
| The service is named on the page **or in the registered URL** | code |
| The state (OPERATIONAL / DEGRADED / OUTAGE) from a fixed rule table | code |
| Whether the answer is "operational" | code |

The model never sets the state. If it sends a `state` field, it is ignored.

## The rule table

- `OPERATIONAL`: the sentence says operational (or "all systems go / normal") and contains **no** problem word.
- `DEGRADED`: degraded, partial, minor, slow, maintenance, issue, problem, incident, error, delay.
- `OUTAGE`: outage, down, unavailable, disruption, failure, offline, or any sentence with major / critical / complete / full / total.
- `UNKNOWN`: nothing grounded was found, the sentence is empty or over 100 characters, it is negated ("not operational"), or it is not in the table.

Any problem word beats the word "operational" ("All systems operational but outage ongoing" is `OUTAGE`). Trailing plurals are handled (issues, outages). `is_operational(id)` is true **only** for `OPERATIONAL`; `UNKNOWN`, `DEGRADED`, `OUTAGE` and `NOT_CHECKED` are never operational.

## Snapshot, not a live feed

A contract cannot watch a page. The stored state is the result of the **last check**, so run `check()` right before you rely on it. A failed or disputed check never leaves an old OPERATIONAL standing: the state becomes `UNKNOWN`. Only an unreachable page keeps the previous answer, and it records `last_note = UNREACHABLE`.

## Consensus

`check()` uses `gl.eq_principle.prompt_comparative`: `status`, `verdict` and `state` must match between the leader and the validators; the sentence and quote may differ in wording. If they disagree the round is `Undetermined` and nothing is stored. A cut-off or empty model reply is retried inside the leader, up to 3 tries, and the checks are never loosened.

## Safety rules

- Only public `https://` URLs; page and service text are fenced as untrusted data (`<` and `>` escaped).
- Page limit 14,000 characters, at most 10 entries per wallet, no duplicate service + URL.

## API

Write: `register(service, url) -> id`, `check(entry_id)`.
Read: `get_entry`, `get_state`, `is_operational`, `get_entries_by_owner`, `get_recent`.

## Tests

`tests/test_statusgate.py`: 48 tests that run without GenLayer (a small stand-in for the `genlayer` module). They cover the rule table, every grounding rule, retries, limits and the views, and were mutation-checked: each safety rule was broken on purpose and a test failed every time.

```
python -m pytest tests -q
```

## Limits

- The contract is only as trustworthy as the page you register. A sentence that really is on that page can be quoted, even if the page itself is wrong or hostile. Register the official status page.
- The state can change between two checks, and validators read the page at slightly different moments. A disagreement just means `Undetermined`; run `check()` again.
- The rule table is deliberately cautious. A sentence such as "No incidents, all systems operational" contains a problem word and is reported as `DEGRADED`, not `OPERATIONAL`.
- Only the first 14,000 characters are read. Pages that need JavaScript to show their status will not work; use the service's JSON endpoint where one exists.
- Testnet contract on GenLayer Studio.
