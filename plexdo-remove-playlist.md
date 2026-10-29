<!-- Generated from man/plexdo-remove-playlist.1.scd by tools/wiki-pages.sh. Edits made on the wiki
     are overwritten: change the source in the repository. -->

# NAME

plexdo-remove-playlist - delete a playlist from a user's account

# SYNOPSIS

**plexdo remove-playlist** *USER* *PLAYLIST* \[*GLOBAL OPTIONS*\]

# DESCRIPTION

Deletes one of *USER*'s playlists. Only the playlist goes: the films,
episodes, and tracks it held are untouched, and so is any other user's
copy of it.

There is no confirmation prompt, and Plex has no way to undo the
deletion. Use **--dry-run** to check which playlist a title or ratingKey
resolves to first.

# ARGUMENTS

*USER*

> Whose playlist it is, by numeric user ID or title; **0** is the admin
> account. See [**plexdo-conventions**(7)](plexdo-conventions).

*PLAYLIST*

> The playlist, by title or ratingKey. A value made only of digits is
> always taken as a ratingKey.

# OPTIONS

None beyond the global options.

# GLOBAL OPTIONS

**-f**, **--format** *FORMAT*; **--json**

> No effect: the command prints one plain line in any format.

**-W**, **--wide**

> No effect: there is no table.

**--throttle** *SECONDS*

> No effect: the deletion is a single request.

**-v**, **--verbose**; **--debug**

> **--verbose** reports the playlist being removed, and under
> **--dry-run** that the deletion was skipped.

**--debug-log** *PATH*

> Appends what **--debug** reports to *PATH* instead, with the run
> profiled: each phase's time, every HTTP request and its wait, CPU and
> memory use, and function run times. See **DEBUG LOG** in
> [**plexdo-conventions**(7)](plexdo-conventions).

**--dry-run**

> Find the playlist, fail as usual if it cannot be found, and stop
> without deleting it. Nothing is printed on standard output; add
> **--verbose** to see what would have been removed.

**-V**, **--version**; **-h**, **--help**

> Print the version, or this command's help, and exit.

# OPTION INTERACTIONS

None: the command takes no options of its own.

# OUTPUT

One line naming the playlist as it was given:

    Deleted playlist: 'Movie Night'

# EXIT STATUS

**0** on success. **1** when *USER* or *PLAYLIST* is not found, when
*PLAYLIST* is a ratingKey belonging to something other than a playlist,
or when *USER* has nothing shared and cannot be acted on. See
[**plexdo-conventions**(7)](plexdo-conventions).

# EXAMPLES

Check what would be removed, then remove it:

    plexdo remove-playlist 0 "Old Mix" --dry-run --verbose
    plexdo remove-playlist 0 "Old Mix"

Remove one of another user's playlists by ratingKey, which is
unambiguous even if they have two playlists of the same title:

    plexdo remove-playlist Alice 9104

# SEE ALSO

[**plexdo-list-playlists**(1)](plexdo-list-playlists), [**plexdo-clean-playlist**(1)](plexdo-clean-playlist),
[**plexdo-copy-playlist-all-users**(1)](plexdo-copy-playlist-all-users), [**plexdo-conventions**(7)](plexdo-conventions),
**plexdo**(1)
