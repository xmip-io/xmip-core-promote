# Content Selectors

The Content Selector is Xmip's own selector language, the `dot` path
technology (`xmip-core-path-dot`). Promote and Demote read and write through
any path language (a Promote step's `language` is a path language or
`context`; ADR-0066, amendment 2026-10-22); the Content Selector is the one
that declares how far into a Stream it must reach, so a Receive Location
can be configured with promotions that are cheap by construction.

```text
order.customer.name
orders[0].id
orders[n].id
headers['desiredProperty']
envelope.body.items[3]['sku']
```

**These are not XPath and not JSONPath.** The brackets are Xmip selector
notation and nothing else. Four segment kinds:

| Kind | Form | Means |
| --- | --- | --- |
| Name | `order`, `customer` | a named step |
| Number | `[0]`, `[3]` | an ordinal occurrence |
| Key | `['desiredProperty']` | a named key |
| Any | `[n]` | a streaming wildcard: the first occurrence when reading, every occurrence when writing |

## How far a selector reaches

A selector declares how far into the Stream it needs to reach
(`Selector::reach`), which is what makes it evaluable without realizing the
whole:

| Evaluation | Means | A selector of |
| --- | --- | --- |
| `stream-prefix` | resolvable near the beginning of the Stream | names and keys only |
| `stream-scan` | resolvable by scanning forward, still without materializing | a wildcard |
| `materialized-section` | needs a materialized section or shape | an ordinal and no wildcard |

That declaration is the load-bearing part: it lets the runtime know the cost
of a promotion before performing it. A Stream is realized beside itself as
far as the work needs, and a selector's evaluation mode is how far Promote
and Demote reach (ADR-0047, amendment 2026-11-24).

Not built: the `dot` technology reads a JSON (JavaScript Object Notation)
document parsed whole, and no reader answers from the declared reach yet
(open problem 50); and no node runs a Promote or Demote step yet
([decided, not built](../../../../../doc/architecture/estate-map.md#artifact-steps)).

**The expression is user-facing; the parsed structure is Module-facing.** The
goal is simple usage, not simple implementation: a Content Module may need
sophisticated internals, and an artifact should still see one selector
language across every representation.

## Promotion and demotion

**Promote** extracts selected properties out of a Stream, as far and as fast
as needed, and then stops.

**Demote** is its send-side counterpart, and it is easy to overlook because
nothing in the receive path suggests it exists. It takes selected Xmip
context, promoted properties or Message properties and writes them *into*
the outgoing Stream, envelope, metadata, headers or transport-facing
properties, as the Send artifact configures.

The rule for both:

> On receive, promote as fast and as far as needed, then stop. The original
> Stream stays referenced by the Message Section unless Transformation,
> Assignment or serialization produces a new one. On send, demote only the
> configured properties and serialize only when the outgoing stream requires it.
