<!-- Generated from man/plexdo-libraries-list.1.scd by tools/wiki-pages.sh. Edits made on the wiki
     are overwritten: change the source in the repository. -->

# NAME

plexdo-libraries-list - list the libraries on the Plex server

# SYNOPSIS

**plexdo libraries-list** \[*GLOBAL OPTIONS*\]

# DESCRIPTION

Lists every library section on the server: its numeric ID, its type, and
its title. Every command that takes a *LIBRARY* argument accepts either
the ID or the title shown here.

The list is also written to the shell completion cache, so that
completing a *LIBRARY* argument offers these libraries afterwards.

# ARGUMENTS

None.

# OPTIONS

None beyond the global options.

# GLOBAL OPTIONS

**-f**, **--format** *FORMAT*; **--json**

> Choose the output format. Every format carries the same three fields.

**-W**, **--wide**

> Never truncate the table; titles are the column that would shrink.

**--throttle** *SECONDS*

> No effect: listing the libraries is a single request.

**-v**, **--verbose**; **--debug**

> **--verbose** reports the connection to the server; **--debug** also
> reports the cache write.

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

One record per library:

**id**

> The library's numeric ID.

**type**

> **movie**, **show**, **artist** (music), or **photo**.

**title**

> The library's title.

# EXIT STATUS

**0** on success; **1** when the configuration or token is missing or
the server cannot be reached. See [**plexdo-conventions**(7)](plexdo-conventions).

# EXAMPLES

List the libraries as a table:

    $ plexdo libraries-list
    +----+--------+----------+
    | id | type   | title    |
    +----+--------+----------+
    | 1  | movie  | Movies   |
    | 2  | show   | TV Shows |
    | 3  | photo  | Photos   |
    | 4  | artist | Music    |
    +----+--------+----------+

The table is box-drawn on a console that can show the box characters;
the **+**, **-**, and **\|** form above is what a console that cannot
gets.

Print only the IDs of the show libraries, for a script:

    plexdo libraries-list --json | jq '.[] | select(.type == "show") | .id'

Save the list as CSV:

    plexdo libraries-list -f csv > libraries.csv

# SEE ALSO

[**plexdo-library-list**(1)](plexdo-library-list), [**plexdo-albums-list**(1)](plexdo-albums-list),
[**plexdo-titles-export**(1)](plexdo-titles-export), [**plexdo-rescan**(1)](plexdo-rescan),
[**plexdo-conventions**(7)](plexdo-conventions), **plexdo**(1)
