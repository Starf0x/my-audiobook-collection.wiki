# Settings reference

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

## Set on the container, not here

| Variable | What it does |
| --- | --- |
| `GOOGLE_API_KEY` | the Google Books key, used by every lookup. It lives on the container and nowhere else — there is no field for it here, so there is no second copy to drift out of step, and it survives an emptied appdata folder |
| `ADMIN_PASSWORD` | the password that guards every change; changing it means changing it here and restarting |
| `PORT` | the port inside the container, 8523 by default |
| `DATA_DIR` | where the database and covers live, `/data` by default |

### Getting a Google Books key

Google Cloud Console → *APIs & Services* → enable **Books API** → *Credentials* →
*Create credentials* → *API key*. Put it in the container's `GOOGLE_API_KEY`
(the Unraid template has a masked field for it) and restart the container.

The Books API is free for this kind of use, and the app asks for at most five
results per lookup.
