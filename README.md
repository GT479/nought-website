# noughtstudio.co.uk

Static site for Nought Studio. Plain HTML and CSS, no build step, hosted on GitHub Pages.

## Structure

```
index.html                  Home: intro, apps, contact
music/index.html            Nought Music app page
music/privacy/index.html    Nought Music privacy policy (use this URL in Play Console)
timer/index.html            Nought Timer app page
timer/privacy/index.html    Nought Timer privacy policy (use this URL in Play Console)
404.html                    Not-found page
assets/style.css            All styles (dark by default, light follows the phone/PC setting)
assets/fonts/               Self-hosted Doto, Geist, Geist Mono (SIL OFL licences included)
assets/favicon.svg          Dot-matrix 0 favicon
CNAME                       Tells GitHub Pages the custom domain
.nojekyll                   Serve files as-is (no Jekyll processing)
```

Fonts are self-hosted on purpose: loading them from Google Fonts would send every visitor's IP address to Google, which would contradict the "nothing leaves your device" message.

## Before you publish: edit these

1. **Your name in both privacy policies**: search for `[YOUR FULL NAME]` in `music/privacy/index.html` and `timer/privacy/index.html`. UK GDPR expects the controller to be identifiable.
2. **Check the policies match the apps.** They say the apps contain no analytics or crash reporting, and all except Nought Weather say the app does not request internet access. Nought Weather's policy lists every service it contacts. Make sure neither `AndroidManifest.xml` contains `android.permission.INTERNET`, and that no Firebase or ad SDK is included (some libraries add INTERNET themselves; check the merged manifest in Android Studio).
3. **When an app goes live**: on its app page, replace `href="#"` on the Google Play button with the Play Store URL, remove `aria-disabled="true"`, and change "Coming soon".
4. **Screenshots**: replace the `<span>` inside `<div class="phone">` with `<img src="screenshot.png" alt="Nought Timer countdown screen">` and put the image in the app's folder.

## Deploy to GitHub Pages

1. Create a public repo, e.g. `noughtstudio-site` (Pages on private repos needs a paid plan).
2. Push these files to the root of the `main` branch.
3. Repo **Settings → Pages**: Source = *Deploy from a branch*, Branch = `main`, folder `/ (root)`.
4. Same page, **Custom domain**: enter `noughtstudio.co.uk` and save (the `CNAME` file already matches).
5. Recommended: verify the domain under your GitHub account **Settings → Pages → Add a domain**, which stops anyone else claiming it if Pages is ever switched off.

## DNS records (at your registrar)

| Type | Name | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| AAAA | @ | 2606:50c0:8000::153 |
| AAAA | @ | 2606:50c0:8001::153 |
| AAAA | @ | 2606:50c0:8002::153 |
| AAAA | @ | 2606:50c0:8003::153 |
| CNAME | www | `<your-github-username>.github.io` |

Remove any existing parking-page A records first. DNS can take up to 24 hours. Once the certificate is issued, tick **Enforce HTTPS** in Settings → Pages.

Check with:

```
dig noughtstudio.co.uk +noall +answer -t A
dig www.noughtstudio.co.uk +noall +answer -t CNAME
```

## Email

`hello@noughtstudio.co.uk` is used on the site and in the policies. GitHub Pages doesn't do email: set up forwarding at your registrar (most include it free) or use a mail provider, and add its MX records.

## Preview locally

```
python -m http.server 8000
```

Then open http://localhost:8000.
