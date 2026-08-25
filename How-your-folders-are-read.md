# How your folders are read

My Audiobook Collection does not keep its own idea of how your collection is
organised: the folders *are* the organisation. Genre, author and series come
from folder names, and a scan only reads them.

```
/audiobooks
├── Fantasy                              <- genre
│   ├── Brandon Sanderson                <- author
│   │   └── Mistborn                     <- series
│   │       ├── The Final Empire         <- book
│   │       │   ├── 01 - Chapter 1.mp3
│   │       │   └── 02 - Chapter 2.mp3
│   │       └── The Well of Ascension
│   └── Patrick Rothfuss
│       └── The Name of the Wind         <- book, no series
└── Thriller
    └── Stephen King
        └── The Shining
```

## The third level decides

Everything hangs on what the folder under the author holds:

| It contains | Read as |
| --- | --- |
| audio files | a **book** |
| several sub-folders | a **series**, and each sub-folder is a book |
| sub-folders that are all `Disc 01`, `CD 2`, `Part 3`, `Tape 4`… | **one book**, its discs played in order as a single track list |
| exactly one sub-folder | **one book**. A series of one has nothing to group, so the level is skipped — but if sibling folders differ only by a volume number, their shared name becomes the series |

Disc folders are recognised under a series folder too, so
`Fantasy / Sanderson / Mistborn / The Final Empire / Disc 01…` is one book inside
a series, not a series of discs.

Supported files: `.mp3 .m4a .m4b .ogg .flac .opus`. Writing tags works on MP3
only; the rest are read and played as they are.

## What is skipped

* Folders whose name starts with a dot. The trash is `.trash` inside your
  library folder for exactly that reason.
* Folders named `Replaced - …` and `Not Imported - …`, which an import creates
  when you choose between two copies of the same book. See
  [[Importing audiobooks]].
* Folders with no audio anywhere below them.

## Track order

Tracks play in the order their file names sort, numerically rather than
alphabetically, so `2` comes before `10` and `Chapter 9` before `Chapter 10`.
When a book is split over discs, the discs sort first and their files follow
inside each.

A tag write renumbers the files in exactly that order, zero padded to the width
of the count — `01/12`, or `001/120` for a book of a hundred-odd files. See
[[Metadata and tags]].

## What comes from the folders, and what from the files

| Shown as | Comes from |
| --- | --- |
| Genre, Author | the folder names |
| Series | the series folder; where there is none, sibling folders that differ only by a volume number, else the `MVNM`, `TIT1` or `SERIES` frame in the files |
| Book title | the folder name (an album tag repeats across a whole series, so the folder wins) |
| Narrator, Year, Description | the tags in the first file, or what you typed, or Google Books |
| Cover | the artwork embedded in the files, else `cover.jpg`, `folder.jpg` or `front.jpg` next to them, else the app icon |
| Playing time | the audio headers |

Because the folders are the truth, renaming a folder and rescanning is a
perfectly good way to reorganise — and *Move…* and the **Series** field do the
renaming for you when you would rather not touch the disk yourself. See
[[Moving and deleting]].
