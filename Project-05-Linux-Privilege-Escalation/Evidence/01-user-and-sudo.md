# User Accounts and Sudo Privileges

## Objective
Determine whether the assessment account has administrative privileges
or access to sudo-authorized commands.

## Assessment Account
- Username: labuser
- UID: 1001
- Primary group: labuser
- Supplementary group: users
- Sudo access: Not authorized

## Observations

The assessment account was created as a separate, unprivileged user.

The command `sudo -l` returned:

    Sorry, user labuser may not run sudo on Ubuntu-Virtual-Machine.

The account's identity and group membership confirmed that it was not
a member of the sudo group.

The original administrative account, ubuntu, had sudo privileges.
Its administrative access was kept separate from the assessment account.

## Security Assessment

No direct sudo-based privilege escalation path was identified for
labuser during this check.

The separation between the administrative account and the assessment
account provided an appropriate baseline for testing privilege boundaries.

## Limitations
This check assessed the account's direct sudo authorization. It does not
rule out indirect privilege escalation through vulnerable services,
misconfigured permissions, scheduled tasks, capabilities, or other
system components.
