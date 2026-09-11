# Settings reference

The **Settings** button in the header is a pulldown over the two kinds of settings:

![The Settings pulldown](images/settings-menu.png)

* **Library and maintenance** opens the dialog this page describes.
* **Home Assistant** opens a page of its own — see [[Home Assistant]].

Everything in one dialog, on the admin page.

![Settings](images/settings.png)

## Library folders

The folders that are scanned, as many as you like. **Browse…** walks the disk
from inside the container, **Use as library** takes the folder you are standing
in, and the **×** removes an entry (files are never touched).

**Is a Genre** behind an entry says the folder *is* one genre rather than a
folder holding genre folders. [[Setting up your library]] explains when you want
which.

Saving a changed list starts a scan by itself.

## Admin password

Not set here: the password is `ADMIN_PASSWORD` on the container, and the Unraid
template has a masked field for it. This section says so, and the line underneath
says where you stand — a password is set, or none is and anyone who opens the app
can change everything. See [[Sharing with others]].

## Genres

The genre folders it knows, with their paths, and a row to create one: the folder
it goes in first, then the name. Creating a genre makes the folder, and adds it
as a library folder when your libraries are single genre folders.
[[Setting up your library]] has the details.

## Import folder

Where new audiobooks arrive. **Browse…** picks it, and *Use as import folder* in
the browser sets it. Leave it empty if you never import; the **Import** entry in
the left column then simply says there is nothing set.

## Books against the disk

**Check every book against the disk** opens every file of every book. That is
the only way to find what a scan cannot see: a folder that has gone, a folder
with no audio left in it, a truncated download, a zero-byte file, a share that
answers but will not read.

It asks before it starts, because on a large collection it takes minutes rather
than seconds, and the bar at the bottom follows it book by book. You can keep
listening while it runs; nothing else that changes the collection can start until
it is done.

What it finds goes to **Broken on disk** in the left column — see
[[Moving and deleting]].

## Cover files

Cover images are stored in `/data/covers` under the name of the image itself, so
a book that gets new artwork leaves its old file behind with nothing pointing at
it. **Tidy up unused covers** goes through the folder and moves every cover file
no book refers to into `covers/duplicates`, overwriting a file of the same name
already there. It reports how many it moved and how many are still in use.

A cover that comes from the book's own folder (`cover.jpg` next to the audio) is
never involved: that file was never copied into `/data`.

Once `covers/duplicates` holds more than **1000** files, it is worth a decision,
so the button asks:

* **OK** deletes those files.
* **Cancel** keeps them, zipped into one `covers-<timestamp>.zip` beside them,
  and removes the loose files. An archive made earlier is left alone.

Nothing here touches a cover a book is using, and nothing touches your
audiobooks.

## Tags in the MP3 files

**Write tags into all MP3s** writes the metadata My Audiobook Collection holds
into every MP3 of every book. What it writes is in [[Metadata and tags]] —
including the fact that it merges rather than overwrites, and never writes an
empty frame.

It runs on the server, so you can close the page while it works, and it can be
stopped and carried on: the line above the button says where it stands, and
**Stop** appears next to it while it runs.

## Home Assistant

**Settings ▾ → Home Assistant** leads to a page of its own, where the address of
your Home Assistant and one long-lived access token from it are all the setting up
there is: the app then writes its own sensors into Home Assistant and plays books on
its media players. Nothing has to be configured on the Home Assistant side.
See [[Home Assistant]].

## What Google says about series

Asks Google about the first books that have no series yet — 15, 30 or 40 of them —
and reports what came back: the series it names, which of the places it came from
(the title, the subtitle, Google's own series data, another edition, another
record), the raw fields Google sent, and how many requests each book took. Use it
when a book you know is in a series gets none offered. It spends one to three
requests of your daily Google quota per book.

## Folder permissions

**Check folder permissions** reports, from inside the container, who the app writes
as and what each folder actually lets it do — the data folder, every library, the
import folder and one book folder, with the owner, the mode, and whether a file can
really be created there. It writes a test file and removes it again rather than
reading the mode and guessing. If it says the owner is `0:0`, the app is running as
root and every folder it makes will be one you cannot write in yourself; see
[[Troubleshooting]].

## Conversion tools

Converting `.m4b` or `.ogg` books to MP3 needs **ffmpeg** and **ffprobe**, and they
are not in the container: the image stays small and nothing is downloaded on its
own. Upload them here — pick the file, say which of the two it is, press *Upload* —
and they are kept beside the database in `/data/bin`, so they survive an update of
the container.

Use **static Linux builds** for the architecture your server runs on (`x86_64` on
most Unraid machines). Each one says its version back under its name once it is
there, which is also the proof that it runs. If it says instead that it will not
run here, it is almost always a build for another architecture — or an appdata
share mounted `noexec`.

Until both are uploaded, converting is switched off and says where to look.
See [[Metadata and tags]] for what converting does.

## Set on the container, not here

| Variable | What it does |
| --- | --- |
| `GOOGLE_API_KEY` | the Google Books key, used by every lookup. It lives on the container and nowhere else — there is no field for it here, so there is no second copy to drift out of step, and it survives an emptied appdata folder |
| `ADMIN_PASSWORD` | the password that guards every change; changing it means changing it here and restarting |
| `PORT` | the port inside the container, 8523 by default |
| `DATA_DIR` | where the database and covers live, `/data` by default |
| `PUID` / `PGID` | the user the app writes as — 99 and 100 on Unraid. Without them it writes as root, and the folders it creates are ones you cannot write in |
| `UMASK` | the mode of what it creates; `000` is what an Unraid share normally is |
| `GOOGLE_COUNTRY` | which country's Google catalogue answers, `US` by default. Series data belongs to a country's catalogue |
| `HA_TOKEN` | only for the polling addresses under `/api/ha`: set it and they ask for it. The Home Assistant page needs no container setting |
| `BASE_URL` | the address other machines reach the app on, behind a reverse proxy. The URLs handed to Home Assistant and to media players are built from it |

### Getting a Google Books key

Google Cloud Console → *APIs & Services* → enable **Books API** → *Credentials* →
*Create credentials* → *API key*. Put it in the container's `GOOGLE_API_KEY`
(the Unraid template has a masked field for it) and restart the container.

The Books API is free for this kind of use, and the app asks for at most five
results per lookup.
