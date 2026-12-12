# Forvanta Solutions website

One self-contained file, `index.html` (HTML, CSS and JavaScript together). Open it in any browser, or upload it to any static host (GitHub Pages, Netlify, Cloudflare Pages).

## How the site is organised
- **Home (`#home`)**: a counting preloader, a hero card with a flip calendar of what we build and an "ability card" button, then the wall of four doors (one per service), then "How a project goes" (a scroll timeline with a rolling step number) and our four promises.
- **Contact (`#contact`)**: its own page with the enquiry form.
- **One page per door**: `#websites`, `#software`, `#export`, `#care`. Each has what we build, work examples, a feature section, the steps, questions and a link to the next door. No prices appear on door pages.
- **Prices (`#prices`)**: one "from" price (Starter website, LKR 35,000), then "Let's talk" for everything else.

Each door is a dark green panelled wooden door with a brass nameplate and lever handle, and each is a room of the studio with its own detail: Websites is the shopfront (an "Open" sign), Business software is the back office (a keypad lock), Export systems is the shipping dock (a hazard-striped kick plate), and Care & support is the engine room (a vent with a blinking status light). Hovering one fades the others and shows what's behind it, with a "Click to enter" tag. Clicking it presses the handle, swings the door open into the light, and walks you through into its page. "Back to the doors" (top left) zooms back out and closes the door. Every page has its own link, and the browser's Back button works.

## Before going live
Edit the `CONFIG` block near the top of the script:
- `whatsapp`, `email`, `phone`: filled in (WhatsApp +94 76 653 7523, forvanta.solutions@gmail.com). They appear on the contact page, and the footer has its own copies to edit too.
- `formKey`: the Web3Forms key from the old site. When the site is hosted, enquiries arrive by email. In the Claude preview the form can't send, so it shows the message to copy.

## Placeholders to replace
- Dashed "Open slot" work cards on each door page
- The ability card scores (Websites 92 and so on) are our own rough self-rating. Change them in the `.stats` list or remove them.
- "How a project goes" uses our process steps. If you'd rather show the company's real story (founding year, first client), swap in those dates.

## Editing content
Edit `index.html` directly: each door page is a `<div class="view area" id="...">` block, and the home page is `<div class="view" id="home">`.

## Light and dark
The site is light by default. Pulling the cord at the top right (or clicking it) switches to the dark green theme, and the choice is remembered.

## Motion
Preloader count, a spiral-bound paper calendar whose top page flips up over the rings, rising logo with scroll parallax, ability card that loads, burns in with embers and tilts with the mouse, typed doors heading with a painted second line, doors rising in and dimming when another is hovered, odometer step counter with a moving timeline dot and drifting colour glow, a full-screen menu that opens as a circle. Headline words rise in, sections fade up as they come into view, work cards stack as you scroll and their screens tilt on hover, doors open on hover and zoom on click, the menu opens full screen, a back-to-top button shows scroll progress, and the footer wordmark spans the full width. All of it switches off for visitors who choose "reduce motion" on their device.
