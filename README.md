# NammaFix — Your Local Problem Solver

NammaFix is a responsive civic-tech web prototype where neighbours can report local issues, support reports, and track their status.

## Features
- Create reports for roads, waste, water, streetlights, public safety, and other issues.
- Add an area/landmark and a description.
- Filter reports by Open, In progress, and Resolved.
- Upvote and remove your support from reports.
- Dashboard counts update automatically.
- Optional browser geolocation button (coordinates only; permission required).
- Saves demo reports and votes in the browser using `localStorage`.
- Responsive layout for desktop and mobile; no framework or build step required.

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a modern browser.

For a local development server, you can run:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages
1. Create a new public GitHub repository named `nammafix`.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select **main** and **/(root)**, then save.

## Important prototype limitations
This is a front-end demo. Data is stored only in the current browser, so reports are not shared between users or devices. It does not contact municipal authorities, verify reports, upload photos, or provide live status updates. A production version would need a backend, user accounts, image storage, moderation, and verified civic/municipal integrations.

## Suggested next upgrades
- Backend API and shared database (e.g. Supabase or Firebase).
- Real image uploads and map pins.
- Admin/municipal dashboard for status updates.
- Duplicate-report detection and multilingual support.
- AI-assisted categorisation and report summarisation.

## License
MIT — add a `LICENSE` file if you want to publish this project under the MIT License.
