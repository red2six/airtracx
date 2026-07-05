# AirTracX

AirTracX is a single-file, static flight position tracker for GitHub Pages.
It uses Leaflet/OpenStreetMap for the map and the free Airplanes.live API for ADS-B aircraft positions.

## Publish On GitHub Pages

Use a public repository for the free GitHub Pages plan.

1. Create a new public GitHub repository named `airtracx` at https://github.com/new.
   If you plan to use the command-line publish method below, create it empty with no README, license, or `.gitignore`.
2. Upload these files to the repository root:
   - `index.html`
   - `manifest.webmanifest`
   - `icon.svg`
   - `icon-192.png`
   - `icon-512.png`
   - `sw.js`
   - `.nojekyll`
   - `README.md`
3. Open the repository on GitHub and go to `Settings` > `Pages`.
4. Under `Build and deployment`, choose `Deploy from a branch`.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub to publish the site.
7. Open `https://red2six.github.io/airtracx/`.

## Install On Android

1. Open the GitHub Pages URL in Android Chrome.
2. Tap the three-dot menu.
3. Tap `Add to Home screen` or `Install app`.
4. Launch AirTracX from the home-screen icon.

## Command-Line Publish

If you already created an empty `https://github.com/red2six/airtracx` repository, you can push from this folder:

```sh
cd /Users/rene/AirTracX
git init
git add index.html manifest.webmanifest icon.svg icon-192.png icon-512.png sw.js .nojekyll README.md
git commit -m "Deploy AirTracX for GitHub Pages"
git branch -M main
git remote add origin https://github.com/red2six/airtracx.git
git push -u origin main
```

Then enable GitHub Pages from the repository settings as described above.

If Git asks who you are before committing, set your identity once:

```sh
git config --global user.name "Your Name"
git config --global user.email "your-github-email@example.com"
```

## Notes

- `server.py` is only an optional local helper and is not required for GitHub Pages.
- The app refreshes flight data every 5 minutes, which is 12 requests per hour for one tracked flight.
- Live data depends on public ADS-B coverage. A flight can be missing if it is grounded, outside coverage, blocked, or using a different callsign.
