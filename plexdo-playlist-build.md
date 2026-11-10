<!-- Generated from man/plexdo-playlist-build.1.scd by tools/wiki-pages.sh. Edits made on the wiki
     are overwritten: change the source in the repository. -->

# NAME

plexdo-playlist-build - build a playlist from shows, films, or a
playlist, or add items to one

# SYNOPSIS

**plexdo playlist-build** (**-I** \| **-C**) *NAME* *ratingKey*...
\[**-o**\] \[**--m3u** *PATH* \[**-p** *PREFIX*\]\] \[**-u** *USER* \|
**-a**\] \[*GLOBAL OPTIONS*\]

**plexdo playlist-build** **-R** *USER* *SOURCE* *DEST* \[**-o**\]
\[**--m3u** *PATH* \[**-p** *PREFIX*\]\] \[**-u** *USER* \| **-a**\]
\[*GLOBAL OPTIONS*\]

**plexdo playlist-build** **-A** *USER* *PLAYLIST* *ratingKey*...
\[*GLOBAL OPTIONS*\]

# DESCRIPTION

Builds a new playlist, or adds to an existing one. Exactly one of
**-I**, **-C**, **-R**, and **-A** says which, and with it what the
arguments are: see **MODES**.

**-I**, **-C**, and **-R** build the whole list before anything is
created, show it as a numbered preview, and create the playlist in a
single request. Nothing is created when the list would be empty. By
default the playlist goes to the account its items came from: the admin
account for **-I** and **-C**, and *USER*'s own account for **-R**.
**-u** creates it for another user instead, and **-a** for every user.
See **USERS** below.

**-A** changes a playlist where it is, so it creates nothing and takes
none of **-o**, **-u**, **-a**, **--m3u**, and **-p**.

# MODES

**-I**, **--interleaved**

> Take turns between several shows: the first episode of each show in
> the order given, then the second of each, and so on. A show that runs
> out of episodes drops out and the others carry on, so every episode of
> every show appears once. Specials, season 0, are left out.

**-C**, **--chronological**

> Every episode of the shows given, together with any films given, in
> the order they first aired or were released. It suits a franchise
> whose shows and films were made to be watched interleaved, in order of
> release. Specials, season 0, are left out. Items sharing a date keep
> the order they were given in. See **MISSING AIR DATES**.

**-R**, **--randomize**

> Shuffle one of *USER*'s playlists into a new playlist titled *DEST*,
> leaving *SOURCE* as it was. The shuffle draws on the operating
> system's secure random source rather than a predictable generator, so
> every order is equally likely, and running the command again gives a
> different order.

**-A**, **--append**

> Add one or more items to the end of one of *USER*'s playlists, in the
> order given. Every *ratingKey* is looked up first, as *USER* sees the
> server, and the items are added only when all of them are found: one
> unknown key means nothing is added at all. The items are listed before
> they are added. An item already in the playlist is added again rather
> than skipped, since Plex allows a playlist to hold the same item more
> than once. A smart playlist is refused, and nothing is looked up: its
> contents come from its filter.

# ARGUMENTS

*NAME* (**-I**, **-C**)

> The title of the new playlist. Quote it when it contains spaces.

*ratingKey*... (**-I**, **-C**, **-A**)

> One or more items, by ratingKey, as [**plexdo-library-list**(1)](plexdo-library-list),
> [**plexdo-show-list**(1)](plexdo-show-list), or [**plexdo-search**(1)](plexdo-search) report them. With
> **-I** each must be a show, in the order their turns should come; with
> **-C** a show or a film; with **-A** anything *USER* can see. Anything
> that is not a whole number is an error.

*USER* (**-R**, **-A**)

> Whose playlist *SOURCE* or *PLAYLIST* is, by numeric user ID or title;
> **0** is the admin account. See [**plexdo-conventions**(7)](plexdo-conventions).

*SOURCE* (**-R**)

> The playlist to shuffle, by title or ratingKey. A value made only of
> digits is always taken as a ratingKey.

*DEST* (**-R**)

> The title of the new playlist. It may not be *SOURCE*'s own title
> without **-o**, and with **-o** the source is replaced by its own
> shuffle.

*PLAYLIST* (**-A**)

> The playlist to add to, by title or ratingKey. A value made only of
> digits is always taken as a ratingKey.

The arguments may come before or after the options, but not either side
of one: the arguments after *NAME* or *USER* must follow one another.

# OPTIONS

These apply to **-I**, **-C**, and **-R**, and are refused with **-A**.

**-o**, **--overwrite**

> Replace an existing playlist of the same title. Without it, a taken
> name is refused: see **OPTION INTERACTIONS**.

**-u**, **--user** *USER*

> Create the playlist for this user rather than the default account, by
> numeric user ID or title; **0** is the admin account itself.

**-a**, **--all-users**

> Create the playlist for every user on the server, the admin account
> included.

**--m3u** *PATH*

> Also write the items to an M3U file at *PATH*, replacing any file
> already there. A leading **~** is expanded. Each entry carries the
> item's length in seconds (**-1** when unknown), its title, and the
> path of its file.

**-p**, **--prefix** *PREFIX*

> Rewrite the paths written by **--m3u** so the server's library root is
> replaced by *PREFIX*. See **REWRITING EXPORTED PATHS** in
> [**plexdo-conventions**(7)](plexdo-conventions).

# MISSING AIR DATES

Under **-C**, an episode with no air date in Plex is given an estimate,
worked out from its neighbours in the same season. Up to six known dates
on either side of it, by episode number, are gathered; at least three
are needed, giving at least two intervals between them. The median
interval is added to the latest date before the episode, subtracted from
the earliest date after it, and the two results averaged when both
exist. **--verbose** reports each estimate.

When an estimate is impossible, the command asks for the date on the
terminal, as **YYYY-MM-DD**, offering the last date it used as an
example, and asks again until a valid date is given. A film with no
release date is asked for in the same way, since a film has no
neighbours to estimate from. An episode is named in the question by
show, season, and episode, as in **The Wire S01E04 - Old Cases**, with
**??** for a number Plex lacks; a film by its title and year.

Run the command interactively when dates may be missing, or set them in
Plex first. Without a terminal to ask on, as from a script whose input
has run out, the command stops with an error naming the item that needs
a date.

# USERS

With **-u** or **-a**, the item list is printed once, followed by one
line per user as each completes:

    Mixed Run (42 items)
    (the numbered item list)

      created  admin  (Mixed Run)
      created  Alice  (Mixed Run)
      skipped  Bob  ('Mixed Run' already exists (ratingKey 4120); --overwrite
               would replace it)
      skipped  Cara  (access denied (401) - no libraries are shared with 'Cara')
      failed   Dan  (500 Internal Server Error)

Each line is a single line; the third is wrapped above only to fit this
page. Nothing that goes wrong for one user stops the others: a title
already taken and a user the server will not act for are both
**skipped**, and anything else is **failed**. A user must be able to see
the items' library for the playlist to be created for them.

# GLOBAL OPTIONS

**-f**, **--format** *FORMAT*; **--json**

> Choose the format of the preview, or under **-A** of the list of items
> to be added: **index**, **ratingKey**, and **title** for each. With
> **-u** or **-a**, a machine-readable format carries one record per
> user instead of the preview: **user**, **id**, **status**,
> **playlist**, and **detail**.

**-W**, **--wide**

> Never truncate the preview table; titles are what would shrink.

**--throttle** *SECONDS*

> Paces **-a** when there are more than 50 users. **0** turns pacing
> off. Otherwise no effect.

**-v**, **--verbose**; **--debug**

> **--verbose** reports each show's episode count under **-I**, each
> estimated date under **-C**, the playlist's size, its creation or
> replacement, under **-a** how many users were served, and under **-A**
> how many items are being added and when they have been.

**--debug-log** *PATH*

> Appends what **--debug** reports to *PATH* instead, with the run
> profiled: each phase's time, every HTTP request and its wait, CPU and
> memory use, and function run times. See **DEBUG LOG** in
> [**plexdo-conventions**(7)](plexdo-conventions).

**--dry-run**

> Build and preview the list, check the title as usual, and stop without
> creating, replacing, or adding anything. Under **-u** or **-a**, each
> user's line says what would have happened. **--m3u** still writes its
> file.

**-V**, **--version**; **-h**, **--help**

> Print the version, or this command's help, and exit.

# OPTION INTERACTIONS

> ·
>
> **-I**, **-C**, **-R**, and **-A** are mutually exclusive, and one is
> required.

> ·
>
> **-A** refuses **-o**, **-u**, **-a**, **--m3u**, and **-p**: it adds
> to a playlist where it is. **-A** is **--append**; **-a** is
> **--all-users**.

> ·
>
> **-u** and **-a** are mutually exclusive; giving both is an error.

> ·
>
> Without **-o**, a playlist already titled *NAME* or *DEST* is refused.
> For the account it would go to by default, that is an error, reported
> before the preview, and nothing is created or removed. Under **-u** or
> **-a** it makes that user **skipped**, and the others carry on.

> ·
>
> **-o** replaces the existing playlist; under **-u** or **-a**, on
> every user who has one, reported as **replaced**.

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
were skipped or failed; their lines say so.

**1** when a ratingKey is not found, or is not a show (**-I**) or a show
or film (**-C**); when *USER*, *SOURCE*, or *PLAYLIST* is not found, or
*USER* has nothing shared and cannot be acted on; when the list would be
empty; when a date has to be asked for and there is no input to answer
with; or when the new title is taken without **-o** on the default
account. Under **-A**, one ratingKey not found means nothing is added,
and a smart playlist is refused.

**2** for a usage error: no mode or more than one, the wrong number of
arguments for the mode, a ratingKey that is not a whole number, **-u**
with **-a**, or **-A** with an option it refuses. See
[**plexdo-conventions**(7)](plexdo-conventions).

# EXAMPLES

Alternate two shows, an episode of each in turn:

    plexdo playlist-build -I "Mixed Run" 4102 5310

Preview the result without creating anything:

    plexdo playlist-build -I "Mixed Run" 4102 5310 --dry-run

Two shows and a film in the order they came out, replacing the old
playlist:

    plexdo playlist-build -C "In Release Order" 4102 5310 6021 -o

Build it for one user, named by title, and keep an M3U of it:

    plexdo playlist-build -I "Mixed Run" 4102 5310 -u Alice --m3u mixed.m3u

Build it for everyone, replacing any older copy, and keep the per-user
results as JSON:

    plexdo playlist-build -I "Mixed Run" 4102 5310 -a -o --json > results.json

Shuffle a playlist into a new one, then reshuffle it in place:

    plexdo playlist-build -R 0 "Movie Night" "Movie Night (shuffled)"
    plexdo playlist-build -R 0 Mix Mix -o

Shuffle the admin account's playlist and give the result to Alice:

    plexdo playlist-build -R 0 "Movie Night" "Shuffled for you" -u Alice

Add three episodes to a playlist:

    plexdo playlist-build -A 0 Mix 4180 4181 4182

Add every episode of a show, specials excepted, to another user's
playlist:

    plexdo playlist-build -A Alice "The Wire" \
        $(plexdo show-list 4102 --json | jq -r '.[].ratingKey')

# SEE ALSO

[**plexdo-merge-build**(1)](plexdo-merge-build), [**plexdo-playlist-copy**(1)](plexdo-playlist-copy),
[**plexdo-playlist-list**(1)](plexdo-playlist-list), [**plexdo-playlist-clean**(1)](plexdo-playlist-clean),
[**plexdo-show-list**(1)](plexdo-show-list), [**plexdo-conventions**(7)](plexdo-conventions), **plexdo**(1)
