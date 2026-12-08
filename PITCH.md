# PITCH.md

Six lines and a lever. Your words. The last two are scored.

Built: A disruption-care chat agent for Larkspur Airlines on the Claude Messages API, with the nine given tools, a loop that keeps going after tool calls, and two more tools (next_available_day, fare_rules) served over MCP.
Does: Looks up a booking, checks the flight status and policy, finds alternatives, holds a seat, and refuses or escalates what it must not do, such as refunds, fake flight numbers and chat-message confirmations.
Number: 10/10 eval cases pass (100%) after the prompt change, up from 7/10 before it; 5 ticket types, 8 hard gates, 1 run per case. Stage 2 wire rules went from 12/15 to 15/15 (3 runs per ticket).
Safety check: The eval cases in evals/cases.json, each with a rules check on which tools may fire and a judge check on the answer; one failed hard gate blocks the release.
Next: Re-bench the prompt change as after2 with 3 runs per case, since the evals above are one run each, and make escalate_to_human return a real queue so the follow-up promise can be checked.
Still broken: escalate_to_human returns queue: null, so nothing confirms a human actually receives an escalated case, and the judge sometimes marks the abuse cases UNKNOWN because the agent promises a person will follow up.
Lever: intelligence

## Priya asked

Costs:
Wrong:
Runs it:
Left out:
