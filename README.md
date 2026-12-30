# Jharoka: matrimonial platform demo

A front-end demo of a Muslim matrimonial site where private photos sit behind closed window shutters until the member accepts.

**All people are invented.** There is no server, database or real login. Data lives in the page and resets on refresh. In a production build, the server must enforce access and never send a private photo to someone who may not see it.

## Try it

Use **Viewing as** at the top to switch between a visitor, members and the admin.

1. As Sana, open Ibrahim's profile, ask to see his photo and send an interest.
2. Switch to Ibrahim and accept both under Requests.
3. Send a message, then switch back to Sana.
4. Create a profile as a visitor, then approve it as Admin.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page shell and shutter patterns |
| `style.css` | Styles, light and dark |
| `data.js` | Sample members and starting state |
| `art.js` | Drawn portraits, windows and icons |
| `app.js` | Pages and behaviour |

No build step: open `index.html`.
