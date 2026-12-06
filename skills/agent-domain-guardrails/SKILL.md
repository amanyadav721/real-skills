---
name: agent-domain-guardrails
description: Use when an AI agent makes tool calls that pass the JSON schema but break business rules - refunding more than the order total, acting on an order that doesn't exist or belongs to someone else, double refunds, wrong entity types - or when adding guardrails, validation, Claude Code PreToolUse/PostToolUse hooks, Pydantic, SHACL, SPARQL, RDFS/OWL, or an ontology or knowledge graph around an agent, even if the user only says "the agent did something it shouldn't have". Puts deterministic domain checks between the steps of the agent loop.
license: MIT
metadata:
  author: amanyadav721
  version: "1.0"
  source: "Ontologies as Guardrails for Agents, Frank Coyle (AI Engineer): https://youtu.be/438fSpJ-FjE"
---

# Agent domain guardrails

An LLM's tool call can be perfectly well-formed and still wrong for your domain: `issue_refund(order_id="o1", amount=50)` matches the schema even when order `o1` was $40, or was already refunded. Prompting harder doesn't fix this, because the model guesses; it doesn't look facts up. The fix is deterministic checks **between the steps of the agent loop**: validate the call before the tool runs, and the result after, against a written-down model of the domain.

## When to use

- The agent took an action that was valid by the tool schema but wrong for the business (amount over a limit, missing or foreign record, a state that doesn't allow it)
- "Add guardrails", "stop the agent from doing X", "validate tool calls", "the agent hallucinated an ID"
- Wiring Claude Code hooks, an Agent SDK loop, or an MCP server where tool calls have real side effects

## When not to use

- The agent gives wrong *answers* (no side effects) from data: fix the data context instead, e.g. the `agent-ready-warehouse` skill.
- Pure permission questions (may this user run this tool at all): use the platform's permission rules, not a domain check.

## Steps

### 1. Confirm the gap

Find the bad call (transcript, hook log, or tool server log) and ask: **would any check the code runs today have rejected it?** Usually the only check is the tool's JSON schema, which says `amount` is a number, not that it's at most the order total. If an existing check should have caught it, debug that check instead; this skill is for rules that aren't enforced anywhere.

Write each missing rule as one sentence with the facts it needs: "a refund amount must be > 0 and <= the order's total, the order must exist and not be refunded yet." If you can't name where a fact lives (database, API, file), that's the first thing to fix.

### 2. Agree on the terms before writing checks

Rules break on vocabulary, not logic: is a "customer" anyone with an account, or anyone who has ordered? Is a refund on a cancelled order still a "refund"? Ask the user to settle the terms the rules use, and record synonyms (`client` = `customer`). Ladder: glossary → classes and properties (the ontology) → the facts (knowledge graph) → constraints and rules.

Don't invent names. Reuse an existing vocabulary: **schema.org** for orders, customers, products, prices; **FOAF** for people and social links; **SKOS** for concept lists and synonyms; **PROV-O** for who or what produced a fact; **ODRL** for permissions and policies. Small teams can skip RDF entirely and keep this as a glossary plus Pydantic models; use RDF when the rules depend on relationships across many entity types.

### 3. Put the checks on the loop

Pick the layer by what it checks:

| Question | Tool | When |
|---|---|---|
| Is the input well-formed? | Pydantic (`strict=True`, `extra="forbid"`) | before the tool |
| Does the data have the required shape (counts, types, links)? | SHACL (`pyshacl`) | before writes, after reads |
| Is the claim true in our facts? | SPARQL `ASK` (`rdflib`) or a plain DB query | before the tool |
| Did the result break a policy? | SHACL / rules on the output | after the tool |

Where the checks go:

- **Claude Code**: a `PreToolUse` hook matched on the tool name (MCP tools are `mcp__<server>__<tool>`). Exit code `2` blocks the call and sends stderr to the model.
- **Your own loop** (Agent SDK, raw API): when `stop_reason == "tool_use"`, validate the `tool_use` input before you execute it; on failure, return a `tool_result` with `is_error: true` and the reason instead of running the tool.
- **Inside the tool server**: always, if other clients can call it. A hook only protects one agent.

Example `PreToolUse` hook (`.claude/hooks/guard_refund.py`, tested with pydantic 2 and rdflib):

```python
# deps: pydantic>=2, rdflib
import json, sys
from decimal import Decimal
from pydantic import BaseModel, ConfigDict, Field, ValidationError
from rdflib import Graph, Literal, URIRef

class Refund(BaseModel):
    model_config = ConfigDict(strict=True, extra="forbid")
    order_id: str = Field(pattern=r"^o\d+$")
    amount: Decimal = Field(gt=0)

def deny(reason):
    print(reason, file=sys.stderr); sys.exit(2)  # 2 = block; stderr goes to the model

event = json.load(sys.stdin)
if event.get("tool_name") != "mcp__shop__issue_refund":
    sys.exit(0)
raw = event["tool_input"]
try:  # via str() so 0.1 doesn't become 0.1000000000000000055
    r = Refund.model_validate({**raw, "amount": Decimal(str(raw.get("amount")))})
except (ValidationError, ArithmeticError) as e:
    deny(f"issue_refund input is malformed: {e}")

kg = Graph().parse("domain.ttl")  # or query the real DB here
ok = kg.query("""
  PREFIX schema: <https://schema.org/>  PREFIX : <https://example.com/shop#>
  ASK { ?o a schema:Order ; schema:totalPrice ?total .
        FILTER(?amount <= ?total)
        FILTER NOT EXISTS { ?o :refunded true } }""",
  initBindings={"o": URIRef("https://example.com/shop#" + r.order_id),
                "amount": Literal(r.amount)}).askAnswer
if not ok:
    deny(f"Refund of {r.amount} on {r.order_id} breaks a domain rule: the order must exist, "
         "not be refunded yet, and amount <= order total. Don't retry with other values; tell the user.")
```

Register it in `.claude/settings.json`:

```json
{ "hooks": { "PreToolUse": [ { "matcher": "mcp__shop__issue_refund",
  "hooks": [ { "type": "command", "command": "python3 .claude/hooks/guard_refund.py" } ] } ] } }
```

Write the denial message for the model: say which rule failed and what to do next. "Don't retry with other values; tell the user" stops the agent from guessing amounts until one passes.

### 4. Verify

Feed the hook recorded inputs directly, no agent needed:

```bash
echo '{"tool_name":"mcp__shop__issue_refund","tool_input":{"order_id":"o1","amount":50}}' | python3 .claude/hooks/guard_refund.py; echo "exit $?"
```

Cover, at minimum: one valid call (exit 0), the original bad call (exit 2), a missing record, a wrong-format ID, an extra field, and a non-numeric value. Then replay the original prompt through the agent and confirm it stops and reports instead of retrying. If the bad call still gets through, go back to step 1: the rule or the matcher is wrong.

## Gotchas

- **`rdfs:domain` and `rdfs:range` don't validate anything.** They *infer*: declare `:orders rdfs:range :Product`, then state `:anna :orders :bob`, and a reasoner concludes Bob is a Product instead of raising an error. Constraints belong in SHACL or in code.
- **OWL is open-world.** A missing price isn't a violation to an OWL reasoner, just unknown. Use SHACL `sh:minCount` for "must have".
- **`owl:FunctionalProperty` with two values merges entities.** Two customers given the same functional ID get inferred `owl:sameAs`, silently, not rejected.
- **pySHACL ignores your class hierarchy unless you pass it.** A shape with `sh:class schema:Person` fails for an instance of `:EliteCustomer rdfs:subClassOf schema:Person` when the subclass triple lives in a separate ontology file. Pass `ont_graph=ontology, inference="rdfs"` to `validate()`.
- **Pydantic coerces by default.** `"100"` becomes `100` and unknown keys are dropped quietly. Use `strict=True` and `extra="forbid"` for tool inputs.
- **Hook exit code `1` doesn't block.** Only exit `2` (or JSON `permissionDecision: "deny"`) stops the call. A hook that crashes on bad input lets the call through; catch errors and `deny`.
- **`PostToolUse` can't undo anything.** The tool already ran. Put every check that guards an irreversible action (payments, emails, deletes) in `PreToolUse` or in the tool itself; use `PostToolUse` to check results and feed the problem back.
- **A read model that's stale is a false guardrail.** If the check reads a snapshot (a `.ttl` file, a cache), a refund issued five minutes ago won't be in it. For side-effecting rules, query the live source, or check again inside the tool's own transaction.
