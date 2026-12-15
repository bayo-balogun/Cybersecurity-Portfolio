# Service Permissions and Privilege Boundary Assessment

## Objective
Determine whether an unprivileged user can modify privileged
service definitions, executables, configuration files,
environment files, or startup instructions.

## Services Reviewed

The following system services were examined:

- Apache2
- SSH
- Cron
- Snapd

The assessment included service status, process identities,
systemd unit definitions, executable ownership, and selected
configuration paths.

## Unit File Permissions

The inspected service unit files were owned by root
and were not writable by the assessment account.

The following paths were reviewed:

- /lib/systemd/system/apache2.service
- /lib/systemd/system/ssh.service
- /lib/systemd/system/cron.service
- /lib/systemd/system/snapd.service

## Executable Permissions

The service executables were root-owned and did not grant
the assessment account write access.

The following executables were reviewed:

- /usr/sbin/apache2
- /usr/sbin/sshd
- /usr/sbin/cron
- /usr/lib/snapd/snapd

Apache's control script, /usr/sbin/apache2ctl, was also
reviewed. The /usr/sbin/apachectl symbolic link pointed
to this root-owned script.

## Process Identity Review

The process review showed:

- Apache parent process running as root.
- Apache worker processes running as www-data.
- SSH listener running as root.
- Cron daemon running as root.
- Snapd daemon running as root.

The Apache parent/worker separation is consistent with
a service that uses a privileged parent and less-privileged
worker processes.

A root-owned service process is not automatically a
vulnerability. The relevant question is whether an
unprivileged user can influence its privileged execution.

## Service Configuration and Environment

The inspected configuration directories were root-owned
and not writable by the assessment account.

The following paths were reviewed:

- /etc/apache2
- /etc/ssh
- /etc/systemd/system
- /lib/systemd/system

The service definitions were inspected for execution
commands, environment files, and drop-in overrides.

No service drop-in override directories were found for
the four reviewed services.

The optional snapd environment file
/var/lib/snapd/environment/snapd.conf was absent.
Its systemd EnvironmentFile entry used a leading hyphen,
which means absence of that file is not fatal to service startup.

The Apache control script and its target were also protected
from modification by the assessment account.

## Security Assessment

The reviewed service definitions, executables, and selected
configuration paths were protected by root ownership and
permissions.

No obvious writable service executable, unit file,
configuration directory, or startup override was identified.

No confirmed service-based privilege-escalation path
was established within the inspected scope.

## Limitations

This was a targeted review of four services and selected
associated files and directories.

It was not an exhaustive review of every system service,
systemd dependency, environment variable, timer, socket,
application hook, or service-related script.

No service modification or exploitation was attempted.
