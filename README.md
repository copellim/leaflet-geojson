# Angular Leaflet GeoJSON Example

A minimal Angular app that shows how to integrate [Leaflet](https://leafletjs.com/) and draw GeoJSON data on a map. It loads `src/assets/data/tracks.geojson` over HTTP, draws its features on an OpenStreetMap base map centred on the Aosta Valley, highlights a track on mouse hover and opens a popup with its name on click. The sample file holds three walking stages exported from AllTrails (Aosta to Châtillon, Châtillon to Verrès, and a variant from Montjovet to Verrès).

## Features

- OpenStreetMap tile layer, zoom 3 to 18.
- GeoJSON loaded by a small service (`DataDownloaderService`) and passed to a standalone map component as an observable.
- Feature styling in one place (`FeatureService`): blue lines that turn red on hover, popups bound to the `name` property.

## Stack

Angular 16 (an NgModule app hosting a standalone map component), Leaflet 1.9, TypeScript, `@types/geojson`.

## Running

Requires [Node.js](https://nodejs.org/) and npm; the Angular CLI is installed locally by npm.

```bash
npm install
npm start
```

Then open `http://localhost:4200/`. `npm run build` writes a production build to `dist/`.

## Using your own data

Replace `src/assets/data/tracks.geojson` with your own file, or change `featureDataPath` in `src/app/data-downloader.service.ts`. Change the map centre and zoom in `src/app/geoJsonMap/geoJsonMap.component.ts`, and the colours, line weight and the property shown in popups in `src/app/geoJsonMap/services/feature.service.ts`.

## How Leaflet was added

1. `npm install leaflet` and `npm install --save-dev @types/leaflet @types/geojson`.
2. `./node_modules/leaflet/dist/leaflet.css` added to `architect.build.options.styles` in `angular.json`.
3. The map is created in `ngAfterViewInit`, once the `#map` element exists, and the container is given an explicit height in CSS.

## License

Code released under the [MIT License](LICENSE). The base map is © OpenStreetMap contributors; the sample tracks come from AllTrails.
