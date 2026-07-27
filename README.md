# brettkrueger.com

One page, dark themed. Plain HTML in `index.html` — styles inline, no
JavaScript, no build step, no dependencies.

## Contact address

`admin+va@krux.us`, in both the link text and the `href`. It's a plain
`mailto:` on purpose — that's what Cloudflare Scrape Shield needs in order to
obfuscate it once that's switched on.

## The image

`portrait.webp` — resized to 512×512 (98 KB, down from 237 KB). To swap it,
overwrite that file; anything square works. It's shown uncropped at about
150 px rather than in a circle, because it's a square composition and a
circular mask cut the edges off and turned the linework to mush.

## Publishing

Settings → Pages → Source: **Deploy from a branch** → `main` / `/ (root)`.

Goes live at `https://brettkrueger-com.github.io/brettkrueger.com/`.

For the custom domain, point DNS at GitHub first, then set the domain under
Settings → Pages — that writes the `CNAME` file for you. Adding `CNAME` by hand
before DNS resolves will make the domain error out.

## Design notes

Bricolage Grotesque for the name and headline, Instrument Sans for body text.
Near-black `#101215` rather than pure black, warm off-white text, and a single
periwinkle accent.

The one flourish: "means it" is scored the way you'd mark emphasis on your own
copy, and the mark draws itself in on load. The words stay white — colouring
them as well as underlining them just made them read as a hyperlink.
Reduced-motion users get the mark already drawn.
