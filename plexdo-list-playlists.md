<!-- Generated from man/plexdo-list-playlists.1.scd by tools/wiki-pages.sh. Edits made on the wiki
     are overwritten: change the source in the repository. -->

# NAME

plexdo-list-playlists - list a user's playlists

# SYNOPSIS

**plexdo list-playlists** *USER* \[*GLOBAL OPTIONS*\]

# DESCRIPTION

Lists the playlists belonging to *USER*, with how many items each holds.
Smart playlists are listed alongside ordinary ones. Every command that
names an existing playlist accepts either its title or the ratingKey
shown here.

The list is also written to the shell completion cache, so that
completing a playlist argument for *USER* offers these playlists
afterwards.

# ARGUMENTS

*USER*

> Whose playlists to list, by numeric user ID or title; **0** is the
> admin account. See [**plexdo-conventions**(7)](plexdo-conventions).

# OPTIONS

None beyond the global options.

# GLOBAL OPTIONS

**-f**, **--format** *FORMAT*; **--json**

> Choose the output format. Every format carries the same three fields.

**-W**, **--wide**

> Never truncate the table; playlist titles are what would shrink.

**--throttle** *SECONDS*

> No effect: the playlists come back in a single request.

**-v**, **--verbose**; **--debug**

> **--verbose** reports the connection; **--debug** adds how the user's
> connection was made and the cache write.

**--debug-log** *PATH*

> Appends what **--debug** reports to *PATH* instead, with the run
> profiled: each phase's time, every HTTP request and its wait, CPU and
> memory use, and function run times. See **DEBUG LOG** in
> [**plexdo-conventions**(7)](plexdo-conventions).

**--dry-run**

> No effect: nothing on the server changes.

**-V**, **--version**; **-h**, **--help**

> Print the version, or this command's help, and exit.

# OPTION INTERACTIONS

None: the command takes no options of its own.

# OUTPUT

One record per playlist:

**ratingKey**

> The playlist's ratingKey, which playlist arguments accept.

**title**

> Its title, which playlist arguments also accept.

**items**

> How many items it holds.

# EXIT STATUS

**0** on success. **1** when *USER* is not found or has nothing shared
and cannot be acted on. See [**plexdo-conventions**(7)](plexdo-conventions).

# EXAMPLES

List the admin account's playlists:

    $ plexdo list-playlists 0
    +-----------+-------------+-------+
    | ratingKey | title       | items |
    +-----------+-------------+-------+
    | 9001      | Movie Night | 12    |
    | 9002      | Mix         | 40    |
    +-----------+-------------+-------+

List another user's, by title:

    plexdo list-playlists Alice

Find the ratingKey of a playlist by title, for a script:

    plexdo list-playlists 0 --json |
        jq '.[] | select(.title == "Movie Night") | .ratingKey'

# SEE ALSO

[**plexdo-list-playlist**(1)](plexdo-list-playlist), [**plexdo-export-playlist**(1)](plexdo-export-playlist),
[**plexdo-copy-playlist-to-user**(1)](plexdo-copy-playlist-to-user), [**plexdo-conventions**(7)](plexdo-conventions),
**plexdo**(1)
