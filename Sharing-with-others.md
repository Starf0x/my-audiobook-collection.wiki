# Sharing with others

My Audiobook Collection has two pages. Handing out the right one is the whole
trick.

| Page | For | Can |
| --- | --- | --- |
| `listen.html` | everyone | browse, play, keep their own place, mark books listened |
| `index.html` | you | all of that, plus scan, import, tag, move, delete, settings |

![The listening page](images/listen-page.png)

The listening page is the same collection, the same shelves, the same player —
just without a single button that changes anything. It carries an **Admin**
button, which asks for the password and then opens the other page.

## Setting the password

**Settings → Admin password** on the admin page, or `ADMIN_PASSWORD` in the
container template (see [[Installing on Unraid]]). Four characters minimum.

Until a password is set, My Audiobook Collection behaves as a private install: whoever opens it
can do anything. That is fine on a LAN you trust and wrong the moment you share
the address.

Once a password is set:

* every request that changes something is refused unless the browser has
  unlocked — the buttons being out of sight is not what protects it, the server
  is;
* a visitor who types the admin address is sent to the listening page;
* your browser stays unlocked for 30 days, or until you press **Lock**, which
  appears in the header next to the user dropdown.

When the password comes from the container template, Settings says so and the
field is not editable: the template owns it, so the two cannot drift apart.

## What a listener can still do

* pick their name, and add a new one when their browser does not have one yet
* play anything, and keep their own position in every book
* tick books as listened

Their positions and their listened marks are their own. What they cannot do is
scan, import, tag, move, delete, change settings or make a genre — all of that
is refused by the server, not merely hidden.

## Sharing it outside the house

My Audiobook Collection has no HTTPS of its own and no per-person password. Over the internet,
put it behind whatever you already use for that — a reverse proxy with TLS, or a
VPN — rather than forwarding the port straight to it.
