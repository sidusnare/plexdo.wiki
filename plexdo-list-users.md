<!-- Generated from man/plexdo-list-users.1.scd by tools/wiki-pages.sh. Edits made on the wiki
     are overwritten: change the source in the repository. -->

# NAME

plexdo-list-users - list the users the server is shared with

# SYNOPSIS

**plexdo list-users** \[*GLOBAL OPTIONS*\]

# DESCRIPTION

Lists the accounts associated with the admin account: Plex Home members,
managed accounts, and friends the server is shared with. Every command
that takes a *USER* argument accepts either the ID or the title shown
here.

The admin account itself is not listed. Commands refer to it as user
**0**.

The list is also written to the shell completion cache, so that
completing a *USER* argument offers these users afterwards.

# ARGUMENTS

None.

# OPTIONS

None beyond the global options.

# GLOBAL OPTIONS

**-f**, **--format** *FORMAT*; **--json**

> Choose the output format. Every format carries the same three fields.

**-W**, **--wide**

> Never truncate the table; titles are what would shrink.

**--throttle** *SECONDS*

> No effect: the users come back in a single request.

**-v**, **--verbose**; **--debug**

> **--verbose** reports the connection to the server; **--debug** also
> reports the cache write.

**--debug-log** *PATH*

> Appends what **--debug** reports to *PATH* instead, with the run
> profiled: each phase's time, every HTTP request and its wait, CPU and
> memory use, and function run times. See **DEBUG LOG** in
> [**plexdo-conventions**(7)](plexdo-conventions).

**--dry-run**

> No effect: nothing on the server or the account changes.

**-V**, **--version**; **-h**, **--help**

> Print the version, or this command's help, and exit.

# OPTION INTERACTIONS

None: the command takes no options of its own.

# OUTPUT

One record per user:

**id**

> The user's numeric ID, which *USER* arguments accept.

**type**

> **managed** for a restricted account of the Plex Home, **home** for
> any other Plex Home member, **friend** for a friend, and **shared**
> for anyone else the server is shared with.

**title**

> The user's display name, which *USER* arguments also accept.

For their usernames and email addresses as well, see **plexdo status
--section users**.

# EXIT STATUS

**0** on success; **1** when the configuration or token is missing or
plex.tv cannot be reached. See [**plexdo-conventions**(7)](plexdo-conventions).

# EXAMPLES

List the users:

    $ plexdo list-users
    +----+---------+-------+
    | id | type    | title |
    +----+---------+-------+
    | 7  | home    | Alice |
    | 9  | friend  | Bob   |
    | 12 | managed | Kids  |
    +----+---------+-------+

The IDs and titles work interchangeably wherever a user is named:

    plexdo list-playlists 7
    plexdo list-playlists Alice

List only the managed accounts:

    plexdo list-users --json | jq -r '.[] | select(.type == "managed") | .title'

# SEE ALSO

[**plexdo-status**(1)](plexdo-status), [**plexdo-list-playlists**(1)](plexdo-list-playlists),
[**plexdo-copy-watched**(1)](plexdo-copy-watched), [**plexdo-conventions**(7)](plexdo-conventions), **plexdo**(1)
