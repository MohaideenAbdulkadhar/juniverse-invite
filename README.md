# Juniverse — Grand Opening invitation

A scroll-through 3D invitation to the grand opening of Juniverse, a kidswear shop for Korean-style and trending kids' clothes. The journey goes:
- A pastel universe of stars and planets, then the shop front at dusk.
- The guest cuts the ribbon and the glass doors slide open into a lavender boutique.
- Verses for a blessed opening, then the two hosts, then a scratch card that reveals the opening day.
- The map, then duas that float as balloons with each guest's name, then a balloon release into the night sky.

The invitation is one static file, `index.html`, plus `logo.jpg`. three.js and the fonts load from public CDNs, so there is no build step.

Two more files handle the duas:
- `api/duas.js` saves the guests' duas.
- `duas.html` is the owners' private page.

## Edit the details

Open `index.html` and change the `CONFIG` block (search for `EDIT THE INVITATION DETAILS HERE`):

- `owners`: the two hosts' names
- `start` / `end`: opening time in India time, e.g. `2026-12-25T10:00:00+05:30`
- `venue`, `address`, `mapUrl`: shop name, street address (hidden while empty) and the Google Maps link
- `whatsapp`: shop number with country code, digits only. It is used for the WhatsApp button, and for duas while online saving is off.
- `tagline`

The weekday, countdown and Google Calendar link are worked out from `start`.

## Preview

Run any static server in this folder, for example `npx serve`, then open the address it prints. Opening the file directly also works.

## Deploy on Vercel

1. Push this folder to its own GitHub repo.
2. On vercel.com: **Add New → Project → Import** that repo.
3. Choose framework preset **Other**, leave Build Command and Output Directory empty, then click **Deploy**.

Every push to `main` redeploys.

## Switch on the shared duas

Until this is done, a dua stays on the guest's own phone, and they are offered WhatsApp instead.

1. In the Vercel project, go to **Storage → Create Database → Upstash for Redis**. Pick the free plan and connect it to this project.
   - An existing Upstash store works too. Every key this site writes starts with `juniverse:`, so it never mixes with another site's duas.
2. Go to **Settings → Environment Variables** and add `ADMIN_KEY` with a long random value made of letters and digits only. Never put that value in this repo.
3. Go to **Deployments → ⋯ → Redeploy**. New variables only apply to new deployments.

Every guest then sees every dua. The owners' private page, with a Delete button on each dua, is `https://your-site.vercel.app/duas.html#ADMIN_KEY-value`.

Check the saving code with `node --test`.

## Personal links

Add a guest's name to the end of the link to pre-fill their name on the dua form: `https://your-site.vercel.app/#Abdul-Kareem`.
