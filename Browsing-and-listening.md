# Browsing and listening

My Audiobook Collection opens on shelves: what you were in the middle of, and
what turned up last.

![The landing shelves](images/home.png)

Clicking a cover under **Continue listening** picks the book up where you left
it. Clicking one under **Recently added** opens its author, so you can see the
book in its place before starting it. **Home** in the Books column heading
brings the shelves back.

## Three columns

Genres on the left, that genre's authors next to it, that author's books on the
right, with everything the app knows about each one.

![Genre, author and books](images/browsing.png)

A card carries the cover, the title, the author, the series it belongs to, and:

* a **♪ note** in front of the title — grey for not started, red for part-way
  through, green for finished
* badges for the year, the narrator and the playing time
* a green badge listing which tags the **files themselves** carry, so metadata
  that only exists in the database is visible as such — see
  [[Metadata and tags]]
* a **Listened** tick under the cover
* the buttons: **▶ Play**, and (on the admin page) *Find metadata*,
  *Write into MP3s*, *Edit metadata*, *Move…* and *Delete…*

Books of a series are grouped under a `SERIES ·` heading and sort by title;
books without one come first.

## Series

A series appears under its genre in the left column, with the number of books in
it. Clicking it opens the whole series as one list, in reading order:

![A series under its genre](images/series.png)

A series comes from any of three places, and all of them look the same here:

* a **series folder**, e.g. `Fantasy / Brandon Sanderson / Mistborn / The Final Empire`
* **sibling folder names**, when two or more folders under one author differ only
  by a volume number: `The Dark Tower I`, `The Dark Tower II`, `The Dark Tower III`
  make the series *The Dark Tower*, in that order. Roman numerals, plain numbers
  and `Book 2` spellings all count; a volume that has no siblings does not, since
  a title may simply end in a numeral, and a disc folder is never a volume.
* the **files themselves**, for books filed straight under their author — the
  movement name (`MVNM`), the grouping frame (`TIT1`) or a `SERIES` text frame,
  which is where audiobook taggers put it. The movement index, where the files
  carry one, decides the order. A tag that names the *volume* instead of the
  series — `The Dark Tower V` — is read as book 5 of *The Dark Tower*, so it joins
  the other volumes rather than making a series of one.

A series only shows up after a **scan**, since that is when the folders and the
files are read. Books that were already in the library pick theirs up from a
rescan, without their folders having to change.

**A series published in parts** — `The Great Cycle / First Movement / The
Opening` — lists its parts under it, indented, inside the genre's own fold. The
part is the series: it is what the books are numbered against and what the gap
line below counts. Pressing a part shows that part on its own; pressing the
series above it shows the whole thing at once, each part under its own heading.
[How your folders are read](How-your-folders-are-read) says which folders are
taken for parts, and which are reported as being a level too deep instead.

Genres fold their series away. The **arrow** beside a genre opens and closes it,
and nothing else does: clicking the name selects the genre and leaves the list as
it was. Which genres were open is remembered, so the column comes back the way
you left it, and a genre with no series has no arrow.

Each card names the series next to the cover on a line of its own, with the book
number when the collection gives one, and so does every tile on the shelves. The
author view still heads each series it runs into.

Only a series *folder* decides where files live: the other two are read and
shown, never written to disk. See [[How your folders are read]].

### Which volumes you are missing

Under the name of a series — where the `SERIES ·` heading is, on both pages —
is a line saying what the collection has of it:

> **Missing: book 3.**

in red where a volume number has no book on it, or, quietly, *Book 1 to 5 are all
here* where nothing between them is absent. You see it in two places, and they
are the same line:

* **opening a series** from the left column, above the first card;
* **browsing an author**, above each series their books run into — so an author
  whose shelves hold four series tells you about all four in one screen.

It reads the **volume numbers**, which is what decides how far it can be trusted:

* **It never says a series is finished.** A shelf holding books 1 to 5 says
  exactly that. Whether a book 6 was ever written is not something a library of
  your own files can know, and the Google Books API will not answer it either: it
  says whether a *series* is complete, never which volumes belong to it. So the
  line states the run it can see and stops there. Nothing is asked of Google for
  this — no requests, no key, no waiting.
* **Books with no number are counted, and said.** *Missing: book 2. 1 book(s)
  here carry no volume number, so what is missing may be among them.* The
  unnumbered book may well be the gap itself, so the line says so rather than
  accusing you of a hole you have already filled. Give it its number in *Edit
  metadata* — the **Series no.** field — and the line settles.
* **A series nobody has numbered says so** — *No volume numbers here, so nothing
  can be said about what is missing* — instead of a blank you would have to
  interpret. A lookup that finds the series usually brings the number with it;
  see [[Metadata and tags]].
* **It counts the whole series, not what is on screen.** Browsing by author shows
  one author's share of a series they share with another writer. The volume the
  other one wrote still counts as one you have, so a shared series reads as whole
  from either page.

A book's number comes from its **tags**, from a **volume in its folder name**
(`The Dark Tower III`), from a **lookup** you accepted, or from the **Series no.**
field you typed it into. A series *folder* on its own gives no numbers — it says
which books belong together, not in which order — so a folder series whose files
carry no volume tags is exactly the case that gets the "no volume numbers" line
until you fill some in.

### All of them at once

Coming across a hole is one thing; asking for the list is another. On the admin
page, **Series to complete** in the left column under *Maintenance* presses
through every series in the collection and shows the ones with a gap. The
**authors** column beside it holds whoever is short of something, with a count
each, so you can take one writer at a time.

Each series gets a **heading** — *Series · Wide Gap*, the sentence saying which
volumes are gone, and two buttons — and under it **one card for every missing
volume, one under the other**, drawn like any other book:

* **⧉ copy** on the heading puts "author - series" on the clipboard to search
  with; the one on a card puts "author - series 3".
* **Open in library** goes to that series, with its genre unfolded in the left
  column, so you land where the missing book would go.

A card of this kind has no title on it, because nothing in your files knows what
book 3 of a series is called — it reads **Book 3** and says why it is there:
*your own books in this series run up to book 4, with nothing on 3.* Where some
of your books in that series carry no volume number, the card says so too: what
is missing may be one of them. They are dashed, dimmed and have no Play button,
so a shelf of them never reads as part of your collection.

It is the same counting as the line under a series head, so the same limits hold:
nothing is asked of Google, it costs no quota and needs no key, and it can only
speak about volumes *below* the highest one you own.

At the end, the series that carry **no volume numbers at all** are named on a
line of their own. They are not "complete" — they are the ones no verdict could be
given about, and leaving them out would make an empty list read as good news when
it might only mean nobody has numbered anything.

### Does a volume exist that you do not have?

Your own numbers cannot say. **Series to complete**, in the left column under
*Maintenance*, asks **Wikidata**, which records the volumes of a series and their
order. No key, no quota, and nothing is sent but the series name.

It is browsed the way the library is, in the same three columns. The **authors**
column fills with whoever is short of something, with a count each, and clicking
a name narrows the pane to their series. While the check runs that column grows
with it — an author Wikidata has just found appears without you doing anything,
and the name you were reading stays selected. A volume you do not have is drawn
as **the card it would be** —
cover, title, author, *Series · name · book 3* — because what you want from this
list is the thing to go and find. Those cards are dashed and dimmed and have no
Play button, so a shelf of them never reads as part of your collection. Every
card and every series heading carries a **⧉ copy** button, which puts
"author - title" (or "author - series") on the clipboard, ready to paste into a
search or a shop.

Under the copy button sits **Wikipedia ↗**, which opens in a new tab. It goes to
the book's own page where there is one, and to Wikipedia's search for that name
where there is not, so the button never lands you on nothing. A card that is only
a number — *Book 3*, from your own numbering — has no title to look up, so it
asks about the **series**: that is the page which lists the volumes, which is
what you wanted to know anyway. Cards that Wikidata found also keep **On
Wikidata**, where you can see the entry it chose and judge it yourself.

It walks every series slowly, one at a time, because that is somebody's free
service; on a large collection it runs for minutes, on the server, and you may
close the page while it does. **What it found is kept**: restarting or updating
the container does not lose it, and the line above the button says when it was
last asked. The pane keeps the two kinds of answer apart, and
they are not equally certain:

* **Missing between the books you have** — counted from your own numbers. Exact.
* **Volumes Wikidata knows and you do not have** — asked of the world.

It tells you three things rather than hiding them. **Which entry it took**, with
a link: a name is not an identifier, and *The Dark Tower* is also an album, a
film and a video game, so it picks the one whose volumes look like the books you
already have. **When it could not tell** — a series it cannot place is listed
with the reason, never quietly counted as complete. And **when it matched by
title**, which it does where your books in that series carry no numbers.

Their numbering is not always yours: Wikidata has *The Wind Through the Keyhole*
as book 8 of The Dark Tower, where it reads fourth-and-a-half. What it finds is
worth looking at, not a verdict.

## Searching

The box beside the name at the top of the page is on both pages, and it looks in
everything a book is filed or described by — title, author, genre, series,
narrator and description:

![Searching for an author](images/search.png)

Every word you type has to appear somewhere in the same book, which is what makes
short searches work: `sanderson mist` finds the Mistborn books without you having
to say which field holds what, `kramer` finds everything that narrator read, and
a few words you half-remember from a description will usually find the book.

Books whose **title** matches come first, then the ones found by **author**. The
heading says what was searched for and how many books matched.

To leave a search, empty the box or press Escape — whatever was on screen before
comes back. Clicking a genre, an author or a series also lets go of it.

## Carrying on from the shelf

Every book on **Continue listening** has its own button under the track it is on,
and since these are the books you are in the middle of it reads **▶ Resume** — so
the last thing you were listening to is one press away from the page you land on:

![The Continue listening shelf, one book playing](images/shelf.png)

The player across the bottom is the app's own, not the browser's: **▶/⏸**, the time,
a yellow line showing how far into the track you are — drag it to move — the length,
mute, the volume, **⤓** and the track list.

**⤓ downloads the whole book**: every file it is made of, in one archive named after
the book. Not the single track that happens to be playing, which is what a browser's
own download button would have given you. The archive is not compressed — an MP3
already is — so the browser knows the size up front and can show how far along the
download is.

The button of the book that is playing reads **⏸ Pause**, and pressing it again
**▶ Resume**. Pressing another book's takes the pause with it.

**The cover is a play button too.** Click the picture of a book to start it, click
it again to pause, and the picture says which of those a click will do — **⏸**
while it is playing, **▶** otherwise. That works on a book card, on a shelf tile,
and on the cover in the player at the bottom of the window.

## The right button on a cover

Right-click any cover — on a card, on a shelf tile, or the one in the player — and
a menu opens on it. On a phone, where there is no right button, hold the cover for
half a second:

![The menu a cover opens](images/cover-menu.png)

| Item | What it does |
| --- | --- |
| ↺ **Start again from the beginning** | throws away the place kept in the book and plays it from the first track. Like unticking *Listened*, the old place is gone |
| ☑ **Mark as listened** | the same tick as the one under the cover, from wherever you are — including the player, where no card is in front of you. For a book already ticked it reads *Mark as not listened* |
| ⤓ **Download the whole book** | the same archive as the **⤓** in the player |
| ✎ **Edit metadata…** | the edit dialog on that book, without going by way of *Needs tags*. Admin page only |
| 🔍 **Look up metadata…** | the Google Books lookup for that book. Admin page only |

A click anywhere else, Escape, or scrolling closes it.

Reloading the page does not change what these say: a place kept is a place to
carry on from, whether or not anything is loaded in the player. On a book card in
the library the same button reads **▶ Play** only for a book you have never
started.

## On a phone

The same app, one column at a time:

![The app on a phone, mid-book](images/phone.png)

It opens on the shelves. The heading of each column carries the way back — *‹
Genres*, *‹ Authors* — and the genre column has a *Books ›* step forward, so
nothing is more than a tap away:

![The genre column on a phone](images/phone-genres.png)

Everything else follows the screen: the search sits across the width under the
title, a card puts its buttons in a grid under the cover, dialogs become
full-screen sheets, and the player keeps the cover, the title and the track on one
line with the audio controls across the bottom. A tablet, and a phone on its side,
still show all three columns.

## Who is listening

Everything personal — where you are in each book, and which books you have
finished — is kept per name. The first time a browser opens the app it asks for
one, and you **type** it:

![Who is listening](images/who-is-listening.png)

A browser is only ever offered the names it has used itself. Nobody who opens the
address is shown a list of everyone in the house, and nobody can take over your
place in a book with one click. Once you have typed your name that browser
remembers it, offers it back on the next visit, and shows it in the dropdown in
the header — where the shelves, the notes and the counts follow immediately.

On a browser two people share, both names appear in the dropdown once both have
typed theirs. On a new phone or a different browser, type the same name you use
elsewhere and you pick up exactly where you were: the positions belong to the
name, not to the device.

## The player

![Playing a book](images/player.png)

Press **▶ Play** and the player appears at the bottom: cover, title, which track
of how many, ordinary audio controls and a track list you can jump around in.

That same button on the card is now **⏸ Pause**, ringed, because it is the one
that stops the book it started. Press it again and it reads **▶ Resume**. Every
other card still says *Play*; pressing one of those moves the pause to that book.

* The position is saved every ten seconds while playing, on pause, and when the
  page closes.
* When a track ends the next one starts by itself.
* Coming back to a book — from the shelves, the card, or another device
  altogether — resumes at the saved second of the saved track.

### And it goes away again

The bar is there while you are listening and not otherwise, so a page you have
only just opened has none at all.

* **A book that runs out takes the bar with it.** The last track ends, the book
  ticks itself as *Listened*, and there is nothing left to carry on with. Its
  card then offers **▶ Play again** — not *Resume*, which would mean the last few
  seconds of a book you have finished.
* **✕ at the end of the bar puts it away** whenever you want the bottom of the
  screen back. Your place is written down first: the book stays on *Continue
  listening* and picks up where you left it, exactly as if you had simply walked
  away. It stays away when you move between the app's pages, too.
* **Pausing does not hide it.** A book stopped for a moment is still the book you
  are listening to, and the bar is the way back into it. Press **▶** to carry on,
  or **✕** if you are done with it for now.

### It keeps playing when you change page

The listening page, the admin page and the Home Assistant page are three separate
pages, and moving between them used to stop the book. It does not any more: the
player follows you, with the same book at the same second, still playing. That is
why the Home Assistant page has a player at the foot of it too.

A book you **paused** stays paused. It comes back loaded, at the place you left
it, waiting for ▶ — changing page is not a reason to start a book.

One part of this is the browser's to decide rather than the app's: a page may only
start making a sound when a **click** brought you to it. Every way the app moves
between its own pages is a click, so it works. Arrive another way — by typing the
address, or refreshing — and the browser may refuse; then the player is there with
the book loaded and a line asking you to press ▶, rather than silently doing
nothing.

Nothing is downloaded to the browser in advance: the file is streamed with range
requests, so skipping ahead in a two-hour file starts playing at once.

## Marking a book listened, and unmarking it

The **Listened** tick under the cover sets the green note and moves the book from
*not listened* to *listened* in the status line. It is per person, like the
position.

Unticking it clears the place kept in that book. The tick means "I have listened
to this", so taking it off means the opposite: the note goes back to grey, the
book leaves *Continue listening*, and next time it starts from the beginning.
Nothing else about the book changes — but the place itself is gone, so unticking is
not the way to undo a mis-click on a book you were half way through.

## The status line

Along the bottom: how many audiobooks, how many files, how many the current
person has listened to, and how many they have not.
