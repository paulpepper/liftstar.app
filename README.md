# liftstar.app (temporary)

The Liftstar app's temporary site on GitHub Pages: a landing page for the
people invited to test the app, and the privacy policy that Google Play links
to.

- Landing page: https://paulpepper.github.io/liftstar.app/
- Privacy policy: https://paulpepper.github.io/liftstar.app/privacy/

Plain HTML and CSS, with nothing loaded from other sites. `icon.svg` is the
app icon the pages show; `favicon.svg` is the browser tab's, the mark alone on
a transparent ground, with lighter colours in a dark browser. Links between the
pages are relative, so the files can move to their own domain unchanged.
When they do, update the privacy policy URL in the Play Console (App content →
Privacy policy), and the landing page's `og:image`, the one absolute URL: a
link preview needs one.

`images/` holds WebP exports of the app's store listing screenshots and, as
`link-preview.png`, its feature graphic. The app's repo keeps their sources and
the commands that export them (PROJECT.md, "The landing page"). The landing
page's text follows the store listing's description, so change them together.
It gives no contact address, since testers are invited; the privacy policy
keeps one, which Play requires.
