<!-- Generated from man/plexdo-build-randomize.1.scd by tools/wiki-pages.sh. Edits made on the wiki
     are overwritten: change the source in the repository. -->

# NAME

plexdo-build-randomize - shuffle a playlist into a new one

# SYNOPSIS

**plexdo build-randomize** *USER* *SOURCE* *DEST* \[**-o**\] \[**--m3u**
*PATH* \[**-p** *PREFIX*\]\] \[**-u** *TARGET* \| **-a**\] \[*GLOBAL
OPTIONS*\]

# DESCRIPTION

Shuffles one of *USER*'s playlists into a new playlist titled *DEST*,
leaving *SOURCE* as it was. The shuffle draws on the operating system's
secure random source rather than a predictable generator, so every order
is equally likely, and running the command again gives a different
order.

The whole list is built before anything is created, then shown as a
numbered preview, and the playlist is created in a single request.
Nothing is created when *SOURCE* is empty.

By default *DEST* is created on *USER*'s own account, beside *SOURCE*.
**-u** creates it for another user instead, and **-a** for every user.
See **USERS** below.

# ARGUMENTS

*USER*

> Whose playlist *SOURCE* is, by numeric user ID or title; **0** is the
> admin account. See [**plexdo-conventions**(7)](plexdo-conventions).

*SOURCE*

> The playlist to shuffle, by title or ratingKey. A value made only of
> digits is always taken as a ratingKey.

*DEST*

> The title of the new playlist. It may not be *SOURCE*'s own title
> without **-o**, and with **-o** the source is replaced by its own
> shuffle.

# OPTIONS

**-o**, **--overwrite**

> Replace an existing playlist titled *DEST*. Without it, a taken name
> is refused: see **OPTION INTERACTIONS**.

**--m3u** *PATH*

> Also write the shuffled items to an M3U file at *PATH*, replacing any
> file already there. A leading **~** is expanded. Each entry carries
> the item's length in seconds (**-1** when unknown), its title, and the
> path of its file.

**-p**, **--prefix** *PREFIX*

> Rewrite the paths written by **--m3u** so the server's library root is
> replaced by *PREFIX*. See **REWRITING EXPORTED PATHS** in
> [**plexdo-conventions**(7)](plexdo-conventions).

**-u**, **--user** *TARGET*

> Create *DEST* for this user rather than for *USER*, by numeric user ID
> or title; **0** is the admin account. *SOURCE* is still read from
> *USER*.

**-a**, **--all-users**

> Create *DEST* for every user on the server, the admin account
> included. *SOURCE* is still read from *USER*.

# USERS

With **-u** or **-a**, the shuffled list is printed once, followed by
one line per user as each completes: **created**, **replaced**,
**skipped** (the title is taken, or the server will not act for that
user), or **failed**. Nothing that goes wrong for one user stops the
others. Every user gets the same order, since the shuffle happens once.

# GLOBAL OPTIONS

**-f**, **--format** *FORMAT*; **--json**

> Choose the format of the preview. With **-u** or **-a**, a
> machine-readable format carries one record per user instead: **user**,
> **id**, **status**, **playlist**, and **detail**.

**-W**, **--wide**

> Never truncate the preview table; titles are what would shrink.

**--throttle** *SECONDS*

> Paces **-a** when there are more than 50 users. **0** turns pacing
> off. Otherwise no effect.

**-v**, **--verbose**; **--debug**

> **--verbose** reports how many items were shuffled, the creation or
> replacement, and under **-a** how many users were served.

**--debug-log** *PATH*

> Appends what **--debug** reports to *PATH* instead, with the run
> profiled: each phase's time, every HTTP request and its wait, CPU and
> memory use, and function run times. See **DEBUG LOG** in
> [**plexdo-conventions**(7)](plexdo-conventions).

**--dry-run**

> Shuffle and preview, check *DEST* as usual, and stop without creating
> or replacing anything. Under **-u** or **-a**, each user's line says
> what would have happened. **--m3u** still writes its file.

**-V**, **--version**; **-h**, **--help**

> Print the version, or this command's help, and exit.

# OPTION INTERACTIONS

> ·
>
> **-u** and **-a** are mutually exclusive; giving both is an error.

> ·
>
> *USER* always names where *SOURCE* is read from; **-u** and **-a**
> only change where *DEST* is created.

> ·
>
> Without **-o**, a playlist already titled *DEST* is refused. On
> *USER*'s account, the default, that is an error, reported before the
> preview, and nothing is created or removed. Under **-u** or **-a** it
> makes that user **skipped**, and the others carry on.

> ·
>
> **-o** replaces the existing playlist, which may be *SOURCE* itself:
> the items are read before anything is removed, so shuffling a playlist
> in place works.

> ·
>
> **--prefix** only changes the paths written by **--m3u**; without
> **--m3u** it has no effect.

> ·
>
> **--m3u** is written once, whichever users the playlist is created
> for, and is written under **--dry-run** too.

# EXIT STATUS

**0** on success. Under **-u** or **-a**, **0** even when some users
were skipped or failed; their lines say so. **1** when *USER* or
*SOURCE* is not found, when *SOURCE* is empty, when *USER* has nothing
shared and cannot be acted on, or when *DEST* is taken without **-o** on
*USER*'s account. **2** when **-u** and **-a** are both given. See
[**plexdo-conventions**(7)](plexdo-conventions).

# EXAMPLES

Shuffle a playlist into a new one:

    plexdo build-randomize 0 "Movie Night" "Movie Night (shuffled)"

Reshuffle the same destination each week, replacing last week's order:

    plexdo build-randomize 0 "Movie Night" "Movie Night (shuffled)" -o

Shuffle a playlist in place:

    plexdo build-randomize 0 Mix Mix -o

Shuffle the admin account's playlist and give the result to Alice:

    plexdo build-randomize 0 "Movie Night" "Shuffled for you" -u Alice

Give every user the same shuffled order of a family playlist:

    plexdo build-randomize 0 Family "Family (shuffled)" -a -o

# SEE ALSO

[**plexdo-build-concatenated**(1)](plexdo-build-concatenated), [**plexdo-copy-playlist-to-user**(1)](plexdo-copy-playlist-to-user),
[**plexdo-list-playlists**(1)](plexdo-list-playlists), [**plexdo-conventions**(7)](plexdo-conventions), **plexdo**(1)
