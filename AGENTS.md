# AGENTS.md

Read this before changing the repository. It applies to people and agents.

## No organization data embedded

No organization information is embedded here; it is read from the organization's canon. This rule is checked in every change, adjustment, modification and development, in code, templates, personas, skills, documentation, tests and examples: none names an organization's own facts, such as its repositories, hosts, IP addresses, accounts, people, domains, vault names or the paths of its pack (for example `infrastructure/hosted/<organization>/...`). They are read at runtime from the organization's canon and the declarations it points to; examples use placeholders such as `<organization>/<repository>`, `<host>` or `example.test`. A host is property of an organization; a host does not exist in every organization.

## Who merges a grant

A merge that grants something, for example a host declared on the pack's `main` becoming servable, is done by the organization's owner or by someone the owner gave that power. That merge is the control.
