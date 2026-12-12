# The Force Project website

Plain HTML and CSS. No build step, no frameworks, nothing to install.

- Pages live in `public/` (one `.html` file per page, shared look in `public/style.css`).
- To change text: edit the `.html` file on GitHub (pencil icon), then **Commit changes**. The site updates in about a minute.
- Yellow highlighted text on the site marks content that still needs a decision. Search for `class="todo"` to find every one. Remove the highlight tag once the text is final.
- `wrangler.jsonc` tells Cloudflare to publish the `public/` folder. Don't delete it.

## Before this goes public (checklist)
- [ ] Legal name and official mission statement confirmed (About Us)
- [ ] Board and officer names decided (About Us)
- [ ] Real programs described (What We Do)
- [ ] No tax-exempt or tax-deductible wording until the IRS determination letter is confirmed
- [ ] California charity registration done before any donation form goes live
- [ ] All yellow highlighted placeholders resolved or removed

## Notes on the design
- Headings use the open-licensed Barlow Condensed font, hosted in `public/fonts/` (license included). No outside services are loaded, so visitors' browsers contact only our own site.
- The shield logo, dog tag, topographic lines and chevrons are original artwork. They are not official insignia and do not represent any military branch, unit or agency.
- Colors are set once at the top of `public/style.css` (`:root`). Change them there to restyle the whole site.
