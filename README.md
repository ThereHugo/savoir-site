# A site published from Savoir

Puts a page you published from [Savoir](https://savoir.ink), and the pages
under it, on the web at an address of your own. It runs in your Cloudflare
account; the free plan is enough for most sites.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/ThereHugo/savoir-site)

## Put it online

You need a Cloudflare account, and one at GitHub or GitLab, where a copy of
this repository is made for you.

1. **In Savoir**, publish the page: "Publish…" in its menu. Once it is
   published, press "Copy its Savoir address" there. It looks like
   `at://did:plc:…/ink.savoir.site/…`.
2. **Press the button above.** Sign in, and paste that address where `SITE` is
   asked for. Leave the rest as it is, and deploy.
3. **Open the address Cloudflare gives**, which ends in `.workers.dev`. Your
   site is there.
4. **Give it a name of your own.** In Cloudflare, open the Worker, then
   Settings, Domains & Routes, Add, Custom domain. The domain has to be in the
   same Cloudflare account. Do not skip it for a site that people will read: at
   a `.workers.dev` address nothing is kept between two visits, so the site is
   slower, and is down whenever the host of its pages is.
5. **In Savoir**, under "Website", write that address and save it. Links from
   your other published pages then lead there.

If the site says "This server is not set up", `SITE` is missing or is not the
whole address: in Cloudflare, open the Worker, then Settings, Variables and
Secrets, add a secret named `SITE`, and deploy.

## Afterwards

- **Publish again in Savoir** and the site follows within about a minute. There
  is nothing to deploy.
- **Unpublish in Savoir** and the site is gone within about a minute. The
  Worker stays in your account until you delete it.
- **A second site** is a second Worker: press the button again, with another
  name.
- **To update**, copy `wrangler.jsonc` and the folders `worker` and `assets` from
  this repository over those of yours, and commit. An old Worker goes on
  working: it leaves out what it does not know.

## Once it has a domain

- **Send `http://` to `https://`.** In Cloudflare, open the domain, then SSL/TLS,
  Edge Certificates, and turn on "Always Use HTTPS". Without it, the site also
  answers without encryption. It applies to the whole domain.
- **Turn off the `.workers.dev` address**, if you do not want a second one. In
  `wrangler.jsonc`, add these two lines under `name`, and commit:

  ```jsonc
  "workers_dev": false,
  "preview_urls": false,
  ```

  Turned off in Cloudflare alone, it comes back with the next deployment. Keep
  the two lines when you update.

## Its description, icon and image

What a search engine says of your site, the icon in a browser's tab, and the
image shown with a link to it are set in Savoir, not in this repository: open
"Publish…", then "Website". The site follows within about a minute. No link
shows an image until the site's address is saved there (step 5).

## Large sites

Cloudflare's free plan gives each request 10 ms of processor time. A very long
page (thousands of paragraphs), or a site of thousands of pages, may need
more, and then Cloudflare shows an error of its own (1102). The paid plan has
no such limit in practice.

## From a terminal

With [Node](https://nodejs.org) installed, in a copy of this repository:

```sh
npm install
npx wrangler deploy
npx wrangler secret put SITE
```

For a second site, change `name` in `wrangler.jsonc` first: under the same name,
it would replace the first.

The last one asks for the address. To try it on your machine first, copy
`.dev.vars.example` to `.dev.vars`, write the address in it, and run
`npm run dev`.

## What it does

It reads the records your site is made of, which are public, from the server
that holds them, and draws them as web pages with no script. Each page is also
there as Markdown, with `.md` after its address, and `/llms.txt` lists them. It
keeps no data of its own, sets no cookie and counts no visitor.

`worker/index.js` is built from Savoir's own code. It is not meant to be edited.

## Licence

MIT or Apache-2.0, at your choice (`LICENSE-MIT`, `LICENSE-APACHE`). The
typeface and the icons in `assets` keep their own (`licenses`).
