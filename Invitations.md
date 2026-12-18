> **Version:** applies to RCONductor 1.4. This page is new in 1.4.

# Invitations (new in 1.4)

**Invite or assign** is the one dialog, under **Users** and **Zones**, for two things:
give an existing user an assignment right away, or create a link.

An invitation link names a role, one or more zones of **one** area, a command list
and, for a moderator, whether he may manage supporters. It is valid for 72 hours by
default (setting `invite.lifetime`). It sits in the zone: if the zone moves to another
area, the invitation moves with it.

## New and existing accounts

- A **new person** opens the link and creates an account; the assignment starts with
  that.
- An **existing account** opens the link while signed in. The invitation then shows
  as **Invitation open** under **My profile**, tab **Assignments**, with **Accept** and
  **Decline**. No new password is needed.
- The RCON admin can also invite an account without a role. It has no rights until
  it becomes a server admin or gets an assignment.

```mermaid
sequenceDiagram
    participant A as Admin
    participant P as Panel
    participant U as Invited person
    A->>P: Invite or assign: role, zones, list
    P-->>A: Link (shown once)
    A->>U: sends the link
    alt new person
        U->>P: opens the link, creates an account
        P-->>U: assignment active
    else existing account
        U->>P: opens the link while signed in
        P-->>U: "Invitation open" in My profile
        U->>P: Accept or Decline
        P-->>U: assignment active, or nothing
    end
```

## Approval

When a moderator invites a supporter and a server admin of the area requires approval,
the invitation is invisible and cannot be used until an admin of the area approves
it. The audit log records invitations without their token. Whoever made an open
invitation, and the RCON admin, can withdraw it.
