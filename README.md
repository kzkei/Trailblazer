# Trailblazer

Live site: https://trailblazer.nasaspaceapp.workers.dev

![Trailblazer Explore: the whole SPHEREx sky as a flat map with comets, deep fields and a timeline](docs/explore.jpg)

Trailblazer is a public web tool for NASA Space Apps 2026 Hackathon (challenge: "Planet X and SPHEREx"). It lets anyone explore real infrared photos from NASA's SPHEREx telescope, find the dots that move between photos (comets, asteroids, nearby cold stars).

In order to polish some of the features for public use without altering the submission for the Hackathon, changes are made on this forked repository instead. The readme is also simplified to help user setup their own local instance. Please refer back to the original repository readme for full project details and descriptions.

Original Repository: https://github.com/hkafle3/Trailblazer


## Run it

Needs Node 20 or newer.

```bash
npm install
npm run dev
```

`npm run dev` applies the database migrations to a local D1 database and starts one Cloudflare Worker that serves both the site (`web/`) and the API (`/api/*`). Once the migration is complete, the web app will be available at http://localhost:8787.

## OpenSpace Integration

When a patch of sky is selected and is being viewed, the sky image can be exported and viewed in OpenSpace.

### Setup (Windows)

1. Ensure that v0.22.1 of OpenSpace is installed from https://www.openspaceproject.com/install/download.html or other official sources. 

2. Create the folder `spherex` under `data/assets/scene/`. Next, copy the Trailblazer repo file `openspace/spherex.asset` into your newly created folder at `data/assets/scene/spherex` and then `openspace/windows/spherex.profile` into `user/data/profiles`

3. Launch the SPHEREx user profile within the OpenSpace Launcher (`bin/OpenSpace.exe`) with a local instance of Trailblazer running on port 8787.

4. Select a patch of sky in Trailblazer and view the image in OpenSpace projected by the SPHEREx telescope by clicking on the "Show in OpenSpace" button on the patch viewing page.

### Setup (MacOS)

1. Ensure that the MacOS OpenSpace port (dmg) and lgpl sources (tar) are installed from the assets section listed in https://github.com/dpentecost/openspace-mac-port/releases/tag/v0.7.0.337 (or later) and drag the three .app files into the Applications folder

2. Open Finder > Go > Go to Folder and enter `~/Library/Application Support/OpenSpace/user/data`. In the assets folder, create the `scene` folder and open it, then create the `spherex` folder and copy the `spherex.asset` into it. Next, in the profiles folder, copy the Mac `spherex.profile` from `openspace/mac/spherex.profile` into it

3. Launch the SPHEREx user profile within the OpenSpace Launcher from Applications > OpenSpace.app with a local instance of Trailblazer running on port 8787

4. Select or Search for a patch of sky in Trailblazer and view the image in OpenSpace projected by the SPHEREx telescope by clicking on the "Show in OpenSpace" button on the patch viewing page

### OpenSpace SPHEREx Features

The SPHEREx asset adds the telescope to OpenSpace so you can see where it was looking during any given capture. When you click "Show in OpenSpace" in the Trailblazer patch viewer, OpenSpace sets its clock to that capture's time and aims a beam from SPHEREx at the capture's Right Ascension and Declination. The Trailblazer image appears at the far end of the beam, sized to the capture's field of view

#### Before a capture is shown

SPHEREx appears on its orbit around Earth with its label, orbit trail and beam. Nothing has been selected yet, so the beam points at a placeholder direction (RA 0°, Dec 0°) and means nothing until a capture is opened

#### Actions

These are under the `SPHEREx` group in the OpenSpace action list

- **Show SPHEREx patch** runs when you click "Show in OpenSpace." It pauses the clock, sets it to the capture's timestamp, aims the beam at the capture's RA/Dec, resizes the patch field of view and image to the capture, loads the Trailblazer image, and anchors the view on SPHEREx with the patch as the aim
- **Focus SPHEREx patch** (manual) flies the camera just in front of SPHEREx, looking down the beam at the image the way the exposure was taken: north up, east to the left. The default flight time for this action is 10 seconds
- **Toggle SPHEREx beam** (manual) shows or hides the beam as a whole: the image and both field-of-view outlines. The spacecraft label and orbit trail stay

#### Scene menu items

Open the Scene menu (bottom-left button or Windows > Scene) and search for SPHEREx. Each item is toggleable:

- **SPHEREx**: the spacecraft label (model underway)
- **SPHEREx Detector Field of View** (blue): the field of view of one SPHEREx detector, which is about 3.5 degrees on a side
- **SPHEREx Patch Field of View** (orange): the area covered by the Trailblazer patch
- **SPHEREx Image**: the Trailblazer image at the end of the beam
- **SPHEREx Trail** (blue): SPHEREx's orbit around Earth

#### Accuracy

The beam direction and image come from the capture's RA/Dec, so they are accurate for any capture. SPHEREx's position along its orbit comes from current public orbit data (CelesTrak, refreshed daily). That data is most accurate near today's date, so for older captures the spacecraft may appear in the wrong place on its orbit, though the beam still points at the right patch

## How it is built

- **Front end:** plain HTML, CSS and JavaScript in `web/`, no build step. three.js (loaded from a CDN) draws the 3D sky and the intro film. The time-lapse pipeline (`web/live/`) reads SPHEREx FITS images in the browser (including Rice decompression) in a Web Worker, so the free Worker tier only has to find the images.
- **Back end:** one Cloudflare Worker (`worker/src/`) plus a D1 database (`worker/migrations/`). It finds images with a prebuilt sky index, fetches Gaia stars and SkyBoT objects, serves comets, comments, candidates and the explored-sky counts, and caches answers in D1 so a slow archive does not slow the site. Details are in `docs/api.md`.
- **Data prep and science:** Python scripts in `bake/` build the coverage map, the sky index, the pre-built time-lapses, known-comet tracks and spectra, the 3D intro data, and the cold-mover detector with its own evaluations.

| Folder | What it holds |
|---|---|
| `web/` | The site. Pages: `index.html` (home), `explore.html` (map), `comet.html` (list and detail), `candidates.html`, `forums.html`, `timelapse.html`, `guide.html`. |
| `worker/` | The Worker, its tests, the D1 migrations and the sky-index reader. |
| `bake/` | Python data preparation and science checks. |
| `design/` | Screen designs, mockups, briefs and the demo video. |
| `docs/` | `team.md` (how we work), `api.md`, `architecture.html`, `PLAN-live.md`, `prior-art.md`, `AI_DISCLOSURE.md`. |


## Data credits

- SPHEREx images and sky tiles: NASA/IPAC Infrared Science Archive (IRSA).
- Star positions and motions: ESA Gaia DR3.
- Known comets and asteroids per image: IMCCE SkyBoT.
- Comet paths and predicted brightness: NASA JPL Horizons and the Small-Body Database.
- Galaxy redshifts for the depth data: SIMBAD, operated at CDS, Strasbourg, France (Harvard mirror). Star distances: ESA/Gaia/DPAC. Small-body distances: IMCCE SkyBoT (Berthier et al. 2006).
- Sky labels on the Explore map (`bake/sky_labels.py`, `web/data/labels.json`):
  - Constellation borders: Davenhall, A. C. & Leggett, S. K. 1989, *Catalogue of Constellation Boundary Data*, VizieR VI/49. Which constellation a position is in: Roman, N. G. 1987, PASP 99, 695, VizieR VI/42. This research has made use of the VizieR catalogue access tool, CDS, Strasbourg, France (DOI 10.26093/cds/vizier).
  - Constellation name positions and ranks: d3-celestial, © 2015 Olaf Frohn, BSD 3-Clause (full text in `web/data/labels-LICENSE.txt`).
  - Object positions: this research has made use of the SIMBAD database, operated at CDS, Strasbourg, France.
  - Star names: the IAU Working Group on Star Names (WGSN), from the IAU Catalog of Star Names (IAU-CSN, E. Mamajek).

## Team and licence

Built by a team of four at the NASA Space Apps Challenge, New York City (NYU Tandon). How we work and who owns what: `docs/team.md`. MIT licence (`LICENSE`).
