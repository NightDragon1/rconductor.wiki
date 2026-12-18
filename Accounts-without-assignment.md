> **Version:** applies to RCONductor 1.4. This page is new in 1.4.

# Accounts without assignment (new in 1.4)

An account that is neither server admin nor has an active assignment has no rights.
It is **not locked**: it can sign in, and a banner names the day it will be deleted.

## The countdown

- The wait is 90 days by default (setting `accounts.unassigned_retention`, 8 days to
  10 years).
- With a mail server and a mail address, mails go out 14, 7 and 2 days before.
- An accepted assignment, or a server admin role, stops the countdown. An open
  invitation does not.
- The RCON admin and the emergency admin are never counted.

```mermaid
flowchart LR
    A["Last assignment ends<br/>or account created without role"] --> B["Countdown starts<br/>banner shown"]
    B --> M["Mails at 14, 7, 2 days before"]
    B -->|"assignment accepted<br/>or server admin role"| OK["Countdown stops"]
    M --> D["Account deleted"]
```

## Finding and assigning them

Under **Users**, the list **Unassigned** shows these accounts with their deletion day
to the RCON admin, to server admins (when the last zone of the account was in one of
their areas) and to moderators who manage supporters (when it was one of their zones).
They can assign the person again from there.

## After the update to 1.4

At the first start of 1.4, accounts that have no server admin role and no rights in
the new model start their countdown at that moment. Nobody is deleted at once. The
audit entry `model.migrated` lists them; see [Things to note](Things-to-note#updates).
