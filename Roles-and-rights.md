> **Version:** applies to RCONductor 1.4. This page is new in 1.4.

# Roles and rights (new in 1.4)

RCONductor decides what a person may do **per server**. The backend checks every
request; the interface only hides what you may not use. Without a role on a server,
that server does not exist for you.

## Who may do what

| Role on a server | Commands | Agent functions | Manages |
| --- | --- | --- | --- |
| RCON admin | free, on all servers | all, everywhere | everything, including accounts and the server admins |
| Server admin | free | all, on his servers | zones of his areas, command lists, moderators and supporters there |
| Moderator | only his command list | none | supporters of his zones, if allowed |
| Supporter | only the passable commands of his list | none | nothing |

The RCON admin is a kind of account. Every other account is a member; its role on
each server comes from being a server admin of that server or from an assignment in
the zone of that server.

## How the roles fit together

```mermaid
flowchart TD
    R["RCON admin<br/>all servers, all accounts"]
    R -->|"sets server admins per server"| S["Server admin<br/>his servers"]
    S -->|"servers with the same admins"| A["Area"]
    A --> Z1["Zone Survival"]
    A --> Z2["Zone PvP"]
    A --> U["Zone Unassigned<br/>admins only"]
    Z1 -->|"assignment + command list"| M["Moderator"]
    Z2 -->|"assignment + command list"| M2["Moderator"]
    M -->|"if allowed"| P["Supporter"]
    Z1 -->|"assignment + command list"| P
```

Details: [Areas and zones](Areas-and-zones), [Assignments](Assignments),
[Invitations](Invitations), [Accounts without assignment](Accounts-without-assignment).

## Who changes accounts

Only the RCON admin locks, deletes and deactivates accounts and resets passwords,
two-factor sign-in and sessions. Server admins and moderators only remove
assignments in their own zones.

## Changes work at once

Changes of server admins, zones and assignments need no new sign-in. They apply
from the next request, and to an open connection from its next message. Locking or
deleting a user, or a change of his password, still ends his sessions.

## Who sees whom

Real name, picture and contact details are visible to the user, the RCON admin and
whoever manages that user. Everyone else sees only the username. Server admins who
share an area see each other read only. The history and the live console show
commands by role:

| Viewer | Sees the commands of |
| --- | --- |
| RCON admin | everyone, on all servers |
| Server admin | server admins, moderators and supporters |
| Moderator, supporter | moderators and supporters |
