<!-- Generated from man/plexdo-copy-playlist-all-users.1.scd by tools/wiki-pages.sh. Edits made on the wiki
     are overwritten: change the source in the repository. -->

# NAME

plexdo-copy-playlist-all-users - copy a playlist to every user it is
shared with

# SYNOPSIS

**plexdo copy-playlist-all-users** *SOURCE_USER* *PLAYLIST* \[**-o**\]
\[*GLOBAL OPTIONS*\]

# DESCRIPTION

Copies one of *SOURCE_USER*'s playlists to every user the server is
shared with, as [**plexdo-list-users**(1)](plexdo-list-users) lists them, each copy under the
playlist's own title. The admin account is not among them, and
*SOURCE_USER* is skipped, since the playlist is already theirs.

On each account where the title is already taken, the copy falls back to
the title followed by **admin copy**, and when that is taken too, that
user is skipped. **-o** instead replaces the playlist of that title.

The item list is printed once, since it is the same for everyone, and
then one line per user as each completes, so a long run shows progress:

    Movie Night (3 items)
    (the numbered item list)

      skipped  Fred  (source user)
      created  Alice  (Movie Night)
      created  Bob  (Movie Night admin copy)
      skipped  Cara  (both 'Movie Night' and 'Movie Night admin copy' already
               exist; use --overwrite to replace)
      skipped  Dan  (access denied (401) - no libraries are shared with 'Dan')

Each line is a single line; one is wrapped above only to fit this page.
Nothing that goes wrong for one user stops the others: a user the server
will not act for is **skipped**, and any other error is **failed**.

To give a playlist to the admin account, or to one user, see
[**plexdo-copy-playlist-to-user**(1)](plexdo-copy-playlist-to-user).

# ARGUMENTS

*SOURCE_USER*

> Whose playlist to copy, by numeric user ID or title; **0** is the
> admin account. See [**plexdo-conventions**(7)](plexdo-conventions).

*PLAYLIST*

> The playlist to copy, by title or ratingKey. A value made only of
> digits is always taken as a ratingKey.

# OPTIONS

**-o**, **--overwrite**

> On each account, replace a playlist already titled like the source,
> instead of falling back to the title followed by **admin copy**.

# GLOBAL OPTIONS

**-f**, **--format** *FORMAT*; **--json**

> A table prints the item list and the per-user lines shown above. A
> machine-readable format carries one record per user instead: **user**,
> **id**, **status**, **playlist**, and **detail**.

**-W**, **--wide**

> Never truncate the item table; titles are what would shrink.

**--throttle** *SECONDS*

> Paces the copies when there are more than 50 users. **0** turns pacing
> off.

**-v**, **--verbose**; **--debug**

> **--verbose** reports the title each copy is made under and whether it
> replaces anything; **--debug** adds the full error behind each
> **failed**.

**--debug-log** *PATH*

> Appends what **--debug** reports to *PATH* instead, with the run
> profiled: each phase's time, every HTTP request and its wait, CPU and
> memory use, and function run times. See **DEBUG LOG** in
> [**plexdo-conventions**(7)](plexdo-conventions).

**--dry-run**

> Decide each user's title and outcome, print the lines, and stop
> without creating or replacing anything.

**-V**, **--version**; **-h**, **--help**

> Print the version, or this command's help, and exit.

# OPTION INTERACTIONS

> ·
>
> Without **-o**, a taken title falls back to the title followed by
> **admin** copy; if that is taken too, that user is skipped and nothing
> of theirs is created or removed.

> ·
>
> With **-o**, the source's own title is always used, replacing any
> playlist of that title, and the **admin copy** fallback never applies.

# OUTPUT

Per user:

**user**, **id**

> The user's title and numeric ID.

**status**

> **created**, **replaced**, **skipped**, or **failed**.

**playlist**

> The title the copy was created under.

**detail**

> Why the user was skipped or failed: the source user, both titles
> taken, no access, or the server's error.

# EXIT STATUS

**0** once every user has been tried, even when some were skipped or
failed; their lines say so. **1** when *SOURCE_USER* or the playlist is
not found, when the playlist is empty, or when *SOURCE_USER* has nothing
shared and cannot be acted on. See [**plexdo-conventions**(7)](plexdo-conventions).

# EXAMPLES

Give every user a copy of the admin account's playlist:

    plexdo copy-playlist-all-users 0 "Movie Night"

Push an updated version, replacing everyone's earlier copy:

    plexdo copy-playlist-all-users 0 "Movie Night" -o

See who would get what, without copying:

    plexdo copy-playlist-all-users 0 "Movie Night" --dry-run

Share one user's playlist with everyone else, and list who failed:

    plexdo copy-playlist-all-users Alice "Road Trip" --json |
        jq -r '.[] | select(.status == "failed") | "\(.user): \(.detail)"'

# SEE ALSO

[**plexdo-copy-playlist-to-user**(1)](plexdo-copy-playlist-to-user), [**plexdo-build-randomize**(1)](plexdo-build-randomize),
[**plexdo-list-users**(1)](plexdo-list-users), [**plexdo-conventions**(7)](plexdo-conventions), **plexdo**(1)
