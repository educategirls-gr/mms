# dataimpact.in

The front door of the EG Meeting Management System. Every state's portal has an address and a
repository of its own; this one serves `dataimpact.in` itself, and nothing else.

| State | Address | Repository |
|---|---|---|
| Uttar Pradesh | [up.dataimpact.in](https://up.dataimpact.in) | [EG-MMS-UP](https://github.com/educategirls-gr/EG-MMS-UP) |
| Rajasthan | [raj.dataimpact.in](https://raj.dataimpact.in) | [EG-MMS-Raja](https://github.com/educategirls-gr/EG-MMS-Raja) |

Until 29 Dec 2026 the Uttar Pradesh portal lived here. Its code, with the whole history, is in
EG-MMS-UP, and changes are made there. Later this address is to become the home page of all
states.

| In `docs/` | What it is for |
|---|---|
| `index.html` and the pages with the portal's old names | Send people on to the same page at `up.dataimpact.in`, so old links and bookmarks keep working |
| `404.html` | Any other name: on to the first page there |
| `drafts.html` | Opened unseen by the sign-in page at `up.dataimpact.in`, once on each phone: hands over what was typed here and not yet sent |
| `eg-logo.png` | Shown by the emails that were sent while the portal lived here. Keep |
| `state.js`, `look/` | For pages still open in someone's browser when the portal moved. Can go after some days |

GitHub Pages serves `docs/` on the branch `main`. To have the portal back at this address as it
was: `git revert` the commit that brought this file.
