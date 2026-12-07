# liftstar.app (temporary)

The Liftstar app's temporary site on GitHub Pages: a landing page for the
people invited to test the app, and the privacy policy that Google Play links
to.

- Landing page: https://liftstar.app/
- Privacy policy: https://liftstar.app/privacy/

`CNAME` holds the custom domain. GitHub Pages serves the site on
`liftstar.app` only while the file is there, so never delete it. The old
`paulpepper.github.io/liftstar.app/` addresses redirect to `liftstar.app`.

Plain HTML and CSS, with nothing loaded from other sites. `icon.svg` is the
app icon the pages show; `favicon.svg` is the browser tab's, the mark alone on
a transparent ground, with lighter colours in a dark browser. Links between the
pages are relative. The one absolute URL is the landing page's `og:image`,
since a link preview needs one.

`images/` holds WebP exports of the app's store listing screenshots and, as
`link-preview.png`, its feature graphic. The app's repo keeps their sources and
the commands that export them (PROJECT.md, "The landing page"). The landing
page's text follows the store listing's description, so change them together.
It gives no contact address, since testers are invited; the privacy policy
keeps one, which Play requires.
