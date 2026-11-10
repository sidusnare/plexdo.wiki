<!-- Generated from man/plexdo-users-list.1.scd by tools/wiki-pages.sh. Edits made on the wiki
     are overwritten: change the source in the repository. -->

# NAME

plexdo-users-list - list the users the server is shared with

# SYNOPSIS

**plexdo users-list** \[*GLOBAL OPTIONS*\]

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

**username**

> The plex.tv username, empty for a managed account, which has none.

**email**

> The account's email address, empty likewise.

**plexdo status --section users** shows the same records.

# EXIT STATUS

**0** on success; **1** when the configuration or token is missing or
plex.tv cannot be reached. See [**plexdo-conventions**(7)](plexdo-conventions).

# EXAMPLES

List the users:

    $ plexdo users-list
    +----+---------+-------+
    | id | type    | title |
    +----+---------+-------+
    | 7  | home    | Alice |
    | 9  | friend  | Bob   |
    | 12 | managed | Kids  |
    +----+---------+-------+

The IDs and titles work interchangeably wherever a user is named:

    plexdo playlists-list 7
    plexdo playlists-list Alice

List only the managed accounts:

    plexdo users-list --json | jq -r '.[] | select(.type == "managed") | .title'

# SEE ALSO

[**plexdo-status**(1)](plexdo-status), [**plexdo-playlists-list**(1)](plexdo-playlists-list),
[**plexdo-show-watched-cp**(1)](plexdo-show-watched-cp), [**plexdo-conventions**(7)](plexdo-conventions), **plexdo**(1)
