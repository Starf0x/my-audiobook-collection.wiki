# Music Assistant

Music Assistant can read this collection and play it: your books with their
series, their chapters and their covers, and where you got to in each — which
syncs both ways, so a book you carried on with through Music Assistant is at the
right minute when you open this app, and the other way round.

## Setting it up

**1 · Give the container a password.** Put one of your choosing in the
`MA_TOKEN` variable — on Unraid it is *Music Assistant token* in the template,
and you may have to press **Show more settings** to see it. Anything will do as
long as it is not guessable; it is the only thing standing between your network
and the collection. Leave it empty and none of this exists at all.

**2 · Add it in Music Assistant.** Settings → Music Providers → **Add** →
**Audiobookshelf**, and fill in:

| Field | What to put |
| --- | --- |
| Server URL | the address of this app, e.g. `http://192.168.1.10:8523` — the same one you open in a browser |
| Username | your listener name here, spelled exactly as it is in the app |
| Password | the `MA_TOKEN` you set |

**3 · Save.** Music Assistant reads the library, and your books appear under
Audiobooks, with series as collections you can collapse.

The **username** is the part people get wrong. It is not an account — this app
has none — it is which listener the places belong to. Use the name you use in the
app, or the place Music Assistant keeps will be somebody else's. A name it has
not seen before simply becomes a new listener, exactly as typing one into the
page would.

## Why it says Audiobookshelf

Because that is the door Music Assistant leaves open. It has no supported way to
load a provider written by anybody else: its maintainers were asked for one and
said no, and the single community workaround patches Music Assistant while it is
running, which is not something to put under your house. What it does ship is a
provider for **Audiobookshelf** — a self-hosted audiobook server, the same shape
of thing this app is. So this app answers as one, and Music Assistant needs no
changes, no extra packages and no development version.

You do **not** need Audiobookshelf installed. Nothing of it is involved; this app
simply answers the questions Music Assistant knows how to ask.

## What to expect, and what not

Working: the whole collection, series as collapsible collections, authors and
narrators, chapters, covers, playing, and the listening position in both
directions.

Not there:

* **Podcasts** — this app has no such thing.
* **Instant updates.** A book you add, rename or retag here reaches Music
  Assistant on its next sync, not the moment you do it. The live channel between
  the two is open — Music Assistant refuses to start without one — but this app
  sends nothing down it yet.
* **Playlists and collections of Audiobookshelf's own kind.** Music Assistant
  asks and is told there are none, which is the truth: this app groups by folder
  and by series.

And one thing worth knowing rather than discovering: this is an **imitation** of
another product's interface. If an update to Music Assistant — or a change in
what it expects an Audiobookshelf server to say — stops the connection working,
that is the first place to look, not your network.

## If it will not connect

* **Check the address from the machine Music Assistant runs on**, not from your
  desk. It has to be able to reach this app itself.
* **Check `MA_TOKEN` is actually set** on the container and that you saved the
  template. With it empty, every address Music Assistant tries answers *not
  found*, which reads in its log as a server that is not there.
* **Check the username** against the names in this app.
* If Music Assistant reports something it could not read, that is the useful
  line: this app answers what Music Assistant's own client parses, and a field it
  dislikes is a bug here worth reporting with that line quoted.
