# Ocean Water Mass Explorer

A WebGL2 volume renderer for temperature, salinity and dissolved oxygen from the World Ocean Atlas 2023, in annual and monthly versions.
You draw rectangles and curves on a water-mass diagram (T-S, T-O2 or S-O2), and the app shows the matching fiber surfaces in the 3D volume.

## Open the app (no installation)

The app runs as a static website on GitHub Pages: https://navinas3460.github.io/OME/

It needs WebGL2, so use a current version of Chrome, Edge, Firefox or Safari. The first load downloads about 19 MB of annual data (about 50 MB of graphics memory).
Switching to Monthly downloads about 150 MB more, because all 12 months are loaded at once and kept in graphics memory (about 355 MB).

## Publish on GitHub Pages (repository owner, one time)

The workflow `.github/workflows/pages.yml` builds the app and publishes the site. It also builds the data from the public NOAA files,
so the data never has to be stored in git.

1. Make the repository public. GitHub Pages on a private repository needs a paid plan.
2. On GitHub, open Settings, then Pages, and set Source to "GitHub Actions".
3. Push or merge your changes into `main`. The workflow deploys only from `main`.
4. Open the Actions tab and the run "Build and deploy to GitHub Pages". The first run takes 10-20 minutes, since it downloads 1.5 GB of NOAA files
   and compresses the data. Later runs reuse the cached data and finish in a few minutes. Once the run is green, the site is live at the address above.
5. To check that another branch still builds, start the workflow by hand there (Actions tab, "Run workflow"). It builds but does not deploy.

## Development setup

You need Git and Node.js 20.19 or newer.

1. Clone the repo:

       git clone https://github.com/Navinas3460/OME.git
       cd OME

2. Install the dependencies:

       npm install

3. Download `woa23.zip` (about 357 MB unpacked) from Google Drive into your downloads folder:
   https://drive.google.com/file/d/1OTczr9tlrDxFRFFEb6hOi05PDWdETCT9/view?usp=drivesdk
   Drive shows a virus-scan warning for large files; click "Download anyway".

4. Unzip it into `public/data/`, replacing `<downloads-directory>` with the folder you saved the zip to:

       cd public/data
       unzip <downloads-directory>/woa23.zip
       cd ../..

5. Check that this file exists. If it doesn't, the folder was probably unpacked one level too deep.

       ls public/data/woa23/meta.json

6. Start the app and open the address it prints (usually http://localhost:5173):

       npm run dev

Without the data, the app uses the old annual temperature and salinity files instead and shows "Annual (legacy)".

## Using the app

### Data

Choose Annual (0-5500 m) or Monthly (0-1500 m). Monthly first loads all 12 months, which takes about 355 MB of GPU memory.
After that you get the month slider, Play/Pause (or Space), playback speed, and looping.

### Water-mass diagram

Pick Temperature-Salinity, Temperature-Oxygen or Salinity-Oxygen. The Rectangle and Curve tools draw selections, up to 8 rectangles and 4 curves.
With the Select tool you click an item to pick it, drag it to move it, drag a corner to resize a rectangle, and press Delete to remove it.

Every selection appears in the list below the diagram. There you can set whether a rectangle shows in 3D as a surface, a volume or both,
hide a selection, or delete it. Delete all clears the list. The 3D view shows every ticked selection from all three diagrams at once.

### Volume and quality

Tick "Colour the ocean by one field" to colour the ocean by temperature, salinity or oxygen. Each field has its own oceanographic colour map
(thermal, haline or oxy), and you can switch to Viridis or Cividis. A colour bar shows the values.

The Quality setting in the Volume section (Fast, Normal or High) sets the number of ray-march steps. High draws the surfaces most accurately.

### Picking and camera

Click the ocean in the 3D view to read the temperature, salinity, oxygen and position at that point, and which selections contain it.
The app marks the point in the diagram and pins it in 3D. Press Esc or click empty space to clear it.

Drag to rotate, right-drag or Shift-drag to pan, and scroll to zoom. The Reset view button or the Home key restores the starting view.
