> **Version:** applies to RCONductor 1.4. This page is new in 1.4.

# Areas and zones (new in 1.4)

## Server admins

The RCON admin sets the server admins of each server under **Zones**, tab
**Server admins**. A server can have several admins, or none. Only the RCON admin
changes this; a server admin can only leave his own role (see
[Assignments](Assignments#leaving)).

## Areas

An **area** is the set of all servers with exactly the same admins. You never create
one; it forms by itself. "anna + ben" is the area of the servers that anna and ben
both administer. Servers without an admin form one area too; only the RCON admin
manages it. Command lists belong to an area.

## Zones

A **zone** is a named part of an area, such as Survival or PvP. Every server is in
exactly one zone. The admins of an area create, rename and delete zones, move servers
between them and set a say prefix for each zone. In the tab **Zones by area**, drag
servers between zones, or use **Move to ...** in the card menu.

- Every area has the zone **Unassigned**. A new server starts there. Servers there are
  for the admins only; nobody gets an assignment in it.
- A zone can be deleted only when it is empty: no servers, assignments or invitations.
- Two zones of one area never share a name; zones are never merged by themselves.

## When the admins of servers change

Moving a server to another admin changes its area, so the zones follow.

```mermaid
flowchart TD
    C["RCON admin changes the admins of servers"] --> Q{"What changes?"}
    Q -->|"server gets its first admin"| N["Server goes to Unassigned<br/>of the new area"]
    Q -->|"all servers of a zone alike"| W["Zone moves as a whole<br/>with people, invitations, say prefix"]
    Q -->|"only part of a zone"| P{"You choose"}
    P --> P1["Copy as new zone<br/>(default)"]
    P --> P2["Put into Unassigned"]
    P --> P3["Assign to all servers"]
    Q -->|"last admin of a zone goes"| L{"You choose"}
    L --> L1["Keep without admin<br/>(default)"]
    L --> L2["Dissolve"]
```

Nothing is saved before you confirm **Preview changes**, which lists the effects zone
by zone. If someone else changed the admins in the meantime, saving is refused and
the current state loads.
