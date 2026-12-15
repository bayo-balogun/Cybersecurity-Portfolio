# Project 05 — Linux Privilege Escalation Assessment

## 1. Executive Summary

This project involved a local Linux privilege-escalation
assessment conducted from an unprivileged user account on
an Ubuntu 24.04 laboratory virtual machine.

The objective was to identify misconfigurations or excessive
privileges that could allow an ordinary user to obtain
unauthorized elevated access.

The assessment covered user privileges, filesystem permissions,
SUID/SGID executables, scheduled tasks, Linux capabilities,
writable paths, running services, and service configuration
permissions.

No confirmed privilege-escalation vulnerability or exploitable
path was identified within the scope of the assessment.

One item requiring additional review was identified:
the GStreamer PTP helper executable had the capabilities
cap_net_bind_service, cap_net_admin, and cap_sys_nice.

The presence of these capabilities does not independently
establish a vulnerability. Their necessity and operational
impact should be validated against the system's requirements.

The assessment was read-only. No privilege-escalation exploit
was executed, and no system security controls were deliberately
weakened.

## 2. Assessment Objectives

The assessment aimed to:

- Verify the privileges available to an ordinary user.
- Identify potentially dangerous SUID and SGID executables.
- Review filesystem ownership and permissions.
- Inspect scheduled tasks for writable execution paths.
- Identify file capabilities that may grant excessive privileges.
- Search for writable system files and executable directories.
- Review privileged services and their configuration permissions.
- Determine whether an observable privilege-escalation path
  could be established.

## 3. Assessment Scope

### Environment

- Platform: Ubuntu Linux
- Version: Ubuntu 24.04 LTS
- Environment: Controlled laboratory virtual machine
- Assessment identity: Unprivileged user account, labuser
- Assessment type: Local privilege-escalation review
- Approach: Read-only enumeration and permission analysis

### Areas Examined

1. User identity and sudo authorization
2. Filesystem permissions
3. SUID and SGID executables
4. Cron and scheduled tasks
5. Linux file capabilities
6. Writable files, directories, and PATH
7. Running services and service permissions

## 4. Methodology and Tools

The assessment used native Linux utilities to inspect
privileges, permissions, processes, and service configuration.

Tools included:

- id and groups — identify the assessment user's identity
  and group memberships.
- sudo -l — inspect authorized sudo privileges.
- ls and stat — examine ownership and file permissions.
- find — search for selected privileged or writable files.
- getcap — enumerate file capabilities.
- getent — inspect account and group information.
- dpkg-query — identify package ownership and versions.
- dpkg -V — check package verification attributes.
- file — identify executable file types.
- ps — inspect running process identities.
- systemctl — inspect service status and unit definitions.
- cat — inspect relevant configuration files.

The investigation emphasized whether an ordinary user
could cross a privilege boundary, rather than treating
the mere presence of privileged programs as evidence
of a vulnerability.

## 5. Findings and Observations

### 5.1 User Identity and Sudo Authorization

The assessment account was a standard, unprivileged user.

It did not belong to the sudo group and was not authorized to execute sudo commands.

The sudo authorization check returned:

"Sorry, user labuser may not run sudo on Ubuntu-Virtual-Machine."

The original administrative account remained separate
from the assessment account.

Assessment:
No direct sudo-based privilege escalation was identified.

Evidence:
Evidence/01-user-and-sudo.md

### 5.2 Filesystem Permissions

The review examined important system paths and sensitive
files, including /root, /etc/passwd, and /etc/shadow.

The /etc/shadow file was not readable by the assessment user.
The /root directory was inaccessible.

The SUID permission on /usr/bin/sudo was also reviewed.
Its presence does not bypass sudoers authorization.

Assessment:
The inspected filesystem permissions provided expected
separation between the unprivileged account and protected
system resources.

No obvious filesystem permission weakness was identified
within the inspected scope.

Evidence:
Evidence/02-filesystem-permissions.md

### 5.3 SUID and SGID Executables

The assessment identified several SUID and SGID executables,
including:

- /usr/bin/sudo
- /usr/bin/su
- /usr/bin/passwd
- /usr/bin/pkexec
- /usr/bin/mount
- /usr/bin/crontab
- /usr/lib/xorg/Xorg.wrap

These programs can perform operations involving elevated
privileges or group identities.

Their presence alone does not establish an exploitable
privilege-escalation vulnerability.

The installed PolicyKit package and pkexec version were
recorded. Version information alone was not treated as
proof of vulnerability status because distribution vendors
may apply security backports.

Assessment:
No confirmed SUID/SGID-based escalation path was established.

Evidence:
Evidence/03-suid-sgid.md

### 5.4 Cron and Scheduled Tasks

The review covered:

- /etc/crontab
- /etc/cron.d
- /etc/cron.hourly
- /etc/cron.daily
- /etc/cron.weekly
- /etc/cron.monthly
- The assessment user's crontab

The inspected system cron configuration and scripts
were root-owned and not writable by the assessment user.

The assessment user had no personal crontab.

No obvious writable scheduled task or cron-based escalation
path was identified in the inspected configuration.

Assessment:
No confirmed cron-based privilege-escalation path was found.

Evidence:
Evidence/04-cron-and-scheduled-tasks.md

### 5.5 Linux Capabilities

The capability enumeration identified capabilities assigned
to several executables, including:

- /usr/bin/ping
- /usr/bin/mtr-packet
- /usr/lib/snapd/snap-confine
- GStreamer gst-ptp-helper

The GStreamer helper had:

cap_net_bind_service
cap_net_admin
cap_sys_nice

The executable was root-owned and associated with the
libgstreamer1.0-0 package.

The installed package version was recorded as
1.24.2-1ubuntu0.2.

Package verification using dpkg -V returned no output
for the inspected package.

The assessment user's shell had zero values for its
inheritable, permitted, effective, and ambient capability
sets.

The cap_net_admin assignment on the GStreamer helper
was retained as a review item because this capability
allows significant network administration operations.

However, no exploit was attempted and no evidence established
that the helper provided an exploitable path to root.

Assessment:
No confirmed capability-based escalation was identified.
The GStreamer helper warrants further validation of
capability necessity and application behavior.

Evidence:
Evidence/05-linux-capabilities.md

### 5.6 Writable Files, Directories, and PATH

The assessment inspected standard temporary directories,
selected system directories, and the user's executable PATH.

The temporary directories used mode 1777, including
the sticky bit.

No writable regular files were identified by the targeted
searches under /etc, /usr, /opt, and /var when restricted
to the same filesystem.

No world-writable regular files were identified by the
corresponding targeted search.

The inspected PATH directories were not writable by
the assessment account.

Assessment:
No obvious writable system executable path or writable
system file was identified within the tested scope.

Evidence:
Evidence/06-writable-paths.md

### 5.7 Services and Privileged Execution

The assessment reviewed Apache2, SSH, Cron, and Snapd.

It examined:

- Service unit file ownership and permissions
- Executable ownership and permissions
- Selected service configuration directories
- Process identities
- Execution commands and environment file references
- Service drop-in override directories

The Apache parent process ran as root while its worker
processes ran as www-data.

The SSH listener, cron daemon, and snapd daemon ran as root.

The inspected unit files, service executables, and
configuration directories were root-owned and protected
from modification by the assessment account.

No service drop-in override directories were found for
the four reviewed services.

Assessment:
No obvious writable service definition, executable,
configuration path, or startup override was identified.

No confirmed service-based privilege-escalation path
was established within the inspected scope.

Evidence:
Evidence/07-service-permissions.md

## 6. Overall Risk Assessment

### Confirmed Privilege-Escalation Vulnerabilities

None identified within the tested scope.

### Review Item

GStreamer gst-ptp-helper:

- Assigned capabilities include cap_net_admin.
- Executable is root-owned.
- Package ownership was identified.
- Package verification returned no output.
- The necessity and operational impact of the assigned
  capabilities should be validated.

This is an item for further security review, not a confirmed
vulnerability.

### General Observations

The assessment demonstrated that privileged executables,
services, and capabilities must be evaluated in context.

A root-owned process, SUID executable, or capability-bearing
program is not automatically exploitable.

An escalation finding requires evidence of a usable path
that allows an unprivileged user to cross a security boundary.

## 7. Recommendations

1. Continue applying security updates from trusted Ubuntu
   repositories.

2. Review the GStreamer helper's assigned capabilities
   and confirm that each is required for its intended
   functionality.

3. Maintain restrictive ownership and permissions on
   privileged executables, system configuration files,
   service definitions, and scheduled task scripts.

4. Periodically audit SUID/SGID executables and file
   capabilities for unexpected changes.

5. Review enabled services and remove unnecessary services
   only after confirming operational requirements.

6. Continue monitoring scheduled tasks and privileged
   service execution paths for unexpected modifications.

7. Repeat targeted permission and privilege reviews after
   significant system or package changes.

## 8. Limitations

This was a targeted local privilege-escalation assessment,
not a complete security audit of the operating system.

The following limitations apply:

- No privilege-escalation exploits were executed.
- No kernel vulnerability assessment was performed.
- No exhaustive source-code review was conducted.
- Writable-file searches were restricted to regular files
  and the same filesystem.
- Not every mount point, application directory, service,
  dependency, timer, socket, or startup mechanism was examined.
- Package verification output was not treated as proof
  that software is free of vulnerabilities.
- No complete vendor security-advisory analysis was performed.

The absence of a confirmed finding does not prove that
the system contains no vulnerabilities.

## 9. Conclusion

The assessment reviewed several important Linux privilege
boundaries from the perspective of an unprivileged user.

It demonstrated practical use of native Linux tools to
investigate account authorization, filesystem permissions,
SUID/SGID programs, cron, capabilities, writable paths,
and privileged services.

No confirmed privilege-escalation path was identified
within the tested scope.

The GStreamer helper's assigned capabilities remain
a review item for further validation.

The project reinforces an important security principle:
identify the privilege boundary, investigate whether an
untrusted user can influence it, and require evidence
before declaring a vulnerability.

---

**Project:** 05 — Linux Privilege Escalation Assessment
**Platform:** Ubuntu 24.04 LTS
**Assessment Account:** labuser
**Assessment Date:** 15 December 2026
**Assessment Type:** Read-only local security assessment
