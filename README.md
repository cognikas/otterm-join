# otterm-join

The static page that Otterm's invitation links open, served by GitHub Pages at
<https://joinotterm.cognikas.app>.

- One fixed page with no script. It never reads the link: only Otterm does. The link's secret sits after the `#`,
  so it never reaches this site or its logs.
- On a phone with Otterm, the link opens the app directly (an Android App Link). The file that makes it one,
  `.well-known/assetlinks.json`, comes with Otterm's release signing key.

Nothing else lives here.
