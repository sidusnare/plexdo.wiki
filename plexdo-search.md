<!-- Generated from man/plexdo-search.1.scd by tools/wiki-pages.sh. Edits made on the wiki
     are overwritten: change the source in the repository. -->

# NAME

plexdo-search - search the libraries a user can see

# SYNOPSIS

**plexdo search** *USER* *QUERY* \[**--media-type** *TYPE*\]
\[**--library-id** *LIBRARY*\] \[*GLOBAL OPTIONS*\]

# DESCRIPTION

Searches for titles matching *QUERY*, as *USER* sees the server: only
the libraries shared with *USER* are searched, and only what they hold
is found. Each library is searched in turn using Plex's own library
search, which performs a prefix and substring match on titles.

With **--media-type**, only the libraries that can hold that type are
searched: episodes are looked for in show libraries, not among the
films.

A library in which the search fails is skipped, and the others are still
searched. The failure is only reported, as a warning naming the library
and the reason, when the search found nothing at all: with results in
hand it is beside the point, and **--debug** shows it regardless.

# ARGUMENTS

*USER*

> Whose view of the server to search, by numeric user ID or title; **0**
> is the admin account, which sees every library. See
> [**plexdo-conventions**(7)](plexdo-conventions).

*QUERY*

> The text to search for. Quote it when it contains spaces.

# OPTIONS

**--media-type** *TYPE*

> Return only results of this kind: **movie**, **show**, **episode**,
> **track**, **photo**, **album**, or **artist**.

**--library-id** *LIBRARY*

> Search only this library, by numeric ID or title. Unlike the **-l**
> option of some other commands, this one has no short form.

# GLOBAL OPTIONS

**-f**, **--format** *FORMAT*; **--json**

> Choose the output format. Every format carries the same four fields.

**-W**, **--wide**

> Never truncate the table; titles are what would shrink.

**--throttle** *SECONDS*

> No effect: libraries are searched one request each, without pacing.

**-v**, **--verbose**; **--debug**

> **--verbose** reports the search being made and when nothing was
> found; **--debug** adds how the user's server connection was made.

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

> ·
>
> **--media-type** is applied in every library searched, including those
> that cannot hold that kind of item. Plex may refuse such a search:
> each library that does is reported as a warning and skipped. Adding
> **--library-id** for a library of the right kind avoids those
> warnings.

> ·
>
> **--library-id** must name a library *USER* can see; one that is not
> shared with *USER* is reported as not found.

# OUTPUT

One record per result:

**ratingKey**

> The result's ratingKey, which commands taking a *ratingKey* accept.

**libraryId**

> The ID of the library it was found in.

**type**

> What it is: **movie**, **show**, **episode**, **track**, and so on.

**title**

> Its title; an episode's is shown as **Show - Episode**.

No results gives an empty table, or an empty list in a machine-readable
format.

# EXIT STATUS

**0** on success, results found or not, including when a library could
not be searched. **1** when *USER* or the library is not found, when the
library named cannot hold the **--media-type** asked for, or when *USER*
has nothing shared and cannot be acted on. See
[**plexdo-conventions**(7)](plexdo-conventions).

# EXAMPLES

Search everything the admin account can see:

    plexdo search 0 "wire"

Search as another user, by title, for films only:

    plexdo search Alice heat --media-type movie

Look for episodes in one library, so that libraries which cannot hold
episodes are not searched at all:

    plexdo search 0 "pilot" --media-type episode --library-id "TV Shows"

Find a film's ratingKey for another command:

    key=$(plexdo search 0 "Heat" --media-type movie --json | jq '.[0].ratingKey')
    plexdo show-metadata "$key"

# SEE ALSO

[**plexdo-library-list**(1)](plexdo-library-list), [**plexdo-show-metadata**(1)](plexdo-show-metadata),
[**plexdo-users-list**(1)](plexdo-users-list), [**plexdo-conventions**(7)](plexdo-conventions), **plexdo**(1)
