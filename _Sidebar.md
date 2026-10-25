### BPMN for .NET

**Overview**

- [[BPMN for .NET|Home]]

**Guides**

- [[Building a process in code|guides-building-a-process-in-code]]
- [[Getting started|guides-getting-started]]
- [[Hosting the interpreter|guides-hosting-the-interpreter]]
- [[Reading and writing BPMN XML|guides-reading-and-writing-bpmn]]
- [[Simulating a process|guides-simulating-a-process]]

**Concepts**

- [[Errors and escalation|concepts-errors-and-escalation]]
- [[Host capabilities|concepts-capabilities]]
- [[Interpreter, not engine|concepts-interpreter-not-engine]]
- [[The host port|concepts-host-port]]

**Reference**

- [[Packages|reference-packages]]
- [[Supported BPMN constructs|reference-supported-constructs]]

**Decision records**

- [[ADR 0001: BPMN semantics ship as a host-agnostic library|adr-0001-bpmn-semantics-ship-as-a-host-agnostic-library]]
- [[ADR 0002: The host port is synchronous and command-returning|adr-0002-the-host-port-is-synchronous-and-command-returning]]
- [[ADR 0003: Faults are a verdict, not a command|adr-0003-faults-are-a-verdict-not-a-command]]
- [[ADR 0004: Missing host capabilities refuse at graph-build time|adr-0004-capabilities-refuse-at-graph-build-time]]
- [[ADR 0005: The library owns a versioned payload format|adr-0005-the-library-owns-a-versioned-payload-format]]
- [[ADR 0006: Vendor extensions are retained as typed data|adr-0006-vendor-extensions-are-retained-as-typed-data]]
- [[ADR 0007: Work bindings have a JSON contract|adr-0007-work-bindings-have-a-json-contract]]
- [[ADR 0010: Work callbacks echo the started token|adr-0010-work-callbacks-echo-the-started-token]]
- [[ADR 0011: Hosts evaluate condition expressions through a synchronous port|adr-0011-hosts-evaluate-condition-expressions-through-a-synchronous-port]]
- [[ADR 0012: Hosts and error end events name BPMN errors|adr-0012-hosts-and-error-end-events-name-bpmn-errors]]
- [[ADR 0013: Host work availability is assessed after import|adr-0013-host-work-availability-is-assessed-after-import]]
- [[Decision records|adr-index]]
- [[Raised escalations survive a later fault|adr-0009-raised-escalations-survive-a-later-fault]]
- [[Variable read refusals preserve host faults|adr-0008-variable-read-refusals-preserve-host-faults]]

**Releases**

- [[BPMN 0.5.0 migration and release notes|releases-0.5.0]]
