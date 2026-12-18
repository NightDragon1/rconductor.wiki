> **Version:** applies to RCONductor 1.4. This page is new in 1.4.

# Assignments (new in 1.4)

An assignment gives one person one role in one zone: **moderator** or **supporter**,
with a command list of the same area. A person has at most one assignment per zone.
Through it, he has that role on every server of the zone.

## Who assigns whom

| Who | May assign |
| --- | --- |
| RCON admin | moderators and supporters, everywhere |
| Server admin | moderators and supporters in the zones of his areas |
| Moderator | supporters in his zones, only if his assignment has **May manage supporters** and the setting `supporters.enabled` is on |

A supporter's list may contain only passable commands.

## Where to do it

People are edited only under **Users**. Open a user and use **+ Assign to zone**, or
use **Invite or assign** and pick an existing user. The page **Zones** shows people
read only.

## Approval of supporters

A server admin can require approval of supporters that moderators add in his areas.
Until an admin of the area approves, the assignment waits as "awaiting approval", and
the moderator who made it cannot approve it. The switch is `approve_supporter_invites`
on `PATCH /me` of the API; the interface has no control for it yet.

## Leaving

Under **My profile**, tab **Assignments**, **Leave** ends one of your assignments after
a confirmation; the managers of the zone get a panel message. If a server admin leaves,
the other admins of those servers take over; without one, the RCON admin gets a
message.

```mermaid
stateDiagram-v2
    [*] --> Active: assigned
    [*] --> Waiting: supporter added by a moderator, approval required
    Waiting --> Active: admin of the area approves
    Waiting --> [*]: removed
    Active --> [*]: removed, left, or user deleted
```
