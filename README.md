# Ellen Rubenstein Law website, version 2

Simple HTML and CSS. No npm, React, modules, scripts or build step: edit a file, save it, and open `site/index.html` in a browser to see it.
Only the `site` folder gets published.

## What is where

| File | Purpose |
| --- | --- |
| `index.html`, `surrogacy.html`, `donation.html`, `about.html`, `contact.html` | The five pages |
| `styles.css` | Colors, type and layout for every page |
| `images/` | Photos. The stock ones are in color here; `styles.css` shows them in black and white |
| `fonts/` | Cormorant Garamond, the only font, served from the site itself, with its license |
| `_redirects`, `_headers` | Cloudflare Pages settings: the old /home address, and keeping the review address out of search |

The header, footer and disclaimer are repeated in every page. Change them in all five.

## Where the photos came from

| Photo | Source |
| --- | --- |
| `ellen-rubenstein.jpg` | Portrait from ellenrubensteinlaw.com. The file name there credits Agape House Studio |
| `bluebonnets.jpg` | Carol M. Highsmith, Library of Congress (LCCN 2014632953). Cropped and lightened |
| `family-beach.jpg` | Natalya Zaritskaya, [Unsplash](https://unsplash.com/photos/man-woman-and-child-holding-hands-on-seashore-SIOdjcYotms) |
| `family-field.jpg` | Jessica Rockowitz, [Unsplash](https://unsplash.com/photos/woman-holding-man-and-toddler-hands-during-daytime-5NLCaz2wJXE) |
| `holding-newborn.jpg` | Olivia Anne Snyder, [Unsplash](https://unsplash.com/photos/father-holding-his-newborn-baby-gently-Bmb4OVNozOs) |
| `kissing-newborn.jpg` | Jonathan Borba, [Unsplash](https://unsplash.com/photos/woman-in-white-button-up-shirt--W1-1nSZJw8) |
| `newborn.jpg` | Olivia Anne Snyder, [Unsplash](https://unsplash.com/photos/adult-hand-holding-a-newborn-babys-hand-Dn_t8uidLs8) |
| `parent-and-baby.jpg` | Jonathan Borba, [Unsplash](https://unsplash.com/photos/smiling-woman-carrying-baby-RWgE9_lKj_Y) |
| `parents-newborn.jpg` | Kelly Sikkema, [Unsplash](https://unsplash.com/photos/a-man-and-woman-holding-a-baby-in-their-arms-genZFP4itVc) |
| `yawning-baby.jpg` | Jonathan Borba, [Unsplash](https://unsplash.com/photos/woman-in-white-shirt-carrying-girl-in-blue-shirt-8C_IaqAujwM) |

Not on any page now: `family-field.jpg`, `parents-newborn.jpg` and `yawning-baby.jpg`. They can be deleted from `images/`.

Unsplash's license allows free commercial use without credit. It says nothing about consent from the people pictured.

## Changing a photo

Save the new one in `images/`, then change the `src` and the `alt` description on that line of the page. It is cropped to the shape in its class name. About 1200 pixels wide is enough.

## Connecting the form

In `contact.html`, once a form service is chosen:

1. Change `method="dialog"` to `method="post"` and add the service's `action` address.
2. Remove the "Preview only" notice.
3. Turn on the captcha (Cloudflare Turnstile). Create a widget in Cloudflare for www.ellenrubensteinlaw.com, which gives a site key and a secret key.
   - The secret key goes in the form service's settings only. Never put it in these files.
   - In `contact.html`, replace the "Captcha" box with `<div class="cf-turnstile" data-sitekey="SITE KEY"></div>`
   - In the same file, add this before `</head>`: `<script src="https://challenges.cloudflare.com/turnstile/v0/api.js" async defer></script>`
4. Send a test request and confirm it reaches Ellen.

## Before launch

- Ellen approves every line and photo, including the disclaimer, testimonial, page titles and search descriptions.
- Texas Bar advertising rules are checked, including for stock photos of people.
- Search the pages for "Preview only" and "Captcha" and make sure nothing is left.
