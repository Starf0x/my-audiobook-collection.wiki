# Moving and deleting

Both of these change your disk, and both are on the admin page only.

## Moving a book

Because genre, author and series are folders, moving a book means moving its
folder. There are three ways in, and all of them keep the book's database row —
so the listened marks and everyone's playback position travel with it:

| Way in | What it changes |
| --- | --- |
| *Move…* on a card | genre, author, series and title, in one go |
| the **Series** field in *Edit metadata* | files the book under `genre / author / series / book`, or moves it back up when emptied |
| the **Genre** dropdown in a metadata lookup | files it under the genre Google suggested — see [[Metadata and tags]] |

The *Move…* dialog prefills from the folders the book actually sits in, not from
the database, so moving a book without editing anything cannot quietly flatten a
series folder away.

**A book inside a part of a series** has one folder more above it than this
dialog can write: it writes `genre / author / series / book`, four of them. So it
can take a book *out* of a part, and it cannot put one back in — a slash typed
into the **Series** field becomes a dash, making one folder named for both rather
than the nesting. The dialog says so when you open it on such a book, naming the
part it would be leaving. To put a book into a part, move its folder there on
disk and scan.

If the destination already exists, the move is refused and names the path: two
books cannot share a folder.

### Emptied folders are cleaned up

Taking the last book out of an author or series folder leaves that folder empty,
and an empty author folder would still be listed as an author. So a move walks up
from where the book was and removes folders while they are empty — the series
folder, then the author folder — and stops at the genre folder, which always
stays. A folder that still holds another book is left alone, because the check is
simply whether it is empty.

## Deleting a book

*Delete…* moves the book's folder into a `.trash` folder inside the same library
folder. That keeps it on the same filesystem, so deleting is a rename and never a
copy of gigabytes, and the dot keeps the scanner out of it. The book's row,
tracks and progress are removed from the database, and the deletion is recorded.

![The trash](images/trash.png)

**Trash** in the left column lists what is in there, how much of it there is, and
how many days it has left:

* **Put back** returns the folder to where it came from and files the book in the
  library again, recreating any author or series folder that was cleaned up in
  the meantime. Its listened marks and positions are gone, though — those were
  deleted with the book.
* **Delete now** removes those files for good.
* **Empty trash** does that for everything in the list.

Anything older than **30 days** is dropped automatically. That is checked when
the container starts and once every 24 hours after, so a container that runs for
months still clears its own trash.

If a book's folder was deleted outside the app, the trash row says the files are
gone and *Put back* is not offered.

## Books the disk no longer backs up

Settings → **Check every book against the disk** reads every file of every book
and lists whatever is wrong under **Broken on disk**:

![Broken on disk](images/broken.png)

| Reason | What it means |
| --- | --- |
| The folder is gone | nothing at that path any more |
| No audio files left in the folder | the folder is there, the audio is not |
| Files that cannot be read | truncated, zero-byte or unreadable files, with a count |
| Files have changed on disk | the files the library listed are gone and others are there; a scan picks those up |
| The folder cannot be read | a permission or share problem, with what the disk said |

Each book offers two ways out:

* **Check again** re-reads that one book. Repair it — restore the folder, replace
  the bad file — press this, and it drops off the list.
* **Delete…** moves it to the trash, files and all, when the files are still
  there. When they are not, the button reads **Forget it** instead and only the
  library entry and the saved positions go: there is nothing left to move.

The verdicts are kept in the database, so the list is still there after a
restart, and a book that is deleted takes its verdict with it.

## Which list is which

Three lists in the left column look similar and are not:

| List | Holds | Expires |
| --- | --- | --- |
| **Needs tags** | books whose files miss a required tag | nothing to expire — it is a view, not a store |
| **Replaced** | older copies a replacing import set aside | never; you decide — see [[Importing audiobooks]] |
| **Trash** | books you deleted | after 30 days |
| **Broken on disk** | books whose files are missing or unreadable | never; a check refreshes it |
