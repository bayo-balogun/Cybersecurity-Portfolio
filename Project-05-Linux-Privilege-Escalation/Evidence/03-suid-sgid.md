# SUID and SGID Assessment

## Objective
Identify executables with SUID or SGID permissions and assess whether
their ownership, permissions, or intended functionality indicate
potential privilege-escalation exposure.

## Method
Enumerated SUID and SGID files on the local system using find.

## SUID Observations

The assessment identified SUID executables including:

- /usr/bin/sudo
- /usr/bin/su
- /usr/bin/passwd
- /usr/bin/pkexec
- /usr/bin/mount
- /usr/bin/umount
- /usr/bin/newgrp
- /usr/bin/gpasswd
- /usr/bin/chsh
- /usr/bin/chfn
- /usr/bin/fusermount3
- /usr/bin/vmware-user-suid-wrapper
- /usr/lib/openssh/ssh-keysign
- /usr/lib/polkit-1/polkit-agent-helper-1
- /usr/lib/dbus-1.0/dbus-daemon-launch-helper
- /usr/lib/xorg/Xorg.wrap
- /usr/sbin/pppd

## SGID Observations

Identified SGID executables included:

- /usr/bin/crontab
- /usr/bin/ssh-agent
- /usr/bin/chage
- /usr/bin/expiry
- /usr/sbin/unix_chkpwd
- /usr/sbin/pam_extrausers_chkpwd
- /usr/libexec/camel-lock-helper-1.2

Xorg.wrap was observed with both SUID and SGID permissions.

The crontab group had no supplementary members listed during
the account/group inspection.

## Additional Review

The pkexec executable was identified as version 124.
Its installed package was policykit-1 version
124-2ubuntu1.24.04.4.

The presence of pkexec alone does not establish exposure to
a known vulnerability. Distribution security backports and
package-specific patches must be considered when evaluating
known CVEs.

## Security Assessment

The identified executables represent privileged functionality
and therefore warrant appropriate maintenance and monitoring.

Their presence alone does not establish an exploitable
privilege-escalation path.

No confirmed SUID/SGID-based privilege escalation was identified
during this assessment.

## Limitations

The assessment identified candidate executables but did not
attempt to exploit them. A complete vulnerability determination
would require additional review of package security status,
application behavior, configuration, and applicable advisories.
