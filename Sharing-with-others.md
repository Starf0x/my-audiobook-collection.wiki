# Sharing with others

My Audiobook Collection has two pages. Handing out the right one is the whole
trick.

| Page | For | Can |
| --- | --- | --- |
| `http://your-server:8523/` | everyone you have approved | browse, play, keep their own place, mark books listened, heart what they like |
| `/admin` | you | all of that, plus scan, import, tag, move, delete, settings |

![The listening page](images/listen-page.png)

The listening page is the same collection, the same shelves, the same player —
just without a single button that changes anything. It carries an **Admin**
button, which leads to the other page for whoever signed in as the administrator.

## The administrator

**There is always one, and until there is, nothing opens.** On a fresh install
the first page says so and asks for a name and a password of at least eight
characters. Not the shelves, not the player, not the settings — three routes
answer until that account exists, and everything else refuses.

It used to be that an install with no password set ran open: whoever could reach
the port could do anything, and nothing on screen said so. That was the private
install this started as, and it was fine on a network you trust and wrong the
moment the address left the house.

The account you make is kept in the app's own database, hashed. You sign in with
it like anybody else, and the **Admin** button in the header leads to the page
that changes things.

**`ADMIN_USER` and `ADMIN_PASSWORD` on the container still win.** Set them —
the Unraid template has a field for each, and on Proxmox they are two lines in
`/etc/my-audiobook-collection.env` — and that is the administrator, whatever is
in the database. It is the way back in after a forgotten password: set them,
restart, sign in.

> If you are updating an install that ran open, this locks it. Nothing is lost —
> every account, position and heart is where it was — but it asks before it
> answers now, and the first person to open it makes the administrator.

## How somebody else gets in

They open the address and press **I have no account yet**:

![Asking for an account](images/gate-ask.png)

They give the name they want to listen under, a password of their own choosing
(at least eight characters), a sentence saying why they would like access, and a
tick for whether they know you. **No email address is asked for and none is
kept** — you are the one who decides, and you decide by recognising the name.

The request lands on the **Accounts** page — *Settings ▾ → Accounts and
statistics*, or the row in your left column, which carries the number waiting.
You see the name, the words they wrote, and whether they claim to know you.

Every row says **when that person was last here**: *here today at 21:14*,
*yesterday at 08:02*, *12 days ago · 02/10/2026*, or *never signed in*. The
recent ones get the time, because on today and yesterday the date is the thing
you already know and the hour is what you are actually asking. It is the quickest
way to see who is really using this and who asked once and never came back.

Your own name is on that page too, marked **administrator**, with the same
counts as everybody else.

Per person there are two ticks and a delete:

| | |
| --- | --- |
| **May listen** | the approval. Off means they cannot sign in, and every browser signed in as them is signed out. Nothing they have is lost — tick it again and they carry on |
| **May download** | hands them whole books before they have earned them (see below) |
| **Delete…** | the account and everything that was only about them |

Once approved they sign in with the name and password they chose. That is all:
no invitation, no link to send, nothing for you to pass on.

## Staying signed in

Signing in leaves a cookie that is good for **seven days**, and it moves with
them: every visit pushes the seven days out again, so it is seven days of *not
listening* that ends it, not seven days since they signed in. Nobody has to sign
in again on a tablet they use every evening.

**Sign out** sits in the header beside their name.

## What a listener can do, and what they cannot

* play anything, and keep their own position in every book
* tick books as listened, and heart the ones they like — the ♥ on a cover puts a
  book in their own **Favourites** list, and nobody else's
* see nothing at all about where your files live on disk

What they cannot do is scan, import, tag, move, delete, change settings, make a
genre, or see the list of accounts — all of that is refused by the server, not
merely hidden.

## Levels, and who may download

Every book somebody plays to the end counts towards a level: ten names from
**Rookie** at ten books to **Audio Legend Ultimate** at a hundred. The icon sits
beside their name with the level under it; below ten books there is nothing
there.

It counts what the app watched happen — a book ticked as listened by hand does
not count — and it is kept apart from the listening data, so clearing a place in
a book or unticking it never takes a finished book off the tally.

**Downloading a whole book is the top level.** Below it the ⤓ is not shown, and
the server refuses it even if something asks anyway. You can hand downloading to
anybody at any level with **May download** on their account, and take it back the
same way. Every download is listed on their account, with the title and the date,
and announced in Discord if you have a webhook set up.

**That tick reaches you as well.** Every other check lets the administrator
through, but downloading is a thing a row on this page allows — so your row is
what allows it for you, and turning it off turns it off for you too. Your row
offers that one tick and not *May listen*, with a sentence saying why: *May
listen* governs signing in, and the administrator does not come in that way.

## Taking an account away

**Delete…** on an account removes everything that was only about that person:
where they were in every book, which books they had finished, their hearts, and
any browser still signed in as them. The books themselves are untouched.
*Suspend* is the softer one: the account stays, with everything it has, but
cannot sign in until you approve it again.

## Names from before accounts existed

If you had listeners before version 2.7.0 they are all approved, and they carry
no password yet. The first person to sign in with such a name chooses the
password for it. The Accounts page marks them, so a name nobody claims is easy to
spot and remove.


## Sharing it outside the house

My Audiobook Collection has no HTTPS of its own and no per-person password. Over the internet,
put it behind whatever you already use for that — a reverse proxy with TLS, or a
VPN — rather than forwarding the port straight to it.
