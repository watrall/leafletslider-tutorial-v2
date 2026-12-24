# Leaflet Time-Slider Map Tutorial (v2)

This tutorial will teach you, step by step, how to create a web map with a **time slider**.  
The slider will let you move through different years (or dates) and see points appear on the map.

This tutorial is based on a [previous version](https://github.com/chi-initiative/LeafletSlider-tutorial) created by [Brian Geyer](https://github.com/geyerbri).  This version contains significant updates and improvements.  

⚠️ This tutorial assumes **no technical background at all**.  
Every step is written as if you have never created a web page before.

---

## What You Will End Up With
At the end of this tutorial, you will have a folder on your computer that contains:
- A web page (`index.html`)  
- A plugin file (`SliderControl.js`), inside a folder named `js`  

When you double-click `index.html`, a map will open in your browser with markers that appear when you drag a time slider. You need an internet connection to see the map, because the background map and some of the code are loaded from the web.

To compare your work with a finished copy, see [`complete.html`](complete.html). It has the same code as Step 2.

---

## Step 1: Make a Project Folder
1. On your **desktop**, right-click → **New Folder**.  
2. Name the folder: `leaflet-map` (you can choose a different name, but keep it simple).

Inside that folder, create one more folder named `js`.

When you finish Step 3, your folder will look like this:

```
leaflet-map/
├─ index.html
└─ js/
   └─ SliderControl.js
```

---

## Step 2: Create Your First File (index.html)
This will be your main web page.

1. Open **Notepad (Windows)** or **TextEdit (Mac)**.  
   - On Mac: choose **File → New**, then **Format → Make Plain Text**, before pasting the code.  
2. Copy **all the text below**.  
3. Paste it into the blank file.  
4. Save it into your `leaflet-map` folder as:  
   **`index.html`** (make sure the file ends with `.html`, not `.txt`).  
   - On Windows: in the Save window, set **Save as type** to **All files** before you save.  
   - On Mac: if TextEdit asks which extension to use, click **Use .html**.

**To change the file later on a Mac:** TextEdit may show the finished page instead of the code. To see the code, choose **TextEdit → Settings**, click **Open and Save**, and select **Display HTML files as HTML code instead of formatted text**. Then open the file again.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Leaflet Time-Slider Tutorial</title>

    <!-- Leaflet (map library) CSS and JS -->
    <link
      rel="stylesheet"
      href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
    />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

    <!-- jQuery (needed for the slider) -->
    <script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>

    <!-- jQuery UI (the actual slider widget) -->
    <link rel="stylesheet" href="https://code.jquery.com/ui/1.13.2/themes/base/jquery-ui.css" />
    <script src="https://code.jquery.com/ui/1.13.2/jquery-ui.min.js"></script>

    <!-- Touch Punch (lets slider work on mobile touch screens) -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jqueryui-touch-punch/0.2.3/jquery.ui.touch-punch.min.js"></script>

    <!-- Time-Slider plugin JS -->
    <script src="js/SliderControl.js"></script>

    <!-- Simple CSS so the map fills the window -->
    <style>
      html, body { height: 100%; margin: 0; }
      #myMap { width: 100%; height: 100%; }
    </style>
  </head>
  <body>
    <div id="myMap">If you see this text, the map didn’t load.</div>

    <script>
      // 1) Create the map
      // The numbers [46.26, -119.15] are latitude/longitude where the map starts.
      // The 12 is the zoom level (smaller = zoomed out, larger = zoomed in).
      const map1 = L.map('myMap').setView([46.26, -119.15], 12);

      // 2) Add the background map (tiles)
      L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
        attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'
      }).addTo(map1);

      // 3) Add some points (markers) with dates
      // NOTE: GeoJSON format uses [longitude, latitude] (not latitude first!)
      const dataset1 = [
        {
          type: 'Feature',
          geometry: { type: 'Point', coordinates: [-119.0977, 46.2465] },
          properties: { title: 'Popup 1', description: 'Hello World!', time: '1992/01' }
        },
        {
          type: 'Feature',
          geometry: { type: 'Point', coordinates: [-119.2019, 46.2570] },
          properties: { title: 'Popup 2', description: 'Hello again!', time: '1992/06' }
        },
        {
          type: 'Feature',
          geometry: { type: 'Point', coordinates: [-119.1080, 46.2309] },
          properties: { title: 'Popup 3', description: 'Another point!', time: '1992/07' }
        }
      ];

      // 4) Define what happens when you click a marker (popup)
      function onEachFeature(feature, layer) {
        const p = feature.properties || {};
        const content = `<h4>${p.title}</h4>
                         <p><strong>${p.time}</strong></p>
                         <p>${p.description}</p>`;
        layer.bindPopup(content);
      }

      // 5) Turn the dataset into a Leaflet layer
      const group1 = L.geoJSON(dataset1, { onEachFeature });

      // 6) Add the slider that controls visibility by time
      const sliderControl1 = L.control.sliderControl({
        layer: group1,
        alwaysShowDate: true,
        showAllPopups: false,
        showPopups: false
      });

      map1.addControl(sliderControl1);
      sliderControl1.startSlider();
    </script>
  </body>
</html>
```

---

## Step 3: Add the Plugin File
The slider requires a small extra script.

1. Open the [`SliderControl.js` page on GitHub](js/SliderControl.js). You do not need an account.  
2. Click the download button above the code (**A**). When you point to it, its label says **Download raw file**. The file goes to your **Downloads** folder.  
3. Move the file into the `js` folder inside `leaflet-map`.  

![The SliderControl.js page on GitHub. A marks the download button above the code, at the right.](images/plugin-download.jpg)

**Important:** The file name must be **exactly** `SliderControl.js` and it must be inside the `js` folder. If you download it twice, your computer may name the second copy `SliderControl (1).js`, which will not work.

---

## Step 4: Open the Map
1. Go to your `leaflet-map` folder.  
2. Double-click `index.html`.  
3. Your default browser (Chrome, Firefox, Edge, Safari) should open.  
4. You should see a map with a slider in the top right corner.

When the map first opens, the slider is at the earliest date (**A**) and you see one marker (**B**):

![The finished map when it first opens. A marks the slider, set to 1992/01. B marks the only marker.](images/map-first-date.jpg)

Drag the slider's handle all the way to the right (**A**). The other two markers appear (**B** and **C**):

![The same map with the slider at the right end. A marks the slider, set to 1992/07. B and C mark the two new markers.](images/map-last-date.jpg)

Click a marker to open its popup (**A**):

![The map with one popup open. A marks the popup, which shows a title, a date and a description.](images/map-popup.jpg)

---

## Step 5: Troubleshooting
- **Map is blank?**  
  Make sure your file is saved as `index.html` (not `index.html.txt`).  

- **Markers in the wrong place?**  
  Remember: GeoJSON uses `[longitude, latitude]`. Longitude is left-right, latitude is up-down.  

- **The map appears, but there is no slider and there are no markers?**  
  The top right corner is empty (**A**), because the browser cannot find the plugin file. Check that `SliderControl.js` is inside the `js` folder and that the name matches exactly.  

  ![The map with no markers. A marks the empty top right corner, where the slider should be.](images/map-no-slider.jpg)

- **Gray squares, or a message about blocked access, where the background map should be?**  
  First check your internet connection. OpenStreetMap, which supplies the background map, asks web pages to identify themselves, and a file opened from your computer cannot. It may refuse such requests. If that happens, publish the map (Step 6) and view it at its web address.  

- **Still broken?**  
  In Chrome, Edge or Firefox, right-click the page, choose **Inspect**, then click the **Console** tab. Red error messages will tell you what’s wrong. In this example, the plugin file is missing (**A**), so the slider cannot start (**B**):

  ![The Console tab in Chrome with two red messages. A marks the message that SliderControl.js was not found. B marks the message that sliderControl is not a function.](images/console-error.jpg)

---

## Step 6 (Optional): Publish Online with GitHub Pages
If you want to share your map with others:

1. Create a free account at [https://github.com](https://github.com) and sign in.  
2. Click the **+** at the top right, then **New repository**.  
3. Name it `leaflet-map`. Choose **Public**, turn on **Add README**, and click **Create repository**. On a free account, only public repositories can be published.  
4. In the new repository, click **Add file**, then **Upload files**.  
5. Open the `leaflet-map` folder on your computer. Select `index.html` and the `js` folder, and drag both onto the GitHub page.  
   **Important:** do not drag the `leaflet-map` folder itself. `index.html` must be at the top level of the repository, or your link will not work.  
6. When both have uploaded, click the green button at the bottom of the page to save them to the **main** branch.  
7. Click **Settings**, then **Pages** in the list on the left.  
8. Under **Build and deployment**, set **Source** to **Deploy from a branch**. Under **Branch**, choose **main** and **/ (root)**, then click **Save**.  
9. Wait a few minutes. It can take up to 10. Then reload the **Pages** screen and click **Visit site**. Your link will look like `https://yourname.github.io/leaflet-map/`.  

Anyone with the link can see your map, and anyone can see the files in your repository.

For more detail, see GitHub's guides to [creating a site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) and [choosing what to publish](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

---

## Next Steps
- Replace the sample points with your own data.  
- Keep your points in a separate file, such as [`data/popups.json`](data/popups.json), and load it with `$.getJSON`. See [`example-data-file.html`](example-data-file.html) for a working example. Browsers block this when you double-click a page on your computer, so the map only works after you publish it (Step 6). Publish the `data` folder too.  
- Add more features like custom icons, legends, or multiple datasets.

---

## Credits
- Map powered by [Leaflet](https://leafletjs.com/)  
- Slider plugin (`SliderControl.js`): [LeafletSlider](https://github.com/geyerbri/LeafletSlider), maintained by Brian Geyer from the [original by Dennis Wilhelm](https://github.com/dwilhelm89/LeafletSlider). It has its own license, the [MIT License](js/LICENSE-SliderControl.md)  
- Background tiles by [OpenStreetMap](https://www.openstreetmap.org/copyright)  

