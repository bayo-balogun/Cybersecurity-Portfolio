# Writable Files, Directories and PATH Assessment

## Objective
Identify writable files, directories, and executable search paths
that could allow an unprivileged user to influence privileged
program execution.

## Temporary Directories

The following directories were inspected:

- /tmp
- /var/tmp
- /dev/shm

They used mode 1777, including the sticky bit.

The sticky bit restricts users from deleting or renaming files
owned by other users within these shared writable directories,
subject to directory ownership and privilege rules.

## System Directory Review

The following locations were inspected:

- /usr/local
- /usr/local/bin
- /usr/local/sbin
- /opt
- /etc
- /usr
- /var
- /var/log
- /var/spool

The assessment account could not write to the inspected
system directories.

A search for writable regular files under /etc, /usr, /opt,
and /var, restricted to the same filesystem, returned no results.

A search for world-writable regular files in those locations,
with the same filesystem restriction, also returned no results.

## PATH Review

The assessment account's PATH included:

- /usr/local/sbin
- /usr/local/bin
- /usr/sbin
- /usr/bin
- /sbin
- /bin
- /usr/games
- /usr/local/games
- /snap/bin

None of the inspected PATH directories was writable by labuser.

The /sbin and /bin paths were symbolic links to /usr/sbin
and /usr/bin respectively.

## Security Assessment

No obvious writable system executable path or writable
system file was identified within the inspected scope.

The PATH configuration did not reveal an obvious opportunity
for labuser to replace commands executed through those directories.

The sticky-bit configuration on standard temporary directories
provided expected protection against arbitrary deletion of
other users' files.

## Limitations

The file searches were restricted to regular files on the
same filesystem. They do not constitute a complete audit
of every mount, symbolic link, socket, device, application
directory, or service dependency.

No conclusion is made that every file or executable on
the host is secure.
