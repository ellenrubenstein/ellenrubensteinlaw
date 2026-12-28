# Ellen Rubenstein Law website, version 2

Simple HTML and CSS. No npm, React, modules, scripts or build step: edit a file, save it, and open `docs/index.html` in a browser to see it.
Only the `docs` folder gets published, by GitHub Pages (Settings > Pages: branch `main`, folder `/docs`). Every commit to `main` updates the site.

## What is where

| File | Purpose |
| --- | --- |
| `index.html`, `surrogacy.html`, `donation.html`, `about.html`, `contact.html` | The five pages |
| `styles.css` | Colors, type and layout for every page |
| `images/` | Photos. The stock ones are in color here; `styles.css` shows them in black and white |
| `fonts/` | Cormorant Garamond, the only font, served from the site itself, with its license |
| `home.html` | Sends the old /home address to the home page |
| `CNAME` | Added by GitHub when the domain is connected. Leave it there |

The header, footer and disclaimer are repeated in every page. Change them in all five.

## Where the photos came from

| Photo | Source |
| --- | --- |
| `ellen-rubenstein.jpg` | Portrait from ellenrubensteinlaw.com. The file name there credits Agape House Studio |
| `share-portrait.jpg` | The same portrait, shaped for link previews in texts and social media. Set by the `og:image` line in each page |
| `bluebonnets.jpg` | Carol M. Highsmith, Library of Congress (LCCN 2014632953). Cropped and lightened |
| `family-beach.jpg` | Natalya Zaritskaya, [Unsplash](https://unsplash.com/photos/man-woman-and-child-holding-hands-on-seashore-SIOdjcYotms) |
| `holding-newborn.jpg` | Olivia Anne Snyder, [Unsplash](https://unsplash.com/photos/father-holding-his-newborn-baby-gently-Bmb4OVNozOs) |
| `kissing-newborn.jpg` | Jonathan Borba, [Unsplash](https://unsplash.com/photos/woman-in-white-button-up-shirt--W1-1nSZJw8) |
| `newborn.jpg` | Olivia Anne Snyder, [Unsplash](https://unsplash.com/photos/adult-hand-holding-a-newborn-babys-hand-Dn_t8uidLs8) |
| `parent-and-baby.jpg` | Jonathan Borba, [Unsplash](https://unsplash.com/photos/smiling-woman-carrying-baby-RWgE9_lKj_Y) |

Unsplash's license allows free commercial use without credit. It says nothing about consent from the people pictured.

## Changing a photo

Save the new one in `images/`, then change the `src` and the `alt` description on that line of the page. It is cropped to the shape in its class name. About 1200 pixels wide is enough.

## The contact form

`contact.html` sends requests to Formspree (form `maejvwqz`), which emails them to the address on that account. The captcha is switched on in Formspree, under the form's Settings. Passwords and secret keys never go in these files.

## Before launch

- Ellen approves every line and photo, including the disclaimer, testimonial, page titles and search descriptions.
- Texas Bar advertising rules are checked, including for stock photos of people.
- Search the pages for "Preview only" and "Captcha" and make sure nothing is left.
