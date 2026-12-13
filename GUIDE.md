# How to change the website

The site is one page (`index.html`) that reads its words and pieces from files in `content/`. Change those files and the live site updates after Vercel redeploys (about a minute). You do not edit `index.html` for everyday changes.

## What lives where
| To change | Edit |
|---|---|
| Headline, intro text, button text, links, footer, mood tags | `content/site.json` |
| Pieces (name, fabric, price, photo) | `content/pieces.json` |
| The five collections | `content/collections.json` |
| **WhatsApp number and Instagram handle** | `content/site.json`, under `contact` |
| Photos | upload to `images/`, then write `images/file-name.jpg` in the `image` field |

## Ordering by message (no payments on the site)
There is no cart or checkout. Each piece has a **Message to order** button that opens a WhatsApp chat with the piece name already typed in, and an **ask on Instagram** link that opens an Instagram message. Customers can send photos in either chat.

To switch it on, fill in `contact` in `content/site.json`:
- `whatsapp_number`: digits only with country code, e.g. `919876543210`
- `instagram_handle`: without the @, e.g. `seamlesstitch`
Until both are filled in, the buttons simply scroll to the How to order section.
Note: Instagram does not allow a message to be pre-filled, so that link just opens your inbox.

## Add a new piece
1. Upload the photo to `images/` (for example `images/cotton-saree.jpg`).
2. Open `content/pieces.json`, copy one `{ ... }` block inside `items`, and paste it after a comma.
3. Change `name`, `materials`, `price`, `tag`, and set `"image": "images/cotton-saree.jpg"`.
4. Commit. Remove a piece by deleting its block (keep the commas between blocks correct).
`tint` (blush, sage, lavender, peach) is the colour shown when there is no photo.

## Edit without touching code: pick one
**Option A, Pages CMS (easiest, no hosting setup).** Go to pagescms.org, sign in with GitHub, choose this repo. The file `.pages.yml` already describes every form. Saving a form commits to GitHub and Vercel redeploys.

**Option B, Decap CMS at `/admin`.** Files are in `admin/`. Set `repo` in `admin/config.yml`. Because the site is on Vercel, GitHub sign-in needs a small OAuth proxy (your developer can host one; search "Decap CMS GitHub OAuth Vercel"). Then set `base_url` in the config.

Both configs were written from the tools' documentation and not tested against your live repo, so your developer should do a first test edit and check the result.

## Running locally
The page loads its content with `fetch`, so opening `index.html` by double-click will show an error. Run a local server in this folder instead, for example `python3 -m http.server` and open http://localhost:8000.

## Safe habits
- Edit on a branch and open a pull request to get a Vercel preview link before publishing.
- Every change is in GitHub history and can be reverted.
- If the page shows "Content could not be loaded", a JSON file has a typo (usually a missing comma or quote).

## Still to build before selling online
Cart, payments, shipping and a booking calendar. Connect a commerce service (for example Shopify buy buttons) rather than building these into the page.
