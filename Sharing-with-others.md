# Sharing with others

My Audiobook Collection has two pages. Handing out the right one is the whole
trick.

| Page | For | Can |
| --- | --- | --- |
| `http://your-server:8523/` | everyone | browse, play, keep their own place, mark books listened |
| `/admin` | you | all of that, plus scan, import, tag, move, delete, settings |

![The listening page](images/listen-page.png)

The listening page is the same collection, the same shelves, the same player —
just without a single button that changes anything. It carries an **Admin**
button, which asks for the password and then opens the other page.

## Setting the password

`ADMIN_PASSWORD` on the container — the Unraid template has a masked field for it
(see [[Installing on Unraid]]). That is the only place it lives, so changing it
means changing it there and restarting the container. Settings shows whether one
is set; it cannot change it.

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

Restarting the container forgets which browsers had unlocked, so after a change
everyone enters the new password once.

## What a listener can still do

* type their name the first time on a browser, and pick it there afterwards —
  they are never shown the names other people use
* play anything, and keep their own position in every book
* tick books as listened

Their positions and their listened marks are their own. What they cannot do is
scan, import, tag, move, delete, change settings or make a genre — all of that
is refused by the server, not merely hidden.

## Sharing it outside the house

My Audiobook Collection has no HTTPS of its own and no per-person password. Over the internet,
put it behind whatever you already use for that — a reverse proxy with TLS, or a
VPN — rather than forwarding the port straight to it.
