# Linux Capabilities Assessment

## Objective
Identify file capabilities and assess whether they provide
unprivileged users with excessive or exploitable privileges.

## Method
Enumerated file capabilities across the filesystem using getcap.

## Observations

The assessment identified capabilities on several executables,
including:

- /usr/bin/ping: cap_net_raw=ep
- /usr/bin/mtr-packet: cap_net_raw=ep
- /usr/lib/snapd/snap-confine: multiple administrative capabilities
- GStreamer gst-ptp-helper:
  cap_net_bind_service,cap_net_admin,cap_sys_nice=ep

The assessment user's shell capability status showed:

- CapInh: 0000000000000000
- CapPrm: 0000000000000000
- CapEff: 0000000000000000
- CapAmb: 0000000000000000

The shell had no effective capabilities.

## GStreamer Helper Review

The gst-ptp-helper executable was identified as belonging to
the libgstreamer1.0-0 package.

Observed package version:
1.24.2-1ubuntu0.2

The executable was owned by root and did not grant ordinary
users write access.

The assigned capabilities included cap_net_admin, which
warrants review because it permits significant network
administrative operations.

Package verification using dpkg -V returned no output for
the inspected package.

This check does not independently establish that the program
is free of vulnerabilities or that every installed file
is trustworthy.

## Security Assessment

The assessment user's shell did not possess effective
capabilities.

The GStreamer helper was identified as a review item due
to its assigned capabilities. Its presence alone does not
establish an exploitable privilege-escalation path.

No confirmed capability-based privilege escalation was
identified.

## Limitations

The assessment identified capability assignments and
reviewed selected executable properties. It did not attempt
to exploit the identified capabilities or exhaustively
audit the behavior of every capability-bearing program.
