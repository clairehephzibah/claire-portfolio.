# Editing Claire Hephzibah's website

## Quick edits
Open `index.html` in a code editor such as VS Code or a browser-based editor. Search for the section heading or text you want to change.

## Amazon optimization and pricing
Find `id="pricing"`. The Amazon optimization signature service is displayed as **Starting at $3,000+**. The included service list has no individual prices. The page also explains that installment payments are available and directs custom quotations and negotiation to `clairehephzibah@gmail.com`.

Other creative services are listed without prices, as requested. To change these details, edit the text inside the pricing section.

## Services
Find `id="services"`. Each service is an `<article class="service-card">`. Duplicate a card to add another service or edit its heading and description.

## X portfolio posts
Find `id="social-proof"`. The five posts are embedded using X's public embed script, with direct links as fallbacks. To replace a post, update the status ID in both the blockquote URL and the corresponding `View original post` link. X controls whether embeds load for each visitor.

## Portfolio books
Find `id="portfolio-books"`. Each card has an image URL, title, project summary, and source link. Replace an image URL if you have a higher-quality authorized cover image. Confirm the exact edition and permission to display each cover before launch.

## Gregory English videos
The website links to Gregory's YouTube channel at `https://www.youtube.com/@gregoryenglish2567` and to a YouTube search for the Denali trailer. The exact video ID for the trailer and a separate recommendation video could not be independently verified, so neither is embedded as a specific video yet. When you have the exact YouTube watch links, use the `VIDEO_ID` from `https://www.youtube.com/watch?v=VIDEO_ID` in an iframe embed.

## Publishing and domain
Upload the entire folder to Netlify, Cloudflare Pages, or another static hosting provider. Then connect a domain you own, such as `clairehephzibah.com` if available. The site is not live until hosting and DNS are configured.

## Accuracy notes
- The sample mockups are illustrative concepts, not commissioned client books.
- The travel images are illustrative destination photography, not proof of personal trips.
- Confirm each client engagement and permission to display the book cover before launch.
- Amazon optimization is not a guarantee of sales, reviews, or rankings.


## External mockup examples
The mockup gallery now shows real public examples linked to their original creator pages (Pixeden, AlienValley on Dribbble, and Mckups). They are visual references only, not Claire's own client work. Keep the source links and check each creator's licence before reusing or adapting any image.

## Godmode prompt
See `GODMODE-WEBSITE-PROMPT.txt` for a reusable, complete prompt containing the website brief, services, pricing rules, portfolio references, social links, video requirements, and technical expectations.


The portfolio showcase uses externally hosted cover images of published books for visual presentation concepts. The cover artwork remains the property of its respective rights holders. Replace or remove an image if its source becomes unavailable or its use is not permitted.
