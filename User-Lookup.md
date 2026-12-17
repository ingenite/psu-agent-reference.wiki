# User lookup

**User lookup** (`/par-it-internal/user-lookup` in PSU) is a read-only page in PAR
IT Internal. A Service Desk rep searches for a person by name, email, UPN or SAM
account name, then sees their account, Intune and Jamf devices, CMDB assets and
Jira tickets together instead of in several separate tools.

## A starting point, not a finished tool

This page is a demonstration of what PSU can bring together. It shows the fields
a rep usually checks first, laid out one way. Your Service Desk may need other
fields, other systems, other rules, or actions such as unlocking an account. Treat
it as something to adapt with your agent, not as a complete answer.

## Design decisions

- **Ambiguity stays visible.** When two people match a search, you choose. When
  two accounts share a UPN, both are shown and neither is picked.
- **One failed system doesn't blank the page.** Each source loads on its own; an
  unavailable source shows an error in its own section, and the rest still works.
- **Problems are written out.** Status chips state each value and add an icon for problems,
  so meaning never depends on color alone.

## Try it

The page lists sample people, each showing a case a rep meets: a locked-out
account, a disabled account, an expired password, a cloud-only account, and more.
All of the data is synthetic, shaped like each vendor's output; live AD, Entra,
Jamf and Jira connections have not been built. See the errata.
