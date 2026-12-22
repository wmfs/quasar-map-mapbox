# quasar-map-mapbox

[![Tymly Cardscript](https://img.shields.io/badge/tymly-cardscript-blue.svg)](https://tymly.io/)
[![CircleCI](https://circleci.com/gh/wmfs/quasar-map-mapbox.svg?style=svg)](https://circleci.com/gh/wmfs/quasar-map-mapbox)
[![npm (scoped)](https://img.shields.io/npm/v/@wmfs/quasar-map-mapbox.svg)](https://www.npmjs.com/package/@wmfs/quasar-map-mapbox) 
[![Dependabot badge](https://img.shields.io/badge/Dependabot-active-brightgreen.svg)](https://dependabot.com/) 
[![Commitizen friendly](https://img.shields.io/badge/commitizen-friendly-brightgreen.svg)](http://commitizen.github.io/cz-cli/) 
[![JavaScript Style Guide](https://img.shields.io/badge/code_style-standard-brightgreen.svg)](https://standardjs.com) 
[![license](https://img.shields.io/github/license/mashape/apistatus.svg)](https://github.com/wmfs/tymly/blob/master/packages/concrete-paths/LICENSE)

> MapBox wrapped as a Quasar Component

## <a name="install"></a>Install
```bash
$ npm install @wmfs/quasar-map-mapbox --save
```

## <a name="usage"></a>Usage

```
<template>
  <q-map
    centre-latitude=...  // initial centre
    centre-longitude=... 
    :locked=true|false   // whether the map can be panned and clicked 
    :fit-max-zoom=17     // optional, closest zoom when fitting several markers into view
    access-token=...     // optional, Mapbox token, default process.env.MAPBOX_ACCESS_TOKEN
    :map-styles=[{ value, label, style, pitch, bearing }] // optional, styles to switch between (one hides the switch)
    :zoom=16 :fly-to-zoom=15 :geolocation-zoom=9          // optional zoom levels
    height=...           // optional CSS height, default 50vh (300px on small screens)
    :panel-width=320 focus-color=... // optional, for marker-panel
    :text={ close, scrollForMore, details, recentreSelected, recentreStart } // optional wording
    style-switch-position='below'|'overlay' // optional, the Streets / Satellite / 3D switch below the map (default) or over its top left
    :recentre=true       // optional, button under the zoom buttons: back to the selected marker, else the starting view.
                         // Default true; never on a locked map that can't be dragged
    :marker-panel=true   // optional, a clicked marker's label + popup button open in a panel over the left of the map,
                         // and the map moves so the marker stays in view (instead of a popup by the marker)
    :focus-on={ longitude, latitude, paddingLeft, ... } // optional, pans (same zoom) so the point shows clear of a panel
    @zoom=...            // optional, the zoom level once the map loads and after each zoom
    @panelClose=...      // optional, marker-panel: the side panel was closed, with { id } of its marker
    >
    <q-map-circle
      latitude=...  // marker position
      longitude=... 
      color=...  // optional
      id=...     // optional
      :locked=true|false // whether this marker can be dragged and moved around 
      label=...  // optional, shown in a popup when the marker is clicked
      @click=... // optional, called with { id, latitude, longitude } when the marker is clicked
      popup-action-label=... // optional, adds a button to the label popup
      @popupAction=...       // optional, called with { id, latitude, longitude } when that button is clicked
      @popupClose=...        // optional, called with { id } when the popup closes
      :count=8               // optional, things at this spot; above 1 it shows on the pin
      marker-label=...       // optional, short text always shown beside the pin
      hover-label=...        // optional, tooltip while the pointer is over the marker: text, or lines (first one bold)
      tooltip-max-width=...  // optional, default 260px
      :label-font=[...]      // optional, font stack for text drawn on the map, from the style's fonts
      :popup-items=[...]     // optional, [{ lines: [...], actionLabel }] listed in the popup, each with a button
      @popupItemAction=...   // optional, called with { id, index } when an item's button is clicked
      shape='dot'|'pin'      // optional, default 'dot'
      :selected=true|false   // optional, draws a bigger pin on top of the other markers
      :focus-when-selected=true // optional, when selected becomes true: moves the map to the marker and shows its details
      selected-color=...     // optional, colour of the selected pin and its label, default color
      selected-label=...     // optional, text next to the selected pin; an address is cut to its first part
      :selected-label-max-length=22 // optional, longer labels are trimmed with "…"
      outline-color=...      // optional hex, pin outline and centre, and selected label halo, default #ffffff
      popup-action-color=... // optional hex, popup button background, default #00703c
      popup-action-text-color=...       // optional hex, popup button text, default #ffffff
      popup-secondary-text-color=...    // optional hex, popup lines after the first, default #505a5f
      :tags=[...]           // optional, marker-panel only: pills under the lines, [{ text, color, icon }]; color picks the host app's bg-<color>-container class (default neutral)
      :panel-label=false    // optional, marker-panel only: no label beside the selected pin while the panel shows its details (default true)
  </q-map>
</template>
<script>
import QMap from '@wmfs/quasar-map-mapbox'

export default {
  ...
  components: { QMap, ... }
  ...
}
</script>
```
A map may have many markers.

All parameters are optional. 

If the QMap's centre-latitude and centre-longitude are not defined, the map will attempt to centre of the mid-point of its markers.

## Build

Define the MAPBOX_ACCESS_TOKEN environment variable at build time.


## <a name="license"></a>License
[MIT](https://github.com/wmfs/quasar-map-mapbox/blob/master/LICENSE)
