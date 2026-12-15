# Filesystem Permission Assessment

## Objective
Inspect sensitive filesystem locations and account-management files
for permissions that could allow an unprivileged user to cross
privilege boundaries.

## Assessment Account
- Username: labuser
- Privilege level: Unprivileged

## Observations

| Path | Observed permissions | Owner | Assessment |
|---|---|---|---|
| / | 755 | root:root | Standard directory access |
| /root | 700 | root:root | Inaccessible to labuser |
| /etc | 755 | root:root | Not writable by labuser |
| /etc/passwd | 644 | root:root | Readable, not writable |
| /etc/shadow | 640 | root:shadow | Access denied to labuser |
| /usr/bin/sudo | 4755 | root:root | SUID executable; sudoers policy still applies |
| /home/labuser | 750 | labuser:labuser | Restricted home directory |

An attempt to read /etc/shadow returned Permission denied.

The /root directory was also inaccessible to the assessment account.

The /etc/passwd file was readable. This is expected on a typical
Linux system and does not expose password hashes stored in /etc/shadow.

The SUID permission on /usr/bin/sudo does not independently grant
administrative authorization. The sudoers policy determines which
commands a user may execute through sudo.

## Security Assessment

No obvious filesystem permission weakness was identified in the
inspected paths.

The inspected sensitive files and directories retained appropriate
ownership and access restrictions.

## Limitations

This was a targeted inspection of selected paths, not a complete
filesystem permission audit. Other files, mounted filesystems,
application directories, and service-specific paths may have
different permissions.
