# Decision records

Architecture decisions for this library, with the reasoning that produced them.

These exist because the BPMN implementation this library was extracted from had its rationale
recorded nowhere except in commit messages and slice specifications that made sense only inside that
codebase. When the code moved, the reasoning would have been lost. Writing it down in BPMN language,
readable by someone who has never seen the original, was a precondition for the extraction.

They are short and they take positions. An ADR that hedges is not worth keeping.

| ADR | Decision |
| --- | --- |
| [0001](adr-0001-bpmn-semantics-ship-as-a-host-agnostic-library) | BPMN semantics ship as a host-agnostic library |
| [0002](adr-0002-the-host-port-is-synchronous-and-command-returning) | The host port is synchronous and command-returning |
| [0003](adr-0003-faults-are-a-verdict-not-a-command) | Faults are a verdict, not a command |
| [0004](adr-0004-capabilities-refuse-at-graph-build-time) | Missing host capabilities refuse at graph-build time |
| [0005](adr-0005-the-library-owns-a-versioned-payload-format) | The library owns a versioned payload format |
| [0006](adr-0006-vendor-extensions-are-retained-as-typed-data) | Vendor extensions are retained as typed data |
| [0007](adr-0007-work-bindings-have-a-json-contract) | Work bindings have a JSON contract |
| [0008](adr-0008-variable-read-refusals-preserve-host-faults) | Variable read refusals preserve host faults |
| [0009](adr-0009-raised-escalations-survive-a-later-fault) | Raised escalations survive a later fault |
| [0010](adr-0010-work-callbacks-echo-the-started-token) | Work callbacks echo the started token (proposed) |
| [0011](adr-0011-hosts-evaluate-condition-expressions-through-a-synchronous-port) | Hosts evaluate condition expressions through a synchronous port |
| [0012](adr-0012-hosts-and-error-end-events-name-bpmn-errors) | Hosts and error end events name BPMN errors |
| [0013](adr-0013-host-work-availability-is-assessed-after-import) | Host work availability is assessed after import |

## Writing a new one

Number sequentially. Include Status, Context, Decision, Consequences, and Alternatives considered.

State the alternatives honestly, including the ones that were nearly right — a rejected option with a
real argument behind it is the most useful part of the record, because it is what stops the same
question being reopened every six months.

Consequences should include the costs. An ADR that lists only benefits has not finished thinking.
